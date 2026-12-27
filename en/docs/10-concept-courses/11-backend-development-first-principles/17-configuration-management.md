<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/17-配置管理.md sha256:62a5189113486569b2c56525947bdf35ed020ec4cdaeb8f2edc5d91da46ca667 -->
# 17. Configuration management

## One-sentence intuition

Configuration is the application's "DNA": the same code grows into different behavior in different environments; only by pulling environment differences, secrets, and switches out of the code can you change system behavior without touching business code.

## Questions this lesson answers

- Why is "configuration" far more than database passwords and JWT secrets?
- What does "configuration chaos" look like once config goes wrong in a distributed system?
- Where should configuration live: env, YAML, a secrets management service, or a mix?
- Why do priorities differ across environments (dev / test / staging / prod)?
- Security and validation: how are secrets managed, who may see them, and how do you avoid "one missing variable making the whole site act weird"?

---

## Core concepts in detail

### 1. What configuration management is (much bigger than "storing passwords")

By definition: configuration management is the discipline of **systematically organizing, storing, accessing, and maintaining** all of a backend application's "settings".

When most people hear "configuration" they think only of:

- Database connection strings, passwords
- JWT / Session Secrets
- Third-party API keys (email, payments, auth services, etc.)

It's like "saying a car is only its engine" — the engine matters, but you're missing about 90% of everything else. Configuration also decides:

| Dimension | Examples |
|------|------|
| Startup and connections | Listen port, timeouts, connection pool size |
| Runtime behavior | Log level, where metrics are sent |
| Environment differences | Local vs production using different DBs / pool sizes |
| Feature switches | Feature flags: new vs old checkout flow, gradual rollout by user/region |
| Security policy | Session timeout duration |
| Business rules | Centrally adjustable rules like the maximum amount per order |
| Performance tuning | Environment variables like Go's maximum CPU count |

An e-commerce backend's configuration might contain, all at once: DB timeout/host/port/user/password, Stripe keys, feature flags, connection pools, session timeouts, business limits… They have **different characters**: some are extremely sensitive, some only affect behavior, some change often, some are identical across environments, some differ per environment.

### 2. Distributed systems and "configuration chaos"

Modern backends almost never run on an island: multiple services, DBs, caches (like Redis), message queues, third-party integrations (auth, email, etc.). Every integration point needs configuration for "how to connect, what to do on failure, how to handle performance and security".

Without a systematic configuration strategy, you slide into **configuration chaos**:

- Hardcoded values scattered all over the code
- Environments behaving inconsistently, hard to reproduce
- Leaked secrets opening security holes
- When something breaks, no idea "which piece of config" caused the production failure

A frontend misconfiguration might just mean a wrong modal or a wrong route; a **backend misconfiguration** can leak customer data, mishandle payments, or take down the whole site. And the backend runs in diverse environments (cloud, data centers, containers, serverless, edge), each demanding different configuration — which is why configuration management is core homework for backend engineers.

### 3. Configuration types (the basis for choosing storage/security/access patterns)

Not all configuration is equal; the type determines the storage mechanism, the security measures, who may access it, and which environments can see it.

#### 3.1 Application settings

The most common category, for example:

- **Log level**: development commonly uses `debug` for easier troubleshooting; production commonly uses `info`, to avoid drowning the critical logs
- **Port**: locally often `8080`; in production it depends on your VPS / K8s
- **Connection pool size**: caps the number of DB connections
- **Timeouts**: e.g. an HTTP timeout of 60s while AI image generation averages 80s → you get a **504**, and the request is dropped

#### 3.2 Database configuration

What a connection needs: host, port, username, password, database name → often assembled into a connection URL; it can also include query timeouts and the like.

#### 3.3 External services

Email (Mailchimp, Resend…), payments (Stripe), auth (Clerk) etc. — almost all of them need API keys / client initialization parameters.

#### 3.4 Feature flags

For **dynamically enabling/disabling** features without a code change and release. Example: the new checkout flow is open only to US users while Indian users stay on the old flow — an A/B test or gradual rollout.

#### 3.5 Other common categories

- **Infra / DevOps-related configuration**
- **Security configuration**: JWT Secrets, Session Secrets, etc.
- **Performance tuning parameters** (language/runtime-specific)
- **Business rule configuration**: business logic parameters you want centrally governed and adjustable

### 4. Configuration sources / storage

The storage choice depends on: security, speed, environment.

#### 4.1 Environment variables — the most common

- Locally: `.env` + a library (something like dotenv) loads the file into the OS environment (it is fundamentally an OS capability; the library just does the `export` for you)
- Containers / K8s: env injected at deploy time
- A common cloud pipeline: deploy triggered → pull from **Vault / AWS Parameter Store / Azure Key Vault / Google Secret Manager** etc. → inject into the process environment → read at application startup

Language-agnostic: Node, Python, Go etc. all use them pervasively.

#### 4.2 Configuration files

- **JSON**: the inability to write comments is a major pain point
- **YAML**: more popular in the industry, supports comments, makes it easy to share knowledge across the team (open-source projects — auth-related Go services, Apache-family repos — commonly have a `config.yaml`: server, log level, storage, session, etc.)
- **TOML**: a newer, commonly used option

#### 4.3 Key-value stores and cloud-native configuration tools

Lightweight KV stores (behaviorally similar to env) plus Consul, etcd and such; under heavy traffic, multi-cloud, and K8s auto-scaling, teams commonly use **HashiCorp Vault** and cloud-provider secret services for **centralized secrets and configuration**.

#### 4.4 Hybrid strategies and precedence

In reality it is often: assemble the runtime settings at startup, loading from multiple sources by a **predetermined precedence**, for example:

1. AWS Parameter Store (highest)
2. `config.yaml`
3. Environment variables

Then loaded with environment-specific conditions. The key: **agree on the precedence in advance**, avoiding the "so whose value wins" confusion.

### 5. Why separate configuration per environment?

The same **application code** stays unchanged while configuration changes behavior — that is the whole point of decoupling. Hardcode it, and every environment switch means changing code.

Each environment's primary goal differs:

| Environment | Primary priority (typical) |
|------|-------------------|
| **Dev / local** | Developer efficiency, debugging ability |
| **Test (e.g. CI)** | Automated verification, quality assurance |
| **Staging** | Mirror production behavior as closely as possible, so problems surface early |
| **Production** | Reliability, security, performance |

The **connection pool size** example (the course's trade-off):

- Dev local: pool of 10 — the machine is enough and development runs smoothly
- Prod: pool of 50, to absorb traffic and spikes
- Staging: possibly only 2 — functionally as production-like as possible, but **deliberately keeping cloud costs down** (staging is mainly for dev/testing, slightly slower is acceptable)

Principle: write configuration to each environment's goal, not "one copy of production cloned into every environment".

### 6. Security and access control (configuration management's bottom line)

1. **Never hardcode secrets** (production DB URLs, Clerk/email/payment API keys, etc.) — obvious, but it must be repeated constantly.
2. **Use cloud secrets management wherever you can**: Vault, Parameter Store, Key Vault, Secret Manager. They usually provide:
   - **Encryption at rest**
   - **Encryption in transit** (ciphertext on pull + decrypted with a private key on the infra / CI / K8s side)
   - On security, being "a little over-engineered" is often worth it
3. **Least-privilege access control**: big teams must plan who may see what.
   - Frontend: the backend API URL, the keys frontend integration needs
   - Backend: DB, Redis, Elasticsearch, etc.
   - Cloud hosts / EC2 etc.: mostly for DevOps
4. **Rotate regularly**: API keys, JWT Secrets, etc., to reduce long-term leakage risk.
5. **Validate configuration at startup (the point this course stresses most)**  
   Many people: use `process.env.XXX` directly, and only in production does a missing variable produce "weird behavior" or a crash.  
   The right way: after deployment, before the business service comes up, validate with a validation library (Zod for TS, validator for Go, etc.):  
   - Which are required, which optional, where defaults are set  
   - Whether the source is env, YAML, or Parameter Store, it all needs validating  
   **If you remember one thing from this course: always validate configuration.**

---

## Checklist

- [ ] Configuration is decoupled from business code; switching environments doesn't rely on changing code
- [ ] Can tell apart: application settings / DB / external services / feature flags / security / performance / business rules
- [ ] Secrets never enter the repository; production uses a secrets management service
- [ ] The **precedence** when loading from multiple sources is explicit
- [ ] Dev / Test / Staging / Prod have different goals, so pool sizes, log levels and the like differ on purpose
- [ ] Feature flags drive gradual rollouts / A/B tests, rather than code changes to toggle features
- [ ] All configuration is schema-validated at startup; missing required values **fail fast**
- [ ] Access control follows least privilege; secrets rotate on a schedule

## Common pitfalls

1. **Thinking configuration = secrets**: ignoring timeouts, pool sizes, log levels, feature flags → behavior and costs spiral out of control.
2. **Hardcoding scattered around**: environment switches mean code changes, and incident response can't reproduce "what was the configuration at the time".
3. **Forcing staging to clone prod capacity 1:1**: the cloud bill explodes; or the opposite, nothing like prod at all, so it finds no problems.
4. **Not validating env**: "weird" production behavior from a missing variable is much harder to debug than failing at startup.
5. **Secrets entering Git**: even after deleting the file, they are still in the history → they must be rotated.
6. **Everyone can read every secret**: a violation of least privilege.

## Lessons before and after

- **Before**: error handling, email, queues, search and the rest — all depend on "who to connect to, what timeouts, which secrets"; configuration is where those differences get funneled into one place.
- **After**: **lesson 18** on logging/monitoring — log levels and metric export targets are themselves configuration; **lesson 19** — graceful-shutdown timeouts are configuration too; **lesson 20** on security stresses secrets and misconfiguration; **lesson 26** on the twelve factors elevates "store configuration in the environment" to a principle.

## References and sources

- Source subtitles: `待整理的后端开发课程/17.md`
- Course thread: the "Config management" section of lesson 1's roadmap (environment decoupling, sensitive data, feature flags, env/JSON/YAML, flags vs static files)
