# Part 2 — Attack the pipeline (red team)

> **Only ever against your own cluster.** Everything here targets your kind
> cluster and a listener on `127.0.0.1`. Nothing leaves your machine. You do
> this to understand the defences in Part 3 — read `attack/README.md` first.

> **New to OWASP labels** like `CICD-SEC-4` or `A05:2025`? Read
> [the OWASP lists](part1.md#before-part-2--the-owasp-lists-youll-meet) at the end of Part 1 first.

**What this part is:** you have a working pipeline; now you prove it isn't safe.
Three attacks, each mapping to an OWASP CI/CD Top-10 risk, each fixed later in
Part 3. For the *why each attack works* explanation in plain English, see
[`../GUIDE.md`](../GUIDE.md) section 4 — this file is the hands-on version.

**The attacker box.** First start a stand-in for "the attacker's server":

```bash
attack/attacker-box.sh start      # listens on 127.0.0.1:9000, saves to attack/loot/
```

It is a tiny web server that writes **anything sent to it** into `attack/loot/`.
When a stolen secret shows up there, you've proven the exfiltration worked. It
stays on `127.0.0.1`, which is what makes practising this safe.

---

## Lab 6 — See the injection mechanism (no GitHub needed)

**What you're doing:** proving the core bug locally, with a *fake* secret,
before wiring up the real pipeline. **The bug:** a workflow drops an
attacker-controlled issue **title** straight into a shell command.

```bash
cat attack/a1-pipeline-injection/payload.txt
attack/a1-pipeline-injection/prove-injection-locally.sh
```

- The first command shows you the payload (a crafted issue title).
- The second runs the *exact* shell line the vulnerable workflow would run, with
  a fake secret, so you watch the breakout happen.

The payload is `/status"; <commands> ; echo "`. The `";` **closes** the
workflow's `echo` and starts a new command of the attacker's choosing — here, a
`curl` that sends the secret to your attacker box. This is **script injection**
(OWASP CICD-SEC-4). You should see a request land in `attack/loot/`.

---

## Lab 7 — Arm the vulnerable workflow

**What you're doing:** copying the deliberately-vulnerable "ChatOps" workflow
into your repo and pushing it, so GitHub will run it.

```bash
cp attack/workflows/90-chatops-vulnerable.yml .github/workflows/
git add .github/workflows/90-chatops-vulnerable.yml
git commit -m "add chatops bot"
git push
```

Read it: it keeps the admin kubeconfig in the job environment "to report
cluster status", and interpolates the issue title. Both are real, common
mistakes.

---

## Lab 8 — A1: poison the pipeline, steal the cluster credential

**What you're doing:** firing the attack for real. You open a GitHub issue whose
**title is the payload**. GitHub triggers the workflow → your self-hosted runner
executes the injected command → it exfiltrates the admin kubeconfig to your
attacker box.

```bash
attack/a1-pipeline-injection/exploit.sh     # opens the crafted issue via gh
attack/attacker-box.sh tail                 # watch the kubeconfig arrive
ls attack/loot/                             # the stolen credential
```

- `exploit.sh` opens the issue (it only *opens* it; the runner does the rest).
- `attacker-box.sh tail` streams the attacker box log — watch the kubeconfig
  appear (press Ctrl-C to stop watching).

You (as the attacker) now hold a **full cluster-admin kubeconfig** that never
expires. This is the worst case, and it came from one issue title. Save it to
use as the attacker in the next lab:

```bash
cp attack/loot/*kubeconfig* /tmp/stolen-kubeconfig
```

---

## Lab 9 — A2: own the workload and the namespace

**What you're doing:** using the stolen credential against the running pod. The
Part 1 deployment runs as **root**, has a **writable filesystem**, and mounts an
**over-privileged ServiceAccount token** — the script abuses all three.

```bash
attack/a2-pod-compromise/exploit.sh /tmp/stolen-kubeconfig dev
```

Step by step it shows: you are **root** in the container; you can read the
**mounted SA token**; that token can do almost anything in the namespace
(Part 1 gave it `*` on `*`); you use it to **read Secrets** and **launch a
rogue pod**; and you write a file to the app's **writable root filesystem** as
proof. A real attacker drops a miner or a reverse shell at that last step.

---

## Lab 10 — A3: swap the image without touching git

**What you're doing:** replacing what's running without any pull request or
pipeline run. The Part 1 pipeline deploys the **mutable** tag `:dev`; anyone who
can push to the registry can change what `:dev` points at.

```bash
attack/a3-image-tampering/exploit.sh dev
```

It builds a backdoored image, pushes it over `:dev`, restarts the deployment,
and proves the running pod is now the attacker's build. This is why "deploy by
tag" is unsafe and why Part 3 deploys by **digest** and **verifies a
signature**.

---

## Lab 10b — A4: break in through the app itself (RCE + SQLi)

**What you're doing:** attacking the *application*, not the pipeline — over plain
`curl`, with **no stolen credential at all**. A1–A3 abused the CI/CD system; this
is the other front door: **OWASP Top 10 A05:2025 Injection** (A03 in the 2021 list) in the running app. A
left-on debug endpoint runs your shell commands (RCE), and a legacy search
endpoint concatenates your input into SQL (SQLi).

First **arm** it — this plants the vulnerable routes into the app, rebuilds the
image, and redeploys the insecure Part 1 workload (which sets `INSECURE_MODE=1`):

```bash
attack/a4-app-injection/arm.sh
```

Now attack the live app:

```bash
attack/a4-app-injection/exploit.sh            # defaults to http://localhost:8080
```

What each step does:

- **A4.1 / A4.2 — RCE (command injection).** The `/admin/diag?host=` endpoint
  runs `ping <host>` in a shell. A `;` ends the ping and starts *your* command,
  so `host=;cat /var/run/secrets/.../token` makes the app read the **mounted
  ServiceAccount token** and hand it back over HTTP — the same prize A2 stole,
  but with nothing more than curl. You'll also see `id` (root), the secrets
  mount, and the environment.
- **A4.3 / A4.4 — SQLi.** The `/api/search?q=` endpoint formats `q` straight
  into the query. `q=' OR '1'='1` dumps **every** note; a `UNION SELECT` reads
  the database **schema** from `sqlite_master`. Proof you can run arbitrary SQL.

> This is why "the pipeline is secure" is not enough — **the app is attack
> surface too.** Part 3 closes it three ways: the parameterised query already in
> `app.py` (SQLi), removing the debug route (RCE), and — defence in depth — the
> hardened pod runs **non-root with no token to read**, so even a working RCE
> finds nothing. And `make scan-sast` (Lab 14) flags both the `shell=True` and
> the raw SQL the moment `insecure_demo.py` sits in `app/` — shift-left catching
> it before it ships.

Un-arm before moving on (so the scanners go green again in Part 3):

```bash
rm -f app/insecure_demo.py
```

---

## Clean up

**What you're doing:** removing the attack artifacts (rogue pod, marker files,
loot) so you can replay or move on cleanly.

```bash
attack/reset.sh
attack/attacker-box.sh stop
rm -f app/insecure_demo.py     # un-arm the A4 app vuln, if you armed it
```

---

### What you proved

| Attack | OWASP CICD | The lesson |
|--------|-----------|------------|
| A1 injection → stolen kubeconfig | SEC-4, SEC-6 | untrusted input in a pipeline = RCE; long-lived creds = total loss |
| A2 pod & namespace takeover | SEC-6 | a weak workload hands the cluster to anyone who reaches it |
| A3 image swap | SEC-9 | mutable tags mean "what's deployed" is not "what you reviewed" |
| A4 app RCE + SQLi | A05:2025 Injection (Web Top 10) | the app is attack surface too; untrusted input in a shell or SQL = game over |

Keep the vulnerable workflow for now. In Part 3 you'll fix each hole and, in
Part 4, re-run these attacks to watch them fail or get caught.

## Part 2 recap — what you learned

Stop here before Part 3. You attacked your own pipeline four ways; this section
connects those attacks to how real breaches happen.

### What you did, lab by lab

| Lab | What you did | The weakness you used |
|---|---|---|
| Attacker box | Started a listener on `127.0.0.1:9000` that saves whatever it receives | Stands in for an attacker's server on the internet |
| 6 | Watched the injection happen locally, with a fake secret | An issue title pasted into a shell command |
| 7 | Added the "ChatOps" workflow `90-chatops-vulnerable.yml` | Untrusted input + a secret in the same job |
| 8 | **A1:** opened an issue whose title stole the admin kubeconfig | Script injection on a self-hosted runner |
| 9 | **A2:** used the stolen kubeconfig against the pod and namespace | Root container, writable filesystem, over-privileged token |
| 10 | **A3:** pushed a backdoored image over `:dev` | Mutable tag + an open registry |
| 10b | **A4:** RCE and SQL injection through the app, using only `curl` | Debug endpoint with `shell=True`, SQL built from strings |

### How the attacks chain together

```mermaid
flowchart LR
  atk([Attacker]) -- "issue title = payload" --> wf[90-chatops workflow]
  wf -- "runs on" --> runner[Self-hosted runner]
  runner -- "injected curl sends<br/>KUBECONFIG_ADMIN" --> box[(Attacker box<br/>attack/loot/)]
  box -- "A2: stolen kubeconfig" --> pod[kubenotes pod<br/>root, writable FS, SA token]
  pod -- "SA token: * on *" --> ns[Read Secrets,<br/>launch rogue pod]
  atk -- "A3: push backdoor<br/>over :dev" --> reg[(Registry)]
  reg -- "restart pulls<br/>attacker image" --> pod
  atk -- "A4: curl /admin/diag<br/>and /api/search" --> pod
```

One untrusted string (an issue title) turned into **full control of the
cluster**. A2 and A4 show that once an attacker reaches a weak pod, everything
that pod can do, they can do. A3 shows that whoever controls a mutable tag
controls production, without touching git.

### This lab vs real-world attacks

These are not textbook attacks. Each one has happened to real organisations:

| Lab attack | The real-world version | Real incident |
|---|---|---|
| **A1** script injection in a workflow | Untrusted text (issue/PR titles, branch names, commit messages) interpolated into `run:` | **Ultralytics, Dec 2024:** a crafted branch name injected into a GitHub Actions workflow led to cryptominer code in published PyPI releases |
| **A1** stealing CI secrets | Exfiltrating tokens and keys from a CI environment | **Codecov, 2021:** a modified CI uploader script sent customers' CI environment variables (secrets) to an attacker for about two months |
| **A1** moving tags on actions | A tag like `@v5` silently pointed at malicious code | **tj-actions/changed-files, Mar 2025 (CVE-2025-30066):** tags were repointed to code that dumped secrets into public build logs |
| **A2** abusing a weak workload | Root containers, mounted tokens, broad RBAC | **Tesla, 2018:** an exposed Kubernetes console with cloud credentials was used to run cryptominers |
| **A3** swapping an image | Tampering with what gets deployed, outside code review | The reason supply-chain frameworks (SLSA) and image signing exist |
| **A4** RCE + SQL injection | OWASP Top 10 **A05:2025 Injection**: input reaches a shell or a query | One of the most common web vulnerabilities, year after year |

| In this lab | In the real world |
|---|---|
| Attacker box on `127.0.0.1:9000` | A server anywhere on the internet; the runner usually has outbound access to it |
| You open the malicious issue | Anyone can open an issue or a PR on a **public** repo |
| `attack/loot/` | Stolen keys are used within minutes, often by automated bots |
| One kind cluster | Production clusters, cloud accounts and customer data |

### Commands you used in Part 2

| Command | What it does |
|---|---|
| `attack/attacker-box.sh start` / `stop` / `tail` | Start, stop and watch the fake attacker server |
| `attack/a1-pipeline-injection/prove-injection-locally.sh` | Show the injection with a fake secret, no GitHub needed |
| `attack/a1-pipeline-injection/exploit.sh` | Open the malicious issue (A1) |
| `attack/a2-pod-compromise/exploit.sh <kubeconfig> dev` | Take over the pod and namespace (A2) |
| `attack/a3-image-tampering/exploit.sh dev` | Replace the running image (A3) |
| `attack/a4-app-injection/arm.sh` / `exploit.sh` | Plant the vulnerable routes, then attack them (A4) |
| `attack/reset.sh` | Remove the rogue pod, markers and loot |

### Check yourself

You're ready for Part 3 if you can answer these without looking:

1. In A1, what exactly turns an issue title into a command?
2. Why does A1 hurt so much more on a *self-hosted* runner?
3. Name the three weaknesses in the Part 1 pod that A2 relies on.
4. In A3, why didn't anyone notice the image was replaced?
5. How is A4 different from A1–A3, and why does it matter?
6. Which single Part 1 secret, if it had not existed, would have made A1 almost harmless?

<details>
<summary><b>Show answers</b> (try first, then check)</summary>

**1. What turns an issue title into a command?**
The workflow puts `${{ github.event.issue.title }}` directly inside a `run:`
script. GitHub pastes the text in **before** the shell runs, so the shell sees
it as code. The payload's `";` closes the workflow's `echo` and starts the
attacker's own command. This is **script injection** (OWASP CICD-SEC-4).

**2. Why is it worse on a self-hosted runner?**
The injected command runs on *your* machine, inside your network, next to your
cluster and files, with the job's secrets in its environment. A self-hosted
runner that isn't wiped after each job can also keep anything the attacker
leaves behind.

**3. The three weaknesses A2 relies on?**
The container runs as **root**, its root **filesystem is writable**, and a
**ServiceAccount token** with `*` on `*` in the namespace is mounted into the
pod. Root + writable FS let the attacker drop tools; the token lets them read
Secrets and start a rogue pod.

**4. Why did nobody notice the A3 image swap?**
The Deployment still says `kubenotes:dev`. Only the image *behind* the tag
changed, so git, the YAML and the pipeline all look identical. Nothing checks
*which* image (digest) runs or *who built it* (signature).

**5. How is A4 different?**
A1–A3 attack the CI/CD system. A4 attacks the **running application** over
plain HTTP, with no credentials at all, through injection into a shell and a
SQL query (OWASP A05:2025 Injection). Securing the pipeline isn't enough: the app is attack
surface too.

**6. Which secret made A1 so damaging?**
`KUBECONFIG_ADMIN`: a long-lived, cluster-admin credential stored as a repo
secret. Without it, the injection still runs code, but there is no master key
to steal. Part 3 removes it with OIDC (Lab 12).

</details>

### Interview questions — Part 2

Security interviews love these, because you can only answer them well if you've
seen the attack happen. Answer out loud, then open the model answer.

#### Fundamentals

**1. What is script injection in GitHub Actions, and how do you prevent it?**

<details><summary>Model answer</summary>

It happens when untrusted event data (issue/PR titles, bodies, branch names,
commit messages) is put into a `run:` script with `${{ … }}`. GitHub expands
the expression before the shell runs, so the text becomes code. **Prevention:**
pass the value through an environment variable (`env: TITLE: ${{ … }}`, then
use `"$TITLE"` in the script), so the shell treats it as data; or use an action
that takes it as an input. Lint for it with actionlint and zizmor (Part 3).
</details>

**2. What is the OWASP Top 10 CI/CD Security Risks list? Name a few.**

<details><summary>Model answer</summary>

A list of the most common ways CI/CD systems get attacked. Examples:
**CICD-SEC-4 Poisoned Pipeline Execution** (running attacker-controlled code
in the pipeline, as in A1), **CICD-SEC-5 Insufficient PBAC** (pipeline jobs
with too much access), **CICD-SEC-6 Insufficient credential hygiene**
(long-lived, over-privileged secrets, like `KUBECONFIG_ADMIN`), and
**CICD-SEC-3 Dependency chain abuse**.
</details>

**3. What is a Kubernetes ServiceAccount token, and why is mounting it by default risky?**

<details><summary>Model answer</summary>

It's the identity a pod uses to call the Kubernetes API. By default it's
mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`. If the app
doesn't need the API, the token is pure risk: anyone who gets code execution
in the pod (A2, A4) inherits its permissions. Set
`automountServiceAccountToken: false` and give each app its own ServiceAccount
with minimal RBAC.
</details>

**4. What are SQL injection and command injection? How do you fix them in code?**

<details><summary>Model answer</summary>

Both happen when user input is joined into something that gets *interpreted*:
a SQL query or a shell command. **Fix SQL injection** with parameterised
queries (`cursor.execute("... WHERE title LIKE ?", (q,))`), never string
formatting. **Fix command injection** by not using a shell at all: call the
program with an argument list (`subprocess.run(["ping", "-c1", host])`, no
`shell=True`), validate input against an allow-list, or remove the feature.
SAST tools (Semgrep, Bandit) flag both patterns.
</details>

#### Applied

**5. A self-hosted runner is attached to a public repository. What's the risk?**

<details><summary>Model answer</summary>

Anyone can fork a public repo and open a pull request. If workflows run on
pull requests from forks, a stranger's code runs on your runner, inside your
network. GitHub recommends never using self-hosted runners with public repos.
If you must, require approval for outside contributors, use ephemeral runners
(destroyed after one job) in an isolated network, and never expose secrets to
fork-triggered workflows.
</details>

**6. What's the difference between `pull_request` and `pull_request_target`, and why is the second one dangerous?**

<details><summary>Model answer</summary>

`pull_request` runs with the PR's code but **no secrets** and a read-only token
for forks. `pull_request_target` runs in the context of the **base** repo, with
**secrets and a write token**. If such a workflow checks out and runs the PR's
code (or interpolates its titles/branch names), an attacker's code runs with
your secrets. Several real incidents, including Ultralytics in 2024, started
this way.
</details>

**7. Your CI secrets may have leaked. What do you do, in order?**

<details><summary>Model answer</summary>

1) **Revoke and rotate** every exposed credential first (assume it's already
used). 2) **Contain:** disable the affected workflow or runner, block the
attacker's access paths. 3) **Investigate** with logs: CI run logs, the
Kubernetes audit log, cloud audit trails (e.g. CloudTrail) for what the
credential was used for. 4) **Remove persistence** the attacker may have left
(rogue pods, new users/keys, RBAC changes). 5) **Fix the root cause** (here:
the injection and the long-lived secret). 6) Write a blameless post-mortem.
</details>

**8. Why is deploying by tag a supply-chain risk?**

<details><summary>Model answer</summary>

A tag is just a pointer that anyone with registry push access can move (A3).
The cluster pulls whatever the tag points at *now*, which may not be what was
built, tested and reviewed. Deploy by **digest**, and verify a **signature**
proving the image came from your pipeline, so a swapped image is refused.
</details>

#### Design and senior-level

**9. How would you threat-model a CI/CD pipeline?**

<details><summary>Model answer</summary>

Map every component and trust boundary: source repo, triggers, runners,
secrets, third-party actions, artifact registry, deploy credentials, and the
cluster. For each, ask what an attacker controls (inputs like issue titles,
PRs from forks, dependencies, tags) and what they can reach from there (STRIDE
works well). Look for chains like A1→A2: untrusted input → code execution on
the runner → stolen credential → cluster. Then prioritise the controls that
break the most chains: least privilege, no long-lived secrets, isolated
ephemeral runners, signed artifacts, admission policy.
</details>

**10. Explain "blast radius" using what you saw in Part 2.**

<details><summary>Model answer</summary>

Blast radius is how much damage one compromised piece can do. In Part 2, one
issue title reached a **cluster-admin** credential, so the blast radius was the
whole cluster. Every control in Part 3 shrinks it: OIDC tokens that last
minutes and only work in one namespace, a pod with no token and no root, admission
policies that refuse rogue pods. Good security assumes something *will* be
compromised and limits how far it spreads.
</details>

**11. What is defence in depth? Use A4 as an example.**

<details><summary>Model answer</summary>

Several independent layers, so one failure isn't fatal. For A4: SAST catches
the injection before it ships; the code uses parameterised queries and no
shell; and even if an RCE still slips through, the hardened pod runs as
non-root with a read-only filesystem and **no token to steal**, so the attacker
gains very little. Detection (Part 4) then catches the attempt.
</details>

**12. How do supply-chain attacks on CI differ from attacks on the application?**

<details><summary>Model answer</summary>

Application attacks (A4) target the running service and its data. Supply-chain
attacks (A1, A3, tj-actions, Codecov) target **how software is built and
delivered**, so the attacker's code ships *inside* your trusted product, signed
and deployed by your own pipeline, and often reaches many downstream users at
once. Defences include pinned and reviewed dependencies, least-privilege and
isolated builds, provenance and signatures (SLSA, cosign), and verifying at
deploy time.
</details>

→ Continue to **`labs/part3.md`**.
