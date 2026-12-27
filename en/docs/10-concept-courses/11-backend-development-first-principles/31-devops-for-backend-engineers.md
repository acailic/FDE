<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/31-后端工程师的DevOps.md sha256:12ec282e2cf44392165630a2b94b1f51b32d37a819dde883172d355098a3ba1e -->
# 31 · DevOps for backend engineers

One-sentence intuition: DevOps is not "ops pressing the buttons for you" — it is turning "the backend on your local localhost" into "a service on the internet that ships continuously, is observable, and can be rolled back" — making deployments small, cheap and boring, and thereby fast and stable.

## What problem this lesson solves

Up to this lesson, requests, handlers, databases... have almost all run on **your own machine, localhost**, out of the users' reach. This lesson answers:

1. How does code go from a commit to a service reachable on the public internet?
2. While you change code every day, how does the service stay alive, and how do you update it with near-zero downtime?
3. What do builds, containers, orchestration, CI/CD, infrastructure as code, and reliability (SLOs/on-call) each solve?

Large traditional companies used to split into two teams:

| Team | Measured on | Tendency |
|------|------|------|
| Development (writes code) | Speed of shipping features | **deploy more** |
| Operations (runs the machines) | Fewer production outages | **deploy less** (a deployment = added entropy/risk) |

When incidents happen they blame each other → releases stretch to weekly/biweekly. The **DevOps movement** is a set of practices and tooling culture that aligns the goals of development and operations: configuration goes into version control, one-click build/deploy, feature flags, shared observability... Its core pattern is:

> **Make deployments small, cheap, and boring** → then people dare to deploy many times a day.

This lesson gives backend engineers a **mental map** (it does not teach a full AWS/K8s certification): when you hear these words you won't be lost, and you'll know where to dig deeper.

---

## Core concepts in detail

### 1. What to measure: the four DORA numbers

The DORA team surveyed teams over many years and distilled four metrics:

| Type | Metric | Meaning |
|------|------|------|
| Speed | **Change lead time** | How long from commit to live in production |
| Speed | **Deployment frequency** | How often you deploy |
| Stability | **Change failure rate** | What share of deployments break production |
| Stability | **Failed deployment recovery** (MTTR) | How long to recover once broken |

A portrait from around 2024, as intuition:

- **Top group (about 20%)**: deploy on demand; commit → production often **&lt; 1 day**; failure rate about **5%**; recovery **&lt; 1 hour**
- **Bottom group**: 1–6 months between deployments; failure about **40%**; recovery takes **a week**

The counterintuitive conclusion: **teams that deploy more often tend to be more stable**. Speed and stability are not zero-sum.

Why: one release a month ≈ one bundle of 200 commits; when something breaks it's hard to locate, and the fix is another big bundle. Shipping per commit (or in very small bundles) → when something breaks you can tell almost immediately who changed what, while it's still fresh in your head, so the fix is fast.

**Rule of thumb: deploy as often as possible, keep each change as small as possible.**

---

### 2. Git branching: CI as a practice, and trunk vs Git-Flow

**Continuous integration (CI) as a practice**: everyone merges their work into the **shared trunk** at least once a day; each merge runs the full test suite in an automated build. What people call a "CI server" is merely a **tool that enforces the practice** — it can block a bad merge, but it can't force people to merge daily.

Why merge daily: two people each build a feature for three weeks and then merge → the branches have drifted enormously, resolving conflicts can take hours and easily destroys intent. Merge every day → you only fight "one day of drift"; conflicts take minutes.

**Branching models**:

| Model | Key points | Fits |
|------|------|------|
| **Git-Flow** (develop / release / hotfix / main) | Its own author said ten years later: too heavy for **continuously delivered web** apps | Desktop/mobile installers that must support multiple versions long term |
| **Trunk-based** | One main; short-lived feature branches (1–2 days) merged and deleted; releases cut from main | Web/backend where "production has exactly one current version" |

A big feature won't be done in two weeks? **Merge it into main, but keep it switched off behind a feature flag** — the code is already in production, invisible to users.

---

### 3. Builds and the pipeline

**Build**: source code → a runnable artifact (compile, pull dependencies, package into an artifact / binary / executable).

Consistent with twelve-factor: an ideal build **doesn't depend on what happens to be installed on the machine** — declare the compiler version and exact dependency versions → the same configuration should produce **byte-for-byte reproducible** output. Lock files (`go.sum`, `package-lock.json`...) are the manifest of reproducible inputs.

Examples:

- Go: `go build` + a pinned Go version + a committed `go.sum`
- Node: `npm ci` + a lockfile

Artifacts are usually **stamped with the commit hash** (sometimes plus a build ID), so a running process / health check can tell "is what's running the thing we just deployed".

**The deployment pipeline**: the series of stages source code passes through, ending in production. Ordering principle: **fast and cheap at the front; slow and expensive at the back**.

Typical: compile + unit tests (minutes, immediate feedback on failure) → integration tests / staging → push to production.

#### The five GitHub Actions words

| Term | Meaning |
|----|------|
| **Workflow** | YAML in the repo (usually in `.github/workflows/`): when to run and what to run |
| **Event** | The trigger: push, PR, schedule, manual |
| **Job** | A group of steps on one machine; can run in parallel or wait on each other |
| **Runner** | A temporary VM GitHub provides (or self-hosted); it's discarded after the run → **treat it as a brand-new machine every time** |
| **Step** | One command or action inside a job |

So almost every workflow starts with a checkout. Example shape: test → (on success) build and upload the artifact → image, and so on.

#### Secrets: repo secret vs OIDC

Pipelines eventually have to touch the cloud (push images, deploy). The long-standing approach: keep cloud credentials in a repo secret — simple, but **every job in that repo can use them**; once leaked, they can be abused anywhere until rotated.

Better: **OIDC (OpenID Connect)**. When a job starts, GitHub's IdP issues a **short-lived signed token** (claims: this repo, this branch, this workflow). The cloud side (e.g. AWS) trusts only tokens with "these claims", exchanges them for temporary credentials, and **they die when the job ends**. Far safer than permanent keys sitting in secrets.

#### Version numbers: libraries vs services

| Scenario | Versioning habit |
|------|----------|
| A **library** other people use | SemVer: `major.minor.patch` (breaking/feature/fix) |
| A **service you deploy yourself** | Users don't care about deployment numbers; tag images and the health endpoint with the **commit hash** (± build ID) |

---

### 4. Containers: why "just copy the binary" isn't enough

A Go binary copied from your laptop to a server can die over system library, certificate, or timezone database versions; Node 22 on your laptop against Node 18 in production also dies.

The idea: **ship not just the code but the environment it needs to run** (runtime, libraries, files, exact versions) — packaged as a **container**: a process with its own view of a filesystem, seeing only "the slice of the machine it needs".

#### A container ≠ a small virtual machine

| | Virtual machine | Container |
|--|--------|------|
| Kernel | **Its own complete OS kernel** | **Shares the host's kernel** |
| Isolation | Very strong, very heavy (GBs of RAM, slow boot) | The kernel uses namespaces/cgroups to create the "illusion" |
| Essence | An environment carved out by hardware partitioning | **An ordinary process** with special treatment (`ps` on the host can still see it) |

The isolation rests on three Linux capabilities: **namespaces, cgroups, and the layered filesystem (e.g. OverlayFS)**.

#### Namespaces: controlling "what you see"

Wrap a layer around global resources so a group of processes sees **its own copy**:

| Namespace | Effect, intuitively |
|-----------|----------|
| PID | Inside the container you are PID 1 and can't see outside processes |
| UTS | Your own hostname |
| Mount | Your own mount table / root directory |
| Network | Your own interfaces, ports, routes → **two containers can both listen on 80** |
| Also | IPC, user, cgroup, time, and more (about 8 kinds) |

You operate them with system calls: `clone` (a new process into a new namespace), `unshare`, `setns`. Docker/K8s ultimately land on these calls. The course demos Liz Rice's "Containers from Scratch" in a few dozen lines of Go: `clone` + new UTS/PID/mount → `chroot` into an Ubuntu root → mount proc → start a shell.

#### cgroups: controlling "how much you can use"

Namespaces don't govern resource usage. A cgroup limits memory/CPU/process count in `/sys/fs/cgroup` using directories and files (e.g. `memory.max`, `cpu.max`, `pids.max`). When K8s says "512Mi of memory" that ≈ the kubelet writing a number into `memory.max`; exceed it → the kernel OOM killer → the familiar **OOMKilled**.

#### Images, layers, the Dockerfile

- **Layer**: a tarball of one set of file changes (adds/changes/deletes)
- **Image**: a stack of layers; at runtime OverlayFS: read-only lower layers + a writable upper layer, merged into one view; writes trigger a copy-up
- Start 10 containers from the same image → they **share the lower layers**, each with a thin writable layer; stop the container and the writable layer is gone → **the filesystem is disposable** (twelve-factor: state lives outside)

Image identity: blobs (by SHA-256) + a config JSON (layer order, CMD, ENV, WORKDIR, ports...) + a manifest; **the digest = the hash of the manifest**. Tags (`ubuntu:24.04`, `myapp:v2.3.1`) point at digests. Shared layers are deduplicated by digest.

**Dockerfile caching**: top to bottom, **everything from the first instruction whose input changed gets rebuilt**. Optimizations:

1. COPY the dependency manifests first (`go.mod` / `package.json`...) → install dependencies → then COPY the source (code changes daily, dependencies rarely → fewer rebuilds)
2. For compiled languages use **multi-stage**: one stage with the compiler produces the binary; a second stage on a minimal base image only COPYs the binary → a much smaller image

#### Registries, runtimes, and OCI

**Registry**: an HTTP service that stores images; push after building, pull before running — because in a pipeline the build and the run may not happen on the same machine. Objects: blobs (by digest) and manifests (by tag/digest). After a small code change a pull often takes only seconds (the lower layers are already on the machine).

Docker Hub, GHCR, and each cloud's ECR/GCR/ACR; you can also self-host.

The `docker run` path, intuitively: CLI → **dockerd** → **containerd** (images and lifecycle) → **runC** (the actual `clone`/cgroup writes/`chroot`/exec). The split serves the **OCI** standards: image layout, how the runtime gets told what to do, how a registry serves things → an image Docker built can run on K8s, which only speaks containerd + CRI.

**Checklist for a good image**: small; **one process** (no init/cron kitchen sink); **non-root**; **pin the base image version** (never `latest`); **scan** for known CVEs (check the package list against public vulnerability databases).

PaaS offerings (Render, Railway...) often use **buildpacks / Nixpacks**: they inspect `package.json` / `go.mod` and build the image automatically, so you can skip writing a Dockerfile.

---

### 5. Going live on one machine: systemd, a reverse proxy, TLS, Kamal

Running a service on one machine ≈ three things:

1. **The process**: starts at boot, restarts on crash → on Linux usually a **systemd** unit (user, command, `Restart=on-failure`; logs go to the journal → `journalctl`)
2. **The reverse proxy**: terminates TLS on 80/443 and forwards to the app port → Nginx / **Caddy**
3. **Logs**: readable somewhere

Domain DNS → the machine's IP; the firewall admits 80/443 → the reverse proxy → the process inside the container (in the unit, often `docker run`).

**TLS certificates**: the **ACME** protocol + **Let's Encrypt** (a free CA). The client generates a key → a challenge (HTTP-01 places a token, or DNS-01) → the CA verifies from multiple vantage points that you control the domain → signs the certificate. Certificates commonly last **90 days**, and clients auto-renew around 60 — the short lifetime bounds the window of a stolen key. Caddy usually has automatic certificate request/renewal built in.

Users grow → **horizontal scaling** (add machines, rather than inflating one machine forever — see the scaling lesson). With multiple machines: pull the new image on each, start new, stop old, and keeping it **zero-downtime** is a chore. **Kamal**: from your machine it SSHes to each host, installs Docker, logs into the registry, builds/pushes, pulls on each machine, runs **old and new containers side by side**, probes `/health` and friends until ready, then switches the reverse proxy traffic and stops the old containers.

---

### 6. Immutable infrastructure and orchestration (Kubernetes)

Hand-raising "snowflake servers" (the opposite of twelve-factor): over time their configuration becomes unique, and only one or two people can fix them; SSH onto some box and change the config → **drift**. The right way:

- **Don't hand-edit machines**; change the code/config and **replace the whole stack**
- **Immutable infrastructure**: once a machine/instance is up, don't change it — only replace it
- Containers shrink the "unit of replacement" from a whole physical machine to an **image version**, dropping the cost sharply

New questions once you have many machines and containers: who runs where? When a machine dies, who starts a stand-in elsewhere? When traffic doubles, who adds replicas? When a new version ships, who replaces things in order without downtime? → An **orchestrator**; the de facto standard open-source implementation is **Kubernetes** (descended from Google's internal systems of many years).

K8s's core paradigm: **declare the desired end state**, and controllers loop to reconcile reality.

Example: declare "3 replicas of this image, on this port, with this much memory" → the API Server stores it → controllers watch: too few, start some; too many, kill some.

The control plane, intuitively: the API Server (the sole front door that writes to storage) → **etcd**; the scheduler picks nodes; the controller-manager; on every node a **kubelet** (asks the API "what should run here") + **kube-proxy** (the service network).

#### The object ladder

| Object | Role |
|------|------|
| **Pod** | The unit of scheduling: a group of containers on one machine sharing a network namespace and volumes; usually just one container; its own IP; **a hand-created pod doesn't persist** — the node dies, the pod is gone |
| **ReplicaSet** | Maintains N pods matching a template |
| **Deployment** | Manages ReplicaSets; when you change the image it creates a new RS and moves the replica count over; **this is the one you write day to day** |
| **Service** | A stable virtual IP / DNS name that selects pods by label; pod IPs change, the Service is steady |
| **Ingress / Gateway API** | Maps hostname + path onto Services; a controller programs the real load balancer |
| **ConfigMap** | Non-sensitive configuration → env/files |
| **Secret** | Sensitive configuration, visible only to pods that mount it explicitly |
| **Resources** | Per container a **request** (reserved) and a **limit** (hard cap) → landing in cgroups |

Traffic path: **domain → LB → Service → pods**. What a deployment changes is the pods; what's in front stays relatively static.

#### Rolling updates and probes

Changing the image: the Deployment creates a new RS and moves over gradually according to **maxSurge / maxUnavailable** (defaults often 25% each). Example with 3 replicas: start 1 new → ready → cut 1 old → loop until 3 new, 0 old.

**Readiness**: a not-ready pod doesn't enter the Service's endpoints → a bad image at most slows the rollout rather than taking the whole site down in seconds. The old RS can scale to 0 but is kept → easy rollback.

**Probes** (the kubelet checks on a schedule):

| Probe | On failure |
|-------|--------|
| **readiness** | Pulled from the traffic pool; **does not** kill the container |
| **liveness** | Fails repeatedly → the container is killed and restarted |
| **startup** | During slow starts it shields the other two, so you aren't killed mid-startup |

**Pitfall**: a liveness probe that queries the database → a slow DB restarts everyone → the DB gets slower still. Rule: **liveness only asks "is the process wedged"; readiness asks "can this serve customers right now".**

Scaling: just change the Deployment's replica count; further up, an **HPA** watches average CPU and the like and scales automatically, with min/max set.

**Should you start on K8s from day one?** The course's view: **start small; complexity is "earned" through growth** — single machine systemd/Compose/PaaS → multiple machines Kamal → K8s when you genuinely need it.

---

### 7. Shipping safely: CD, rolling / blue-green / canary

| Concept | Meaning |
|------|------|
| **Continuous Delivery** | The software is **always deployable**; after a merge it passes through the pipeline and can go to production **at any moment with one click** |
| **Continuous Deployment** | Even the button is gone: it passes the checks and goes to production automatically (a product/compliance decision, not a purely technical property) |

You can have CD (the delivery capability) and still choose to release weekly (changelogs, compliance reviews); **you can't skip Delivery and force Deployment**.

**Zero-downtime strategies**:

| Strategy | How it works | Trade-off |
|------|------|------|
| **Recreate** | Stop all the old, then start the new | The gap in between = **downtime** |
| **Rolling** (K8s default) | Replace one at a time, relying on readiness | Zero downtime, but **two versions coexist briefly** — a request may hit either |
| **Blue-Green** | Two complete environments; after green tests clean, flip the router; blue stays for second-level rollback | Only one version serves at a time; **cost ≈ double** (during the overlap) |
| **Canary** | Start with 1 pod / 10% of traffic, watch error rate and latency, then 20% → ... → 100%; roll back if it worsens | Gradual risk |
| **Progressive delivery** | Automated canary: a controller widens or rolls back based on metrics | The manual canary, made programmatic |

Only when you can accept "two versions for a short while" can you lean on the default rolling (e.g. with backward-compatible APIs).

---

### 8. GitOps (Argo CD / Flux)

A practice common at larger teams (more than any single tool):

1. The **desired state** lives entirely in declarative files, committed to Git (reviewable, versioned, reversible)
2. An **agent inside the cluster pulls from Git**, continuously reconciling the cluster
3. Someone hand-edits the cluster → the agent **corrects it back** → **Git is the single source of truth**

The effect: a deployment ≈ a PR that changes an image digest; merging is the release. The pipeline **doesn't need to hold cluster credentials** — it only pushes the image and opens the PR. Common tools: **Argo CD, Flux**.

**Environments**: dev / staging / prod = **the same image + different configuration** (twelve-factor). Also:

- **Preview environment**: a temporary environment per PR, destroyed on merge/close
- **Promotion**: artifacts are promoted level by level; often with a manual approval gate

---

### 9. Infrastructure as code (IaC): Terraform and friends

If you had only **1 hour** with a brand-new cloud account to recreate your existing hand-built infrastructure — nearly impossible (no docs, the original author is gone, mistakes easy).

**IaC**: machines, networks, permissions and configuration written as files and committed to version control; a tool reads them and **applies them idempotently** against the cloud account to produce the same infrastructure.

Three classes of tool:

| Class | What it does | Representative |
|----|--------|------|
| **Provisioning** | Creates machines, networks, cloud services | **Terraform** / OpenTofu |
| **Configuration management** | Installs and configures software on given machines | Ansible |
| **Image baking** | Bakes machine images so instances are ready at boot | Packer + cloud-init |

The Terraform workflow: write resources → `plan` to review the diff → `apply` to call the cloud APIs.

**State** essentials:

- After creation it records "this block of config ↔ cloud resource IDs" in the **state**
- The next plan: read the state + ask the cloud for reality → the diff becomes the plan
- **Lose the state** → Terraform believes nothing exists → it plans to "create everything fresh" (a disaster)
- **Two people apply locally at once** → they overwrite each other → state must be **remote, centralized, and locked**
- State contains the attributes the cloud returns (including secrets) → **never commit it to Git**; store it encrypted and carefully

**Drift**: someone urgently edits a security group in the console/CLI without touching the files → the next plan will want to **revert** that change (code is the authority). Demo: open port 22 in the console → plan shows it closing it.

---

### 10. Staying alive: SLIs / SLOs / SLAs, on-call, incidents and postmortems

Users don't care whether you do IaC; they care about results.

| Term | Meaning |
|----|------|
| **SLI** | A measurement users care about: e.g. success rate, the share of requests with latency &lt; 300ms |
| **SLO** | A target for an SLI over a window: e.g. 99% success over 30 days |
| **SLA** | The outward-facing contract: miss it and you owe credits/extensions and the like |

The "nines" intuition: 99.9% over 30 days ≈ a failure budget of about **43 minutes**; each extra nine is brutally tighter (the course gives 99.99% at year/month scales as intuition). One more nine ≈ one order of magnitude stricter a promise.

**Error budget**: treat the sliver of allowed failure as a budget — spend it on releases, maintenance windows, experiments, risk migrations; it is **not** license to be sloppy. Budget exhausted → **freeze releases** and go all-in on reliability until the window rolls back to health.

A metric drops → **on-call**: a rotating engineer takes the **page** (an urgent push; the word comes from old pagers). Usually a primary plus a backup. Paging relies on the alerting from the observability lesson.

**Incident response** roles:

| Role | Responsibility |
|------|------|
| Incident commander | Owns the overall picture and coordination, **does not dive in to fix things personally** |
| Fixer | Focuses on fixing |
| Communicator | Updates the public status page, briefs management |

**Stop the bleeding** first (roll back, flip the feature flag off), then root cause and the proper fix. Afterwards comes the **postmortem**: timeline, impact, root cause, action items. A good postmortem is **blameless**: blame the system, not people — otherwise nobody dares say "why I believed the command was right at the time", and the systemic problem never gets fixed. Public postmortems from Cloudflare and others make good models.

Recurring principles: design for failure; keep deployments as simple as possible; change one thing at a time.

**Chaos engineering**: deliberately delete pods, drain nodes, add latency to dependencies at business peak, to verify that replicas/timeouts actually work — don't wait for a real incident to discover the safety net is paper.

---

### 11. The software supply chain

An image isn't all your code: base images, runtimes, the flood of packages from `npm install` / `go mod` → other people's mistakes can take you down too.

Two common failure modes: a dependency disappears/mutates and breaks the build; a dependency is poisoned. The 2024 **xz** backdoor, as intuition: the backdoor entered the **release tarball/publishing pipeline**, not the source repo → people reviewing source couldn't see it.

Countermeasures: **pin versions** of dependencies and base images; **scan** images/dependencies for vulnerabilities.

---

### 12. The end-to-end picture (mental model)

```
edit code locally → merge to the trunk in Git (CI tests) → reproducible build → container image (pinned versions + scanned)
    → registry → single machine (systemd/reverse proxy/TLS) or multiple machines (Kamal) or a cluster (K8s Deployment)
    → rolling/blue-green/canary → (optional GitOps, with Git as the source of truth)
    → IaC manages machines and networks → SLI/SLO + alerting/on-call + postmortems and chaos engineering
```

The purpose of this lesson: to extend the backend boundary a little into infrastructure; when you hear these words you have a rough map, and you can read deeper on your own.

---

## Backend rules and best practices (checklist)

- [ ] What to optimize for: small changes, frequent deployments; use DORA to see whether the team is fast and stable
- [ ] CI as a practice: merge to the trunk at least daily; automated tests; prefer trunk + short branches + feature flags
- [ ] Reproducible builds: pin the compiler/runtime; commit the lockfile; stamp artifacts with the commit
- [ ] Fast stages in front, slow stages behind; when failing, fail early
- [ ] Prefer OIDC short-lived tokens for cloud credentials; use permanent repo secrets sparingly
- [ ] Version services by commit; don't fool yourself with library-style SemVer
- [ ] Run images, not "whatever the local machine happens to have"; images small, single-process, non-root, digest-pinned, scanned
- [ ] Dockerfile: dependency layers first; multi-stage for compiled languages
- [ ] Single machine: systemd keepalive + reverse proxy TLS (ACME) + health checks
- [ ] Multiple machines: immutable replacement, no SSH drift; then consider Kamal / orchestration
- [ ] K8s: declare a Deployment; use Services/Ingress; rolling relies on readiness; don't bind liveness to the DB
- [ ] When choosing a release strategy, be explicit: can you accept two versions briefly? Do you want blue-green's cost? Do you want canary metrics?
- [ ] GitOps: desired state in Git; a cluster agent reconciles; the pipeline needn't touch cluster credentials
- [ ] Terraform: remote state + locking; state never in Git; avoid console drift, or accept the plan's correction
- [ ] Manage the error budget with SLIs/SLOs; freeze releases when the budget runs out
- [ ] On-call rotation; stop the bleeding before root cause; blameless postmortems
- [ ] Pin dependencies and base images; scan the supply chain

---

## Common pitfalls and anti-patterns

| Pitfall / anti-pattern | Why it's bad |
|-------------|--------|
| One big release a month | Hard to locate, hard to roll back, slow to recover |
| Believing "deploy less to stay stable" | The data says frequent small deployments tend to be more stable |
| Long-lived feature branches | Merge hell |
| Forcing full Git-Flow onto a web app | Designed for multi-version installers; too heavy |
| Builds depending on "what's installed on this box" | Not reproducible; "works on my machine" |
| Permanent cloud keys in a secret every job can see | A large leak surface |
| Understanding containers as "lightweight VMs" | Both the isolation and the ops model are wrong |
| Images tagged `latest`, never scanned | Not reproducible + known holes |
| A Dockerfile that COPYs all the source before installing dependencies | The cache almost always invalidates |
| Snowflake servers / hotfixing production over SSH | Drift, single points of knowledge |
| Going straight to the full K8s kitchen sink | Complexity outweighs the benefit |
| Recreate as the default | A guaranteed downtime window |
| Rolling with incompatible versions | Users randomly hit old or new logic |
| Liveness probing the DB/dependencies | Dependency jitter triggers restart storms |
| Terraform state lost or committed to Git | Duplicate creation or secret leakage |
| Console changes without code changes | Drift; the next apply wipes out the hotfix |
| An SLA with no SLO/budget | You never know when to stop shipping to protect stability |
| Naming and shaming in postmortems | The truth gets hidden, and the same incident recurs |
| Not pinning dependencies | Amplifies xz-style supply chain risk |

---

## Relationship to neighboring lessons

| Lesson | Relationship |
|----|------|
| **Twelve-factor** | Build/release/run separation, statelessness, disposability, externalized config ↔ containers and immutable infrastructure |
| **Scaling and performance** | The motive for horizontal scaling; K8s/HPA are the orchestration-layer means |
| **Graceful shutdown** | During rolling updates old pods must exit gracefully for truly zero failures |
| **Logs and observability** | Alerting → paging; where SLI data comes from |
| **Testing and code quality** | The tests in the CI pipeline are the precondition for daring to deploy often |
| **Background tasks / webhooks** | Health checks, asynchrony; the webhook's public entry point relies on this lesson's go-live and TLS |
| **Security** | Non-root containers, secrets, OIDC, image scanning, the supply chain |

This lesson's place in the series: it connects "can write a backend" to "how the service lives on the internet" — a backend engineer need not become a dedicated SRE, but must have this map.

---

## References and sources

- Source transcript: `待整理的后端开发课程/31.md` (about 1 hour 48 minutes, 1800+ lines of subtitles)
- Lesson topics: DevOps for backend engineers (DORA, CI/CD, containers, single machine and Kamal, K8s, release strategies, GitOps, IaC, SLOs/incidents, the supply chain)
- Tools/standards mentioned, as intuitions: GitHub Actions, OIDC, Docker/containerd/runC, OCI, systemd, Caddy/Nginx, ACME/Let's Encrypt, Kamal, Kubernetes, Argo CD/Flux, Terraform/OpenTofu, DORA metrics
`)
