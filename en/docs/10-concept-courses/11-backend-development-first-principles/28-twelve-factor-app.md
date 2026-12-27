<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/28-十二要素应用12-Factor.md sha256:1f1dd0755bfb2ef403031ee2b2f0ae5c286fd17c034a6e4bad34da212d0ff036 -->
# 28. The Twelve-Factor App

## Intuition in one sentence

The twelve factors are a **contract between the application and the platform that runs it**: they fix what the code, dependencies, config, processes, logs and so on must look like, so that any machine, any platform, and any new teammate can run it, scale it, and update it — fewer "it only works on my machine" traps.

## Questions this lesson tackles

- Why does config go into environment variables, processes have to be stateless, logs go to stdout, the app binds a port? Where do these rules you have "been using all along" come from?
- What is the "software erosion" the twelve factors guard against?
- What does each of the twelve fix? Which have aged out, and which are still hard in 2026?
- How do "the connection is state" things like WebSocket coexist with "stateless processes"?
- Should secrets still go into environment variables?

---

## Core concepts in detail

### 1. What it is, what it governs, what it does not

**The Twelve-Factor App**: around 2011, the team of the early cloud PaaS **Heroku** (Adam Wiggins et al.) distilled it and published it at [12factor.net](https://12factor.net).

In two sentences:

1. It is the **contract between the application (the backend service) and the platform**;
2. It spells out "how the application must behave", so that any machine / platform / new teammate can run, scale, and update it **without surprises**.

Today almost every deployment platform **directly or indirectly assumes** you follow these rules: Docker, Kubernetes, Render, Railway, Fly, Cloud Run, App Runner, Vercel, Netlify … Many of the practices have become "default common sense", and people no longer even say the name "twelve-factor" — a sign that it succeeded.

**Scope**: applications running as **network services** (web, APIs, etc.), in any language/library/DB. Desktop and mobile apps are **outside** this document's reach.

**It is not**: DRY, KISS, a K8s ops manual, or microservice doctrine — it only covers the application ↔ platform interface.

### 2. History: why this contract was needed

The deployment norm around 2011 (cloud not yet as widespread as today):

1. Rent a machine or a physical box in a server room;
2. Hand-install the OS, language runtime, DB, dependencies;
3. Copy the code over FTP/SSH;
4. **Hand-edit config on the server**.

Every machine was a **snowflake**: unique, hand-built, hard to reproduce. A newcomer needed days to set up a local environment, and it still mismatched production → "**it works on my machine**"; a release froze all other work.

The document calls this **software erosion**: nobody touches the code, yet the application slowly breaks — the OS gets patched, another application on the same machine upgrades a library, a maintainer leaves without writing down every manual step …

The twelve factors = the defense line against erosion.

**State of the document (when the course was recorded)**: the footer had long sat at a minor 2017 revision, while the ecosystem had grown containers, orchestration, serverless. In 2024-11 Heroku (Salesforce) announced open-sourcing it under governance by a neutral organization, inviting AWS/GCP and others to join the revision; a **Next** branch was being rewritten — keeping the 12 names and the one-line motto, splitting the principles into numbered lists and distinguishing "timeless" from "2011-era". The live site at the time still centered on the classic 2011 text. This lesson: **teach 2011 first, then flag the modern rewrite**.

### 3. I. Codebase — one codebase, many deploys

- **One codebase tracked in revision control** (today = Git etc.; in 2011 some people still emailed around a "final_v2.zip").
- **Many deploys**: a deploy = one running instance. Production, staging, per-PR previews … are all deploys.

The difference does not lie in "a separate copy of the code" but in **config**. Different commits of the same repo can run on different deploys at the same time; when an environment cannot be described as "some commit of the same codebase", the pattern is already bent.

Boundaries:

- Multiple repos, multiple apps = a **distributed system**, with each app following the twelve factors on its own;
- Copy-pasting shared code = a violation → extract it into a library and reference it through dependency management (see II).

**Monorepo**: not an anti-pattern. A codebase is defined as the repo (or set of repos) sharing a root commit; what is **one-to-one** is "one app, one logical codebase". Five apps built from one repo ≈ five codebases that happen to share a repo; what is forbidden is **two copies of the same app**.

### 4. II. Dependencies — declare explicitly and isolate

Keywords: **declare** + **isolate**.

- **Declaration**: the repo holds a complete, accurate manifest (`package.json` / `go.mod` / `requirements.txt`·`pyproject.toml` / `Gemfile` …). Without a manifest → a new machine guesses versions by scanning imports, easily burning days.
- **Lock files** (`package-lock.json` / `go.sum` …) pin the exact versions of direct and transitive dependencies, reproducible years later.
- **Isolation**: declaration alone is not enough. Example: the manifest wants `requests==2`, the system Python already has v1 installed and it is imported first → the wrong version still runs. Declaration without isolation, or isolation without declaration, both fail.

The 2011 text names `bundle exec`, `virtualenv`, vendoring; when you shell out to the machine's ImageMagick, Homebrew's v7 on macOS and apt's v6 on Ubuntu can behave completely differently.

**Modern**: containers freeze the libraries + OS + system tools + runtime together — the peak of declaration and isolation; it is often said that Docker "basically solved" this factor.

### 5. III. Config — store config in the environment

**Config** = everything likely to differ between deploys: the DB URL, the mail sandbox vs production, local MinIO vs production S3, a local Redis container vs managed Redis …

**The open-source test**: could you open-source the production codebase **right now** without leaking any credential? (The question is "could", not "would".) If not → config is still buried in the code.

Why **environment variables**:

- Easy to change when switching deploys, without touching files;
- Harder to accidentally commit into the repo (a common path to credential leaks);
- An OS-level standard, independent of the language.

Compared with the framework-private formats of the day (Java properties, Rails `database.yml` …), which were routinely committed into the repo.

The course's Tasker example: one large Go struct with ~38 entries all loaded from env (with a prefix); during development the config **values** change constantly while **the code that reads config** barely changes — matching "do not put things with different rates of change together".

Both the 2011 text and the rewrite oppose bundling config into **named environment files** like `staging.rb` / `production.rb`: a new environment (a PR preview connecting to another DB) would force new code. Use **fine-grained independent env vars** and compose a new deploy from set values, rather than picking a "mode name".

#### The secrets controversy

Environment variables suit DB **hostnames** and the like; what about highly sensitive passwords? Diogo Monica (formerly in charge of Docker security) and others have pointed out that env leaks — child processes inherit them, crash pages print the env, Linux `/proc/<pid>/environ` is readable, etc.

The sturdier pattern: a **secrets management service** (Vault, AWS Parameter Store, etc.), read into **memory** at startup, with rotation and auditing.

The position:

- **Config/code separation** is non-negotiable;
- env remains the correct default for **non-secret** config;
- for secrets: a small team using platform-injected secret env vars is still far better than the repo; once you grow, a secrets manager is the common-sense path.

### 6. IV. Backing services — backing services as attached resources

**A backing service** = anything the application consumes over the network: Postgres, Redis, queues, SMTP, S3, payment APIs …

The rule: the code makes **no distinction** between "one we run ourselves" and "one someone else runs"; every one of them is an attached resource reached through a **resource handle (URL + credentials)** — the handle lives in config (III), not in code.

The test: swap the local Postgres URL for Neon / RDS etc. with **zero lines of business code changed**, only the handle → this factor is satisfied.

In 2011 "the DB lives on someone else's computer and you connect by URL" seemed odd (the DB usually ran on the same machine); by 2026 it is the default, and a same-machine DB has become the scaling anti-pattern. This factor has **aged extremely well**.

### 7. V. Build, release, run — strictly separate build, release, run

A rough mapping onto today's CI/CD:

| Stage | Artifact |
|------|------|
| **Build** | Take a commit + the dependencies → compile/package → the **build** (a Go single binary; Node = app + node_modules; Docker = an image). **Does not contain** config |
| **Release** | The build **+** this deploy's config → a runnable snapshot; should carry an ID/timestamp, **append-only, immutable** |
| **Run** | Start processes from a release |

Benefit one: **rollback is almost zero-cost** — when it breaks, re-run the previous immutable release (the same build with new config is also a new release).

Benefit two: code enters the pipeline only at the build step → it becomes **impossible** to SSH into a production machine, hot-patch, and drift from the repo (the anti-snowflake).

The modern rewrite turns **immutable** from an implication into a hard principle.

### 8. VI. Processes — stateless processes

The application runs as one or more **stateless** processes: between requests nothing relies on process memory/disk to "remember" the user; what must persist goes into a backing service (IV). Any request can be served by any process; any process can disappear at any moment.

Allowed: memory/local-disk caching within a single transaction (e.g. a temporary file that is downloaded → processed → written to the DB and then discarded). If you **expect a future request to depend on that file still existing** → a violation.

**Sticky sessions**: the document explicitly discourages them. Put the login session in process memory → after scaling to multiple instances, users "randomly log out" when they land on another instance; stickiness is only a bypass — kill one instance and its users all drop, and a new instance never sees the old users. The session is state → put it in Redis/Postgres etc.

**The tension with the realtime lesson**: a WebSocket connection **is** in-process state, which strictly speaking violates "stateless". The course's view: stateless is the **default**; breaking it is allowed when the feature itself is state (a realtime connection), compensated with Pub/Sub and friends — rule of thumb: **if killing any process would make users lose data, the state is in the wrong place**.

### 9. VII. Port binding — export the service by binding a port

2011: PHP was a module inside Apache, Java was dropped into Tomcat — **the application was a guest**, and the web server's version and configuration became part of the snowflake environment.

The rule: the application is **self-contained**, bringing its HTTP server as a dependency library (II); it **binds a port and listens**, exporting the service itself.

By 2026 this is utterly ordinary for a long-running backend: `localhost:8080` locally, and in production a reverse proxy forwards the public hostname to the process's port. A side benefit: any application that binds a port can become another application's backing service — local and production differ only in the handle.

**Where it aged**: serverless (like Lambda) does **not** bind a long-lived port; the platform calls the function you export. The rewrite keeps the "port binding" heading while emphasizing **self-contained + exporting the service through a declared interface**, to cover both long-lived ports and serverless.

### 10. VIII. Concurrency — scale horizontally with the process model

In 2011 each runtime scaled differently (the JVM: threads inside one big process; PHP/Apache: small processes on demand). The twelve factors: treat the **process** as the first-class citizen, split by type of work, and scale each independently:

- **web**: HTTP;
- **worker**: the heavy work (transcoding, thumbnails);
- **clock/scheduler**: timed jobs (the nightly mass email) …

Lunch rush: web ×10, worker ×2; overnight: web ×5, worker ×20 — avoiding "copy one big process 10 times", which would also scale the idle workers 10x. Types and replica counts = the **process formation** (today's K8s `replicas`, Procfile etc. are still the same idea).

Note: threads/goroutines/event loops are still fine inside a process; **the unit of scaling is the process** (vertical scaling has a ceiling; only share-nothing crosses machines). Applications should **not daemonize and not write PID files** — the lifecycle belongs to the platform/OS/K8s. This factor has not been retired; orchestrators have digested it to "almost no need to think about it".

### 11. IX. Disposability — fast startup and graceful shutdown

Processes should be startable and stoppable at any moment without damaging data. Same lineage as lesson 19's graceful shutdown: scaling and rolling releases constantly kill old processes and start new ones — **a process dying is the lifecycle norm, not an incident**.

- Slow startup → rolling releases and elastic scaling slow down across the board (a 60s startup × 10 instances ≈ the 10-minute scale); the target is usually startup in **seconds**.
- Unclean shutdown → in-flight requests error out at every release. Web: stop accepting new requests → finish the existing ones → exit. Workers: **return the current job to the queue**, and have **reentrancy / idempotency** (re-running stays clean, safe to repeat).
- It must also survive **sudden death** (OOM, with no SIGTERM courtesy). The "crash-only" idea: if the crash path is already reliable, the graceful path can merge with the crash path.

### 12. X. Dev/prod parity — keep dev/staging/production as similar as possible

Three kinds of gaps: time (code ships a week later, merged in big batches), people (who writes, who deploys, who reads the logs are different people), tools (local Mac/Windows vs production Linux + managed services).

The twelve-factor leanings: deploy frequently, whoever writes it deploys it, keep the environments as alike as possible. Today the time/people gaps have narrowed; the **tools gap** remains — especially with ORMs letting people use SQLite in development and Postgres in production: `LIKE` case semantics and the like can silently change behavior.

Advice: keep the kinds of backing services consistent across local/staging/production; containers have made "running Postgres locally" far cheaper than in 2011.

Nuance: managed DynamoDB and the like cannot be replicated 100% locally (LocalStack etc. are simulations). If the managed benefit is huge, the gap can be accepted — but do it clear-eyed; that is not "the principle is void".

### 13. XI. Logs — treat logs as event streams

Logs are **not** "the file" itself; the file is just one kind of output. Logs are an **event stream**, ordered by time, flowing out continuously as the application runs.

The application is **not responsible** for routing and storage: no hardcoded paths, no DIY rotation. It only writes the events **unbuffered to stdout**; the execution environment captures them and decides whether they go to a file, syslog, Loki, Datadog …

The benefits: changing environments requires no log-code changes; streams compose — locally you watch the terminal, containers stamp the instance, and in production multiple instances merge into one time-ordered stream. The 2011 text only mentions logs; today there are also metrics/traces (observability) — treat that as an **addition**, not this factor restricting you.

### 14. XII. Admin processes — admin tasks as one-off processes

One-off tasks (migrations, data-fix scripts) should share the **same codebase/commit, same config, same dependency isolation** as the long-running processes, run alongside and exit when done — against SSHing into production and casually running UPDATEs (no review, no record, environment drift).

The exemplar: **database migrations** live in the same repo as the app and run once before startup. The course demo: Procfile + process management; on one side a web process binds a port and writes to stdout; on the other a one-off archival job runs in the same environment and exits when done; on Ctrl+C the connection pool closes and the job wraps up — VIII, IX, and XII in one frame.

### 15. The capabilities the first six factors give you (mid-course recap)

Through VI you already have: one repo of code, declared and isolated dependencies, differences living in the environment, neighbors attached by handle, go-live via build → release → run, and running as disposable, forgetful processes. The last six add port binding, the concurrency shape, disposability, environment parity, the log stream, and admin tasks.

---

## Checklist

- [ ] Can explain why the twelve factors exist via "the application ↔ platform contract"
- [ ] Can explain codebase / many deploys, and that a monorepo is not a violation
- [ ] Dependencies: both manifest+lock and isolation (understanding what containers are for)
- [ ] Config in env; can perform the "open-source test"; knows when secrets should move up to a secrets manager
- [ ] Swapping a backing service changes only the handle, never the code
- [ ] Can draw build / release / run, and explain how immutable releases make rollback instant
- [ ] Stateless by default; sticky sessions are a violation; WebSocket is a conscious exception + compensation
- [ ] Self-contained and binding a port (or a declared interface under serverless)
- [ ] Scaling independently by process type; never daemonizing by itself
- [ ] Fast startup + graceful shutdown + surviving sudden death; workers reentrant/idempotent
- [ ] Local and production backing services as alike as possible; aware of the trade-off around managed services' gaps
- [ ] Logs to stdout, no self-managed file routing
- [ ] Admin tasks like migrations run as same-environment one-offs

## Common pitfalls

| Pitfall | Explanation |
|----|------|
| Config/secrets in the repo | The open-source test fails; leaks are an everyday occurrence |
| Bundled environments à la staging.rb | A new environment can only be added with new code |
| Sessions in process memory + sticky sessions | Everyone drops when scaling or when an instance dies |
| SSH hot-fixes in production | Drift from the repo; erosion returns |
| SQLite in dev / Postgres in prod, unnoticed | Silent semantic differences |
| The application writing and rotating its own log files | Conflicts everywhere with multiple instances and platform changes |
| Treating the twelve factors as "microservice doctrine" | They only govern the application ↔ platform interface |

## Relation to the neighboring lessons

- **Before**: nearly every lesson practiced these decisions (env config, statelessness, stdout logs, port binding, graceful shutdown, queues split into worker processes …); the realtime lesson exposed the tension between "connection state" and VI.
- **This lesson**: gives those decisions their **names and a map**.
- **After**: OpenAPI (contracts); DevOps/how platforms assume you have already been twelve-factored.

## References and sources

- Course subtitles: `待整理的后端开发课程/28.md`
- [https://12factor.net](https://12factor.net)
- The twelve factors' open-source revision (Heroku / the community Next branch, as told in the course, 2024–)
