# Part 1 — A plain CI/CD pipeline

**Goal:** get code from a commit to a running pod in kind, automatically. No
security gates yet. We build the "happy path" first so Part 2 has something
real to attack and Part 3 has something real to harden.

> **How to read these labs.** Each lab has a short *What you're doing / why*
> note, then a command block you can copy-paste, then *what you should see*.
> Run the commands in order, in your WSL/Linux/macOS terminal, from inside
> `~/practice-lab-<name>`. If anything errors, run `make doctor` first.

---

## Lab 0 — Prerequisites

**What you're doing:** checking that the eight tools the course needs are
installed. You only install these eight; every *scanner* later (Trivy, Semgrep,
Gitleaks, ZAP…) runs as a container, so you never install those.

| Tool | What it is / why it's here |
|---|---|
| **docker** | runs containers — the engine everything else rides on |
| **kind** | "Kubernetes IN Docker" — your real cluster, running locally, no cloud |
| **kubectl** | the command you talk to Kubernetes with |
| **git** | version control; the labs and the pipeline are driven by git |
| **make** | the command runner — every lab step is a `make <target>` |
| **gh** | GitHub CLI — creates your repo, logs you in, sets secrets |
| **python3** | runs the Part 2 attacker box and the Part 4 detector |
| **cosign** | signs and verifies container images (Part 3) |

Each command below just prints a version — if one errors, that tool is missing:

```bash
docker version        # Docker running
kind version          # >= 0.33
kubectl version --client
git --version
make --version
gh --version          # GitHub CLI, logged in: gh auth login
python3 --version     # Part 2 attacker box, Part 4 detector
cosign version        # Part 3: the pipeline signs images on your machine
```

Then, from the repo folder, `make doctor` checks all of it (plus Docker
memory and free ports) and prints the exact fix for anything wrong.

Install anything missing (macOS: `brew install kind kubectl gh make python3 cosign`; Linux/WSL: see
`STUDY_GUIDE.md` section 3). You do
**not** install trivy/semgrep/gitleaks/etc. — they run as containers.

---

## Lab 1 — Make the lab your own repository

**What you're doing:** copying the course into a brand-new git repo of your own
and pushing it to GitHub. **Why:** GitHub only runs pipeline workflows from the
**root** of a repository, and later labs register a runner and set secrets on
*your* repo — so you need your own copy, not the shared course folder.

```bash
NAME=yourname   # your first name, lowercase, e.g. alice
git clone https://github.com/DevOpswith-Kosa/devsecops-lab-devopswithkosa.git ~/devsecops-course
~/devsecops-course/scripts/new-lab-repo.sh ~/practice-lab-$NAME
cd ~/practice-lab-$NAME
gh auth status || gh auth login   # log in to GitHub if you aren't already
gh repo create practice-lab-$NAME --private --source . --push
```

- `git clone` downloads the course.
- `NAME=...` sets your name once. Your folder and your GitHub repo are both
  called `practice-lab-<name>` (e.g. `practice-lab-alice`), so every learner's
  copy is clearly separate from the course repo `devsecops-lab-devopswithkosa`.
- `new-lab-repo.sh` copies it into `~/practice-lab-<name>` as a fresh git repo (no
  course history).
- `gh repo create … --source . --push` makes a **private** GitHub repo and
  pushes your copy to it.

From now on, work in `~/practice-lab-<name>`.

---

## Lab 2 — Bring up the platform

**What you're doing:** starting the two pieces of local infrastructure the
pipeline needs — a **container registry** (where built images are stored) and a
**kind cluster** (where they run).

```bash
make up        # creates the local registry + the kind cluster (1–3 min)
make status
```

- `make up` starts a registry at `localhost:5001` and a one-node Kubernetes
  cluster, then creates two **namespaces** (isolated areas) called `dev` and
  `prod`.
- `make status` is your dashboard: it should show the registry and cluster as
  ✔.

Those two namespaces start with **no** security restrictions — that is the
insecure baseline Part 2 relies on.

Look at what `make up` did: open `platform/up.sh`. Notice the cluster is created
with a fixed API address (`127.0.0.1:6443`) and an **audit log** (a record of
everything done to the cluster) — you'll use both later.

---

## Lab 3 — Build, test and deploy by hand

**What you're doing:** running the pipeline's stages yourself, one command at a
time, before you automate them — so the pipeline holds no mystery. This is the
core loop of CI/CD: **test → build → ship → run.**

```bash
make test                     # pytest in a container
make build push               # build the image, push to localhost:5001, print its digest
make deploy-insecure          # apply the (insecure) Part 1 manifests to dev with YOUR kubeconfig
make status                   # dev should show the image and "ready 1/1"
curl localhost:8080/version   # the app, served from the cluster
curl -XPOST localhost:8080/api/notes -H 'content-type: application/json' -d '{"title":"hello"}'
curl localhost:8080/
```

What each step is:

- `make test` runs the unit tests (**pytest**) inside a throwaway Python
  container — same result on any machine.
- `make build push` builds the container image, pushes it to your local
  registry, and prints its **digest** (a `sha256:…` hash — the image's exact
  fingerprint; remember this, Part 3 deploys *by* digest).
- `make deploy-insecure` applies the Part 1 Kubernetes manifests to the `dev`
  namespace, so the app starts running in the cluster.
- The `curl` commands talk to the running app on `http://localhost:8080`.

Read `ci/render.sh` and `k8s/insecure/` to see exactly what was deployed.

> The Part 1 deployment (`k8s/insecure/`) is weak on purpose — root, writable
> filesystem, an over-privileged ServiceAccount token mounted in the pod, no
> limits, a mutable `:dev` tag. Every one of those is a door Part 2 walks
> through and Part 3 closes. Read the `(!)` comments in that file now.

---

## Lab 4 — Put a self-hosted runner on your machine

**What a runner is:** the machine that actually executes a GitHub Actions
workflow. GitHub's *cloud* runners can't reach a cluster that only exists on
your laptop — so you register a **self-hosted runner**, which runs the workflow
*on your machine*, where it can reach your cluster. (That convenience is also
Part 2's first target: a runner executes whatever a workflow tells it to.)

```bash
make runner-install   # registers the runner for THIS repo automatically
make runner-start
make status           # "self-hosted runner: ✔ running"
```

- `runner-install` downloads and registers the runner against your repo (it
  uses `gh` for a one-time token).
- `runner-start` runs it in the background, waiting for jobs.

---

## Lab 5 — The automated pipeline (insecure)

**What you're doing:** letting GitHub run the whole test→build→push→deploy loop
for you on every push. The workflow file `.github/workflows/10-ci-insecure.yml`
describes those steps.

First the pipeline needs a credential to reach your cluster. For now that is a
long-lived admin **kubeconfig** stored as a GitHub **secret** (Part 3 replaces
this with something far safer):

```bash
kubectl --context kind-devsecops config view --raw --minify --flatten \
  | gh secret set KUBECONFIG_ADMIN
```

That command exports your cluster credential and pipes it into a repo secret
named `KUBECONFIG_ADMIN`. Now trigger the pipeline with an empty commit:

```bash
git commit --allow-empty -m "trigger the pipeline"
git push
sleep 5 && gh run watch      # give GitHub a few seconds to start the run
```

- `git push` sends the commit to GitHub, which starts the workflow.
- `gh run watch` streams the run live in your terminal. If it says
  `found no in progress runs`, it ran too early: run `gh run watch` again,
  or see past runs with `gh run list`.

Watch it test, build and deploy to `dev`. **You're done when** the run ends
green and `make status` shows `dev  localhost:5001/kubenotes:dev  ready 1/1`.

> **Why is my pod not new?** Check `kubectl -n dev get pods`: the pod's
> `AGE` did **not** reset, and the deploy log says `deployment.apps/kubenotes
> unchanged`. That is expected. The commit was empty, so the image is
> identical, and the pipeline always deploys the same tag `kubenotes:dev`.
> Kubernetes sees no change, so it keeps the old pod. Even a real code change
> would not roll out on its own: that is the weakness marked
> `(!) mutable tag, not a digest` in the workflow, and Part 3 fixes it by
> deploying by digest. To get a fresh pod now:
>
> ```bash
> kubectl -n dev rollout restart deploy/kubenotes
> kubectl -n dev get pods     # new pod, AGE a few seconds
> ```

It is the only workflow that runs for now: the secure pipelines wait in
`ci/workflows/` until you turn them on in Part 3 (Lab 14).

**You now have CI/CD.** Read `10-ci-insecure.yml` top to bottom — every line
marked `(!)` is a weakness. In Part 2 you exploit them.

---

## Part 1 recap — what you learned

Stop here for ten minutes before Part 2. This section ties the five labs
together: what you built, how the pipeline works, and how the same thing looks
in a real company running in the cloud.

### What you did, lab by lab

| Lab | What you did | Why it matters |
|---|---|---|
| 0 | Installed docker, kind, kubectl, git, make, gh | The toolbox every pipeline needs |
| 1 | Copied the course into your own repo `practice-lab-<name>` | GitHub only runs workflows from the root of *your* repo |
| 2 | `make up`: a local registry + a kind cluster with `dev` and `prod` | The two places a pipeline delivers to: an **artifact store** and a **runtime** |
| 3 | Ran test → build → push → deploy **by hand** | Every pipeline is just these commands, run automatically |
| 4 | Registered a **self-hosted runner** on your machine | The worker that executes the pipeline, and can reach your cluster |
| 5 | Pushed a commit and watched the pipeline deploy to `dev` | **Continuous delivery**: every push to `main` ends up running |

### What you built

```mermaid
flowchart LR
  dev([You]) -- git push --> gh[GitHub repo<br/>practice-lab-name]
  gh -- "job: 10-ci-insecure.yml" --> runner

  subgraph laptop[Your laptop / WSL]
    runner[Self-hosted runner]
    reg[(Local registry<br/>localhost:5001)]
    subgraph kind[kind cluster: devsecops]
      devns[namespace dev<br/>kubenotes pod]
      prodns[namespace prod<br/>empty for now]
    end
    runner -- "docker push" --> reg
    runner -- "kubectl apply<br/>(admin kubeconfig secret)" --> devns
    reg -- "image pull" --> devns
  end

  browser([curl / browser]) -- "localhost:8080" --> devns
```

| Piece | What it is here | Its job in any pipeline |
|---|---|---|
| **kubenotes** | A small Python (Flask) notes API in `app/` | The thing being delivered |
| **Dockerfile** | Multi-stage build, pinned dependencies | Turns source code into a portable **image** |
| **Registry** `localhost:5001` | A `registry` container on your machine | Stores built images (the **artifacts**) |
| **kind cluster** `devsecops` | Kubernetes running inside Docker | Where the app runs |
| **Namespaces** `dev`, `prod` | Two isolated areas in one cluster | Stand-ins for separate environments |
| **Self-hosted runner** | GitHub's runner program on your laptop | Executes the workflow's steps |
| **Workflow** `.github/workflows/10-ci-insecure.yml` | The pipeline, written as YAML | Says *what* runs, *when*, and *where* |
| **Secret** `KUBECONFIG_ADMIN` | Your cluster's admin credential, stored in GitHub | Lets the pipeline talk to the cluster |

### The pipeline, step by step

```mermaid
flowchart LR
  A[git push<br/>to main] --> B[Checkout<br/>code]
  B --> C[Test<br/>make test]
  C --> D[Build image<br/>docker build]
  D --> E[Push image<br/>to registry]
  E --> F[Deploy to dev<br/>kubectl apply]
  F --> G[Wait for rollout<br/>rollout status]
```

| Stage | The exact line in `10-ci-insecure.yml` | What happens | If it fails |
|---|---|---|---|
| **Trigger** | `on: push: branches: [main]` | Any push to `main` starts a run | Nothing runs |
| **Where** | `runs-on: [self-hosted, devsecops]` | GitHub hands the job to *your* runner | The job waits in "Queued" (is the runner running? `make status`) |
| **Checkout** | `uses: actions/checkout@v5` | Downloads the commit onto the runner | — |
| **Test** | `make test` | pytest runs in a Python container | The pipeline stops: broken code never ships |
| **Build** | `docker build -t …:dev -t …:$SHA app` | Builds the image, tagged `dev` and with the commit SHA | Stops: no image |
| **Push** | `docker push …` | Uploads both tags to `localhost:5001` | Stops: the cluster can't pull it |
| **Deploy** | `kubectl -n dev apply -f k8s/insecure/` + `set image` | Updates the Deployment in `dev` | Stops: check the kubeconfig secret |
| **Verify** | `kubectl rollout status --timeout=120s` | Waits until the new pod is ready | Fails the run if the pod never becomes ready |

**CI vs CD.** *Continuous Integration* is the first half: every change is
automatically tested and built, so you find problems minutes after the push.
*Continuous Delivery/Deployment* is the second half: every good build is
automatically shipped to an environment. Your pipeline does both in one job.

### This lab vs a real cloud pipeline

Everything here is a **local simulation** of what a company runs in the cloud.
The ideas are identical; only the hosting changes.

| In this lab | In a real company (cloud) | Examples |
|---|---|---|
| kind cluster on your laptop | Managed Kubernetes | Amazon EKS, Azure AKS, Google GKE |
| Registry at `localhost:5001` | Managed container registry | Amazon ECR, Azure ACR, Google Artifact Registry, GHCR, Docker Hub |
| Self-hosted runner on your laptop | GitHub-hosted runners (fresh VM per job), or a self-hosted runner fleet inside the company network | `ubuntu-latest`, Actions Runner Controller on Kubernetes |
| `dev` and `prod` **namespaces** in one cluster | Separate clusters, often in separate cloud accounts | `dev-cluster` in a dev account, `prod-cluster` in a prod account |
| Admin kubeconfig stored as a GitHub secret | **OIDC federation**: short-lived tokens, no stored secret | AWS IAM role for GitHub OIDC, Azure workload identity federation, GCP Workload Identity Federation *(you build this in Part 3, Lab 12)* |
| `kubectl apply` from the pipeline | Helm / Kustomize, often **GitOps** (the cluster pulls its desired state from git) | Argo CD, Flux |
| `localhost:8080` through a NodePort | Load balancer + Ingress + DNS + TLS certificate | AWS ALB, Azure Application Gateway, NGINX Ingress, cert-manager |
| Mutable tag `:dev` | Immutable tag (commit SHA) or **digest** | `app@sha256:…` *(Part 3)* |
| Push to `main` deploys straight away | Pull request + review, then deploy to dev → staging → **manual approval** → prod | GitHub Environments with required reviewers |
| No scanning | Security gates on every run | SAST, dependency scan, image scan, IaC scan, secret scan *(Part 3)* |
| `make status` / `kubectl get pods` | Monitoring, logs and alerts | Prometheus + Grafana, CloudWatch, Azure Monitor, Datadog |

A typical production pipeline in the cloud looks like this. Compare it with
yours above: the backbone (test → build → push → deploy) is the same.

```mermaid
flowchart LR
  PR[Pull request] --> CI[CI: lint, test,<br/>SAST, dependency scan]
  CI --> Review[Code review<br/>+ merge to main]
  Review --> Build[Build image,<br/>scan + sign it]
  Build --> Reg[(Cloud registry<br/>ECR / ACR / GAR)]
  Reg --> Dev[Deploy to dev<br/>via OIDC]
  Dev --> Stg[Deploy to staging<br/>+ smoke tests]
  Stg --> Approve{Manual<br/>approval}
  Approve --> Prod[Deploy to prod<br/>by digest]
  Prod --> Mon[Monitor + alert]
```

### Commands you used in Part 1

| Command | What it does |
|---|---|
| `make doctor` | Checks the machine: tools, versions, Docker, RAM, ports, gh login |
| `make up` / `make down` | Create / delete the registry and the kind cluster |
| `make status` | Dashboard: registry, cluster, runner, what runs in `dev` and `prod` |
| `make test` | Unit tests (pytest) in a container |
| `make build push` | Build the image, push it, print its digest |
| `make deploy-insecure` | Deploy the Part 1 manifests to `dev` by hand |
| `make runner-install` / `make runner-start` | Register / start the self-hosted runner for this repo |
| `gh secret set KUBECONFIG_ADMIN` | Store the cluster credential as a repo secret |
| `git push` then `gh run watch` | Trigger the pipeline and follow it live |
| `gh run list` / `gh run view <id> --log` | List past runs / read a run's full log |
| `kubectl -n dev get pods` | See the app's pods |
| `kubectl -n dev rollout restart deploy/kubenotes` | Force a fresh pod with the same image |
| `curl localhost:8080/version` | Talk to the running app |

### What a pipeline needs (checklist)

To build this kind of pipeline anywhere, you always need these six things:

1. **Source repo** with the code, the Dockerfile and the deployment manifests (here: your `practice-lab-<name>`).
2. **Pipeline definition**: the workflow YAML (here: `10-ci-insecure.yml`).
3. **A runner** that can reach both the registry and the cluster.
4. **A registry** to store images.
5. **A cluster** (or any runtime) to deploy to.
6. **Credentials** for the runner to push and deploy, ideally short-lived (Part 3).

### Check yourself

You're ready for Part 2 if you can answer these without looking:

1. What triggers the pipeline, and where does the job actually run?
2. Why couldn't a GitHub-hosted (cloud) runner deploy to your kind cluster?
3. What stops a broken commit from being deployed?
4. Why did an empty commit *not* give you a new pod? (Hint: `:dev`.)
5. Which file holds the cluster credential, and how long is it valid for?
6. Name the cloud services that would replace kind, the local registry and the kubeconfig secret.

<details>
<summary><b>Show answers</b> (try first, then check)</summary>

**1. What triggers the pipeline, and where does the job run?**
A push to `main` (`on: push: branches: [main]`), or a manual run
(`workflow_dispatch`). The job runs on **your self-hosted runner on your own
machine** (`runs-on: [self-hosted, devsecops]`), not on GitHub's servers.
GitHub only decides *when* to run; your machine does the work.

**2. Why couldn't a GitHub-hosted runner deploy to your kind cluster?**
The cluster (`127.0.0.1:6443`) and the registry (`localhost:5001`) exist only
on your machine. A GitHub-hosted runner is a VM in GitHub's cloud, where
`localhost` means *that VM*. It has no network path to your laptop, so it can
reach neither. That is why Lab 4 puts the runner on your machine.

**3. What stops a broken commit from being deployed?**
The **Test** step (`make test`) runs before build and deploy. If a test fails,
the job stops and nothing is built or deployed. `kubectl rollout status
--timeout=120s` is a second safety net: if the new pod never becomes ready,
the run fails. Tests are the *only* gate in Part 1; Part 3 adds security scans.

**4. Why did an empty commit not give you a new pod?**
No code changed, so the image is identical, and the pipeline always deploys
the same **mutable tag** `kubenotes:dev`. Kubernetes sees the Deployment is
`unchanged` and keeps the old pod. Even a real code change would not roll out
on its own for the same reason: the weakness `(!) mutable tag, not a digest`,
fixed in Part 3 by deploying **by digest** (`@sha256:…`).

**5. Which file holds the cluster credential, and how long is it valid?**
The **kubeconfig** for the `kind-devsecops` context. Lab 5 exports it and
stores it as the GitHub secret **`KUBECONFIG_ADMIN`**; each run writes it to
`/tmp/kubeconfig` on the runner. It holds a **cluster-admin client certificate
valid for about a year** (kubeadm's default) that cannot easily be revoked.
Whoever copies it controls the cluster for that whole time: Part 2's attack A1
steals it, and Part 3 (Lab 12) replaces it with short-lived OIDC tokens.

**6. Which cloud services would replace kind, the registry and the kubeconfig secret?**

| In this lab | In the cloud |
|---|---|
| kind cluster | Amazon EKS, Azure AKS, Google GKE |
| `localhost:5001` registry | Amazon ECR, Azure ACR, Google Artifact Registry, GHCR |
| `KUBECONFIG_ADMIN` secret | GitHub **OIDC federation** with the cloud's identity service (AWS IAM role for GitHub OIDC, Azure workload identity federation, GCP Workload Identity Federation): short-lived tokens, no stored secret |

</details>

### Interview questions — Part 1

Questions like these come up in DevOps, platform and DevSecOps interviews.
Everything you need to answer them, you did in Part 1. Answer out loud first,
then open the model answer. Interviewers care less about exact wording than
about whether you can **explain why** and give a **real example**.

#### Fundamentals

**1. What is CI/CD? What's the difference between continuous delivery and continuous deployment?**

<details><summary>Model answer</summary>

**CI (continuous integration):** every change is merged often and automatically
built and tested, so problems show up minutes after a push. **Continuous
delivery:** every change that passes is *ready* to release, but a human presses
the button for production. **Continuous deployment:** every change that passes
goes to production automatically, with no human step. *Example:* our Part 1
pipeline does CI plus continuous deployment to `dev` on every push to `main`.
</details>

**2. Explain workflow, job, step and runner in GitHub Actions.**

<details><summary>Model answer</summary>

A **workflow** is the YAML file in `.github/workflows/` plus its triggers
(`on:`). It contains one or more **jobs**; each job runs on one **runner** (the
machine that executes it, chosen with `runs-on:`). A job is a list of
**steps**, each either a shell command (`run:`) or a reusable action
(`uses:`). Jobs run in parallel unless one `needs:` another.
</details>

**3. Image vs container vs registry?**

<details><summary>Model answer</summary>

An **image** is the packaged, read-only template (app + dependencies), built
from a Dockerfile. A **container** is a running instance of an image. A
**registry** stores and serves images (ECR, ACR, Artifact Registry, GHCR,
Docker Hub; in our lab, `localhost:5001`). The pipeline pushes to the
registry; the cluster pulls from it.
</details>

**4. Why use a multi-stage Dockerfile?**

<details><summary>Model answer</summary>

The first stage has the build tools (compilers, pip, headers); the final stage
copies in only what's needed to *run*. The result is a smaller image with fewer
packages, which means faster pulls and a smaller attack surface (fewer CVEs).
</details>

**5. Pod vs Deployment vs Service in Kubernetes?**

<details><summary>Model answer</summary>

A **Pod** is one or more containers scheduled together; it is disposable. A
**Deployment** keeps the desired number of identical pods running and handles
rolling updates and rollbacks. A **Service** gives those pods one stable
network address and load-balances across them (in our lab a NodePort, reached
at `localhost:8080`).
</details>

**6. Is a namespace a security boundary?**

<details><summary>Model answer</summary>

Not on its own. A namespace is a naming and organisation boundary. It becomes a
real security boundary only when combined with **RBAC** (who can do what in it),
**Pod Security** (what pods may run), **NetworkPolicies** (who can talk to
whom) and **resource quotas**. Our `dev` and `prod` namespaces start with none
of these, which is exactly what Part 2 exploits. In production, `dev` and
`prod` usually live in separate clusters or cloud accounts.
</details>

#### Applied

**7. GitHub-hosted vs self-hosted runners: when would you use each, and what are the risks?**

<details><summary>Model answer</summary>

**GitHub-hosted:** a fresh VM per job, patched by GitHub, nothing to maintain,
but it can only reach public endpoints. **Self-hosted:** needed when the job
must reach private networks (a private cluster, an internal registry), or needs
special hardware. *Risk:* it runs whatever the workflow says, on your network,
and a non-ephemeral runner keeps state between jobs. Never attach one to a
public repo where fork pull requests can trigger it. Prefer ephemeral runners
(one job, then destroyed), e.g. Actions Runner Controller on Kubernetes.
</details>

**8. How should a pipeline authenticate to a cluster or cloud? What's wrong with storing a kubeconfig as a secret?**

<details><summary>Model answer</summary>

A stored kubeconfig or access key is **long-lived** (ours: cluster-admin for
about a year), usually **over-privileged**, and anyone who reads it once keeps
access. The better pattern is **OIDC federation**: GitHub issues a short-lived
signed token for each run, and the cloud (or cluster) trusts tokens only from a
specific repo and branch, exchanging them for minutes-long, least-privilege
credentials. Nothing is stored, so there's nothing to steal. Part 3, Lab 12
builds this.
</details>

**9. Image tag vs digest: why does it matter?**

<details><summary>Model answer</summary>

A **tag** (`:dev`, `:latest`, `:1.4`) is a movable label; anyone with push
access can point it at a different image. A **digest** (`@sha256:…`) is the
hash of the image content and can never change. Deploying by digest guarantees
that what runs is exactly what was built, scanned and approved. It also makes
every deploy a visible change, so Kubernetes always rolls out the new version.
</details>

**10. How does a Deployment roll out a new version, and how do you roll back?**

<details><summary>Model answer</summary>

Changing the pod template (for example the image) triggers a **rolling
update**: new pods start, and old ones are removed once the new ones are ready,
following `maxSurge`/`maxUnavailable`. `kubectl rollout status` waits for it to
finish; readiness probes decide when a pod counts as ready. To roll back:
`kubectl rollout undo deploy/<name>` (or `--to-revision=N`), or, in GitOps,
revert the commit.
</details>

**11. Your pipeline is green, but the running pod didn't change. How do you troubleshoot?**

<details><summary>Model answer</summary>

Check the deploy log: does it say `deployment ... unchanged`? Compare the
deployed image with what was built: `kubectl get deploy -o
jsonpath='{..image}'` and the pod's `imageID`. The classic cause is a
**mutable tag**: the same tag means an unchanged spec, so no rollout (exactly
what you saw in Lab 5). Fixes: deploy by digest or a unique tag per commit
(the commit SHA); short-term, `kubectl rollout restart`. Also check
`imagePullPolicy`, because a node may reuse a cached image under the same tag.
</details>

**12. What does "build once, deploy many" mean?**

<details><summary>Model answer</summary>

Build the image **once**, then promote that *same* artifact (same digest)
through dev → staging → prod, changing only configuration. Rebuilding per
environment can produce a different image than the one you tested. It also
keeps a clear audit trail: prod runs the exact digest that passed every check.
</details>

#### Design and senior-level

**13. Design a CI/CD pipeline for a team deploying to EKS (or AKS/GKE).**

<details><summary>Model answer</summary>

Pull request → CI runs lint, unit tests, SAST, dependency and secret scans →
review and merge to `main` → build the image once, scan it, generate an SBOM,
sign it, push to ECR → deploy to `dev` using OIDC (no stored keys) → automated
smoke tests → staging → **manual approval** (GitHub Environments with required
reviewers) → prod, deployed **by digest** → monitoring and alerts on the
rollout. On the cluster side: admission policies (Gatekeeper/Kyverno) so only
signed images from your registry can run, and Pod Security `restricted`.
</details>

**14. Push-based deployment (kubectl from CI) vs GitOps (Argo CD/Flux): trade-offs?**

<details><summary>Model answer</summary>

**Push** (what Part 1 does): simple, but CI needs cluster credentials, and the
cluster can drift from git without anyone noticing. **GitOps / pull:** an agent
*inside* the cluster pulls the desired state from git and keeps it in sync. CI
never needs cluster credentials, drift is corrected automatically, and git is
the audit log (rollback = `git revert`). The cost is another system to run and
learn. Most teams at scale choose GitOps for clusters.
</details>

**15. Our workflow has `permissions: write-all` and `uses: actions/checkout@v5`. What would you change, and why?**

<details><summary>Model answer</summary>

Set the `GITHUB_TOKEN` to **least privilege**: `permissions: contents: read` at
the top, and grant more only to the job that needs it (e.g. `id-token: write`
for OIDC). **Pin actions to a full commit SHA** instead of a tag, because a tag
can be moved to malicious code (a supply-chain attack) and the job runs with
your secrets. Tools like Dependabot can keep the pinned SHAs up to date.
Part 3, Lab 14 does both.
</details>

**16. How would you keep a pipeline fast as the project grows?**

<details><summary>Model answer</summary>

Cache dependencies and Docker layers (order the Dockerfile so rarely-changing
layers come first), run independent jobs in parallel (tests and scans), only run
what changed (path filters, monorepo tooling), use smaller base images, and
fail fast: put the cheapest checks first. Measure before optimising: look at
which steps actually take the time.
</details>


### What's wrong with it (the Part 2 preview)

- the runner executes on your machine with broad access
- the cluster credential is a long-lived, all-powerful secret
- nothing scans the code, dependencies, image, or manifests
- the deployment runs as root with a powerful token inside the pod
- images deploy by a **mutable tag**, so "what's running" can change silently

## Before Part 2 — the OWASP lists you'll meet

Part 2 labels every attack with an **OWASP** risk ID, like `CICD-SEC-4` or
`A05:2025`. Read this once so those labels mean something.

**OWASP** (the Open Worldwide Application Security Project) is a non-profit
that publishes free, community-written security standards. Its **Top 10**
lists are the most common way the industry names security risks, so you'll see
them in job interviews, audits, scanner reports and security tickets.

This course uses two of them.

### 1. OWASP Top 10 CI/CD Security Risks (the main list for this course)

Risks in **how software is built and delivered**: the pipeline, its
credentials and its artifacts.

| ID | Risk | In plain words | In this course |
|---|---|---|---|
| CICD-SEC-1 | Insufficient Flow Control Mechanisms | Code can reach production without review or approval | Partly: `prod` environment with reviewers (`21-cd.yml`), branch protection |
| CICD-SEC-2 | Inadequate Identity and Access Management | Too many accounts, too much access, identities nobody manages | Partly: per-environment OIDC identities (Lab 12) |
| CICD-SEC-3 | Dependency Chain Abuse | Malicious or compromised packages pulled into the build | Partly: Trivy dependency scan (`make scan-deps`), pinned dependencies |
| **CICD-SEC-4** | **Poisoned Pipeline Execution (PPE)** | An attacker gets *their* commands run by your pipeline | ✔ **Attack A1** (Labs 6–8), fixed in Labs 13–14 |
| CICD-SEC-5 | Insufficient Pipeline-Based Access Controls (PBAC) | A pipeline job can do far more than its task needs | Partly: `permissions: write-all` → least privilege (Lab 14) |
| **CICD-SEC-6** | **Insufficient Credential Hygiene** | Long-lived, over-powered, easy-to-leak secrets | ✔ **Attack A1** steals `KUBECONFIG_ADMIN`, fixed by OIDC (Lab 12) |
| CICD-SEC-7 | Insecure System Configuration | Runners, registries and CI servers set up insecurely | Partly: self-hosted runner risks, kube-bench (Lab 16b) |
| CICD-SEC-8 | Ungoverned Usage of 3rd Party Services | Third-party actions and integrations with unchecked access | Partly: actions pinned to commit SHAs (Lab 14) |
| **CICD-SEC-9** | **Improper Artifact Integrity Validation** | Nothing proves the artifact you deploy is the one you built | ✔ **Attack A3**, fixed by digests + cosign (Labs 16–17) |
| **CICD-SEC-10** | **Insufficient Logging and Visibility** | Attacks happen and nobody can see them | ✔ **Part 4**: audit log, detection, alerts |

### 2. OWASP Top 10 (web applications), 2025 edition

Risks in the **application itself**. The 2025 edition is the current one;
older material uses the 2021 numbers (for example, Injection was **A03:2021**
and is **A05:2025**).

| ID | Risk | In this course |
|---|---|---|
| A01:2025 | Broken Access Control | Partly: over-broad RBAC in the Part 1 pod (A2), tight RBAC in Part 3 |
| A02:2025 | Security Misconfiguration | ✔ The insecure Part 1 pod and cluster (A2), hardened in Part 3 |
| A03:2025 | Software Supply Chain Failures | ✔ A1 and A3; SCA, SBOM and signing in Part 3 |
| A04:2025 | Cryptographic Failures | Not covered |
| **A05:2025** | **Injection** | ✔ **Attack A4**: command injection + SQL injection (Lab 10b) |
| A06:2025 | Insecure Design | Not covered directly |
| A07:2025 | Authentication Failures | Not covered |
| A08:2025 | Software or Data Integrity Failures | ✔ A3: an unsigned image deployed; fixed with cosign (Lab 17) |
| A09:2025 | Security Logging & Alerting Failures | ✔ Part 4: detection and alerting |
| A10:2025 | Mishandling of Exceptional Conditions | Not covered |

### Other OWASP resources in this course

| Resource | What it is | Where |
|---|---|---|
| **OWASP ZAP** | A free dynamic scanner (DAST) that attacks a running web app | Lab 17b, `make dast` |
| **OWASP ASVS** | A detailed checklist of security requirements for applications | Referenced in `docs/architecture.md` |
| **OWASP Top 10 for LLM Applications** | Risks of apps that use AI models (prompt injection, data leaks…) | Relevant to the AI tools in Part 4 |
| **OWASP CI/CD Security Cheat Sheet** | Practical hardening advice for pipelines | Good companion to Part 3 |

You'll also see **CWE** IDs in scanner output (for example CWE-89 for SQL
injection). CWE is a catalogue of weakness types run by MITRE, not OWASP; the
OWASP lists group many CWEs into each risk.

**Links:**
[OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) ·
[OWASP Top 10:2025](https://owasp.org/Top10/2025/) ·
[OWASP CI/CD Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/CI_CD_Security_Cheat_Sheet.html) ·
[OWASP ZAP](https://www.zaproxy.org/) ·
[OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) ·
[OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) ·
[CWE (MITRE)](https://cwe.mitre.org/)

→ Continue to **`labs/part2.md`** and attack it.
