<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/16-错误处理.md sha256:2eba050d78e71d2bfae222ceb36f7684de2229bd1bf4e39363d24f6e7b775ef0 -->
# 16. Error handling

## One-sentence intuition

Errors are not exceptional events; they are the backend's everyday weather. The question is not "will something go wrong" but "when it does, can you detect it fast, contain the damage, speak plainly to users, and leave enough clues for the inside" — use fail-fast to keep sick code from going live, and fail-safe / degradation to protect the core experience.

## Questions this lesson answers

- How do logic errors differ from runtime/infrastructure errors? Which is more insidious?
- When do you use fail-fast versus fail-safe / graceful degradation?
- Why is the global error handler the "final safety net"?
- How do you write error messages that are "user-facing" yet "leak nothing"?
- Where do Sentry, health checks, and alerting each stand in a fault-tolerance system?

---

## Core concepts in detail

### 1. Mindset: errors are the norm

The reality checklist (how the course opens):

- Database queries will fail  
- External APIs will time out  
- Users will throw dirty data at you  
- The business will run into edges nobody thought of  

The question is never "whether it will happen" but **whether you are ready when it does**. This lesson leans **mindset and principles**; it is not a try/catch syntax lesson for any particular framework.

The target mindset: **fault tolerance** — anticipate the worst case, and know how to detect it and converge on a fix.

### 2. A map of error types

#### (1) Logic errors — the most insidious

The code **runs fine**; the results **are wrong**.

Example: an e-commerce discount applied twice → shipping cost goes negative → the app doesn't crash, but **every order loses money**; it can lie dormant for weeks or months.

Common causes:

- Misunderstood requirements (vague sprint communication)  
- Algorithm/pricing computed wrong  
- Some user-behavior edge case never covered  

When payments or security are involved: it can keep **corroding data and reports**, which is more dangerous than a straight 500. Defenses: tests, monitoring business metrics (sudden success-rate drops), code review, reconciliation.

#### (2) Database errors

The backend is almost welded to the DB; DB down ≈ product down.

| Subtype | Examples |
|------|------|
| **Connection errors** | Network, DB overload, **connection pool exhausted** → waves of 500s, blank frontend screens |
| **Constraint violations** | Duplicate UNIQUE email; an order referencing a nonexistent customer_id (foreign key) |
| **Query errors** | SQL misspells a table name; an overly complex query times out |
| **Deadlocks** | Transactions waiting on each other in a cycle |

Connection pools: TCP connections opened in advance to avoid a handshake every time — an optimization that can itself become a failure point (pool exhausted).

Constraint errors: many should be blocked earlier at the validation layer; **uniqueness** is ultimately known only by the DB → it must be translated into a friendly message ("that email is already registered"), not surfaced as a raw 500.

#### (3) External service errors

Payments, email, S3, Redis, Clerk/Auth0… each one is a **failure point you don't control**. And you can't build everything yourself.

Failure causes include:

- Network: timeouts, DNS failures, partitions  
- Auth: bad credentials, expired tokens, insufficient permissions  
- **Rate limiting, 429**: the third party decides you're sending too many requests  
- **Service outage/maintenance**: AWS/GCP event-level cascades  

Countermeasure intuition: exponential backoff, degradation, fallback nodes, isolating the core path (payments/orders) from the non-core (recommendations/email).

#### (4) Input validation errors

Data from users/clients that doesn't conform — the **most predictable and easiest to handle** category.

Enforce at the entrance: format (email/phone/date), ranges (amount bounds, string lengths, array lengths), required fields → usually **400 Bad Request**.

Echoes lesson 9 on validation: validation is the first line of defense against dirty data and malicious input.

#### (5) Configuration errors

Missing environment variables; staging/prod configuration inconsistent.

| Strategy | Result |
|------|------|
| **Validate required config at startup; refuse to start if missing** | Best: under blue-green deployment the old version keeps serving, and a new version that can't start doesn't switch traffic |
| **Ignore at startup; blow up only when some API runs** | Worst: a 500 right in the user's face |

→ This is the classic application of **fail-fast** (next section).

#### (6) Runtime errors, broadly understood

Everything that blows up while the process is already serving traffic: uncaught exceptions, null pointers, timeouts, unavailable dependencies, resource exhaustion… as opposed to "problems you can catch at compile/startup time".

The strategy divide:

- Discoverable before startup → **fail as early as possible**  
- Unavoidable while running → **isolate, degrade, retry, alert**  

### 3. Fail-fast vs Fail-safe

#### Fail-fast

**The moment you find an invariant broken, stop immediately**; don't keep running in an erroneous state.

Course example: missing `OPENAI_API_KEY` → **the process fails to start**, rather than 500ing for the first user who generates an image after launch.

It also applies to: taking traffic before a migration finishes, not marking healthy when a critical dependency won't ping, returning 400 immediately on validation failure.

#### Fail-safe / graceful degradation

For **unrecoverable or temporarily unavailable** dependencies: **shrink the blast radius** and preserve core functionality.

Example tactics:

- Redis is down → fall back to the DB or turn off personalization; **ordering still works**  
- The recommendation service is down → show the default list  
- Email is down → registration succeeds; the email goes into a queue to retry later (lesson 14)  

The course's phrasing: **containment + graceful degradation** — switch to cached data, turn off non-essential features, provide alternative paths.

| | Fail-fast | Fail-safe / degradation |
|--|-----------|------------------|
| Timing | Startup, configuration, clearly invalid input | Dependency failures while running, local overload |
| Goal | Don't serve while sick | Don't take the whole site down with you |
| User perception | Deployment failure / a clear 4xx | "Some features unavailable" but the main flow still completes |

The two are not opposites: in the same system, **configuration uses fail-fast, external dependencies use fail-safe**.

### 4. Recoverable vs unrecoverable: immediate response strategies

| Type | Examples | Strategy |
|------|------|------|
| **Recoverable** | The email API hiccups, brief connection-pool pressure, a network blip | **Retry + exponential backoff**; be careful not to beat an already overloaded system to death |
| **Unrecoverable (short term)** | A dependency down for a long time, a feature wholly unavailable | **Containment + degradation**; switch to backups, turn off non-core features |

Automatic recovery: process restarts, clearing bad caches, failing over — rehearse it; automating carelessly can sometimes **amplify the outage**.  
What needs human judgment: write clear runbooks that can be executed quickly under pressure.  
**Data integrity first**: backups, point-in-time recovery, log replay — data is the one asset that, once gone, truly cannot be recovered.

### 5. Active probing: start handling errors before they happen

Course quote: **the best error handling happens before the error does.**

#### Health checks

- `GET /health` or `/status` → **200 means alive** (load balancers/orchestrators use this to pull sick instances)  
- Not enough: you must also verify it is **actually doing the work**  
  - DB: connectivity + whether representative query times are degrading  
  - Payments: test transactions on a schedule  
  - Email: probe emails to internal addresses  
  - Auth: test issuing / verifying a token  
  - Config loaded, critical caches warmed, internal structures consistent  

Put together = **proactive error detection**.

#### Monitoring and observability (touched on here; the series digs deeper later)

- Don't watch error rates only; **performance degradation** is often the precursor to a crash  
- Cover: HTTP, DB, external dependencies, business-logic errors  
- Performance: latency, resources, throughput  
- **Business metrics**: successful payments suddenly dropping — even when the technical error rate "looks fine"  
- Logs: structured JSON, easy for Grafana/Loki etc. to aggregate  

### 6. Propagation control and error boundaries

Not every error should be "swallowed" on the spot:

- Low-level exceptions get **wrapped with context** and thrown upward; the layer with business semantics makes the call  
- Language tools: try/catch in JS/Python; Go's `error` returned layer by layer  
- **Service boundaries**: timeouts, separate processes, **decoupling via message queues** — one service's bug doesn't drag another service to death  

→ The same philosophy as lesson 14's queues: an async boundary is a failure boundary.

### 7. Global error handling — the final safety net

The typical layering:

```
Routing → Handler (validation/binding) → Service (orchestration) → Repository (single SQL statements)
```

Any layer can blow up: validation failures, unique constraints, no rows, foreign key failures…

**Global error middleware** (the gate every request passes through):

1. Each layer **bubbles** errors up to the middleware (throw or return error)  
2. The middleware maps them to HTTP responses **by error type**  

The course's book-management example:

| Error | To the user |
|------|--------|
| Title over 500 characters (validation) | **400** + field explanation |
| Title UNIQUE conflict | **400** "book already exists" (a user-data problem, not a 500) |
| `SELECT` returns no rows | **404** "no book with id=123" |
| Foreign key: author id doesn't exist | **404** "author does not exist" |
| Unrecognized exception | **500** + **generic copy** "something went wrong" — **never return the raw stack trace/table names** |

Two big benefits:

1. **Robustness**: one Repository forgetting to handle a constraint no longer means users just see an opaque 500  
2. **Deduplication**: the mapping logic lives in one place, instead of being copy-pasted into every SQL call  

Build it once, tweak it for years — the course calls it one of the best investments in error handling.

### 8. User-facing error messages × security

#### Principles

- **To users**: actionable (which field to fix, what to do next)  
- **To attackers**: nothing about internal structure (table names, constraint names, SQL, stack traces)  
- **To operations**: full detail goes into the logs (with a correlation id), not into the response body  

The default 500 branch: fixed copy (Internal Server Error / Something went wrong); the raw error is only logged.

#### The classic login-endpoint counterexample

Don't distinguish between:

- "This email doesn't exist"  
- "Wrong password"  

Unify them: **"Incorrect email or password"**  

Otherwise attackers can enumerate which emails are registered, then hammer the hits with password guesses (OWASP and other cheat sheets have systematic guidance).

#### Log security

Even if logs "stay on the internal network", big companies' logs often flow into multiple SaaS products; in breach events **logs are a heavy casualty zone**.

Never write to disk: passwords, full card numbers, API keys, unnecessary PII like emails.  
For auth failures: log the **user id + correlation id** first, never the plaintext password.

### 9. Sentry and alerting: turning "unknown 500s" into actionable signals

The course stresses the monitoring/alerting mindset; common engineering implementations:

| Tool role | What it does |
|----------|--------|
| **Sentry** (or similar) | Captures unhandled exceptions and explicit `captureException` calls: stack traces, release versions, user context, breadcrumbs; groups by fingerprint to avoid an alert flood |
| **Metric alerts** | Error rates, P99, queue depth, health check failures → PagerDuty/SMS/Feishu |
| **Log systems** | Full-text search and audit (can pair with ELK, see lesson 15) |

Practical advice:

- The global handler **reports to Sentry** when returning a 500  
- Expected 4xxs should **not** flood the feed as exceptions (or go into a separate low-priority lane)  
- Alerts need an **actionable runbook**, so it isn't "the pager rings at midnight and nobody knows what to restart"  

### 10. Rate limiting and backoff (external dependencies)

You receive a **429** → wait → wait twice as long and try again (exponential backoff). Same family of algorithms as lesson 13's self-built rate limiting and lesson 14's task retries.

---

## Checklist

- [ ] Can tell logic errors apart from infrastructure/runtime errors, and knows why the former are dangerous  
- [ ] Can list the four failure families: DB / external dependencies / validation / configuration  
- [ ] Can explain fail-fast with "validate configuration at startup"  
- [ ] Can explain fail-safe / graceful degradation with "ordering still works when Redis is down"  
- [ ] Can distinguish recoverable (retry) from unrecoverable (degrade)  
- [ ] Knows a health check is more than a ping — it must probe the DB/critical dependencies  
- [ ] Can draw the global error middleware and its 400/404/500 mapping  
- [ ] Login error copy doesn't leak "whether the user exists"  
- [ ] 500s don't return internal details; sensitive information stays out of logs  
- [ ] Knows where Sentry/alerting sit in "detection and grouping"  

## Common pitfalls

1. **Logic errors without monitoring** → quietly losing money  
2. **Constraint violations surfacing as 500s** → users can't fix their own email  
3. **Missing config that only blows up at runtime** → a slice of traffic eats all the errors  
4. **Retries without backoff / without a cap** → avalanche  
5. **Degradation never designed** → Redis falls and the whole site falls  
6. **Every layer formats errors its own way** → inconsistent behavior, easy to miss  
7. **Sending raw DB errors to the frontend** → aiding injection and reconnaissance  
8. **Login distinguishing "no such user / wrong password"** → account enumeration  
9. **Logging passwords and keys** → the log pipeline becomes a leak surface  
10. **Only /health returning 200** → the instance is "alive" but can no longer query the DB  

## Lessons before and after

| Direction | Content |
|------|------|
| **Before · Validation** | Input errors should become 400s at the entrance, not fall to the DB and blow up there |
| **Before · Lesson 12, DB** | Connection pools, constraints, and deadlocks are one of error handling's main battlegrounds |
| **Before · Lesson 13, Caching** | Cache failures are a regular fixture of degradation drills |
| **Before · Lesson 14, Queues** | The home ground for retrying recoverable errors; Workers deserve errors and alerting just as serious as the API's |
| **Before · Lesson 15, ES** | A down search should degrade, not drag the whole page to death |
| **After** | Configuration management and the logging/monitoring/observability topics (course preview) |

## References and sources

- Course subtitles: `待整理的后端开发课程/16.md` (Error handling mindset)  
- Course focus: error taxonomy, proactive detection, recoverable/unrecoverable, the global handler, safe copy and logs, graceful degradation  
- Aligned with engineering practice: the fail-fast vs fail-safe framing; Sentry/alerting as common observability components; OWASP's authentication copy guidance (the course mentions the cheat-sheet idea)  
