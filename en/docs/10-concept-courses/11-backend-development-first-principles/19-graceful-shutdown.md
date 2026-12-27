<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/19-优雅停机Graceful-Shutdown.md sha256:4e6b5151ca2b540486d14f136160007e4408c4355d6b3870bf2a10c46493076d -->
# 19. Graceful Shutdown

## One-sentence intuition

A server going offline cannot slam the door on its way out: first stop letting new guests in, let the ones already inside finish their meal and pay, then turn off the lights and lock the door — otherwise payments may lose orders, double-charge, or corrupt data.

## Questions this lesson answers

- During rolling deployments / scale-up and scale-down, what happens to in-flight requests at the moment the old process must exit?
- How does the OS talk to a process with signals (signal)? What is the difference between SIGTERM / SIGINT / SIGKILL?
- What are the three steps of connection draining? How do you set the timeout?
- In what order should resources be cleaned up? What should HTTP, DB, WebSocket, and background tasks each watch out for?
- How do you coordinate with K8s, load balancers, and health checks?

---

## Core concepts in detail

### 1. A real scenario: a payment request at the moment of a deployment

Zero-downtime deployment guarantees that “the old instance does not fully disappear before the new one is ready”, but **the old instance must eventually stop**. If a critical payment is being processed at that moment:

- Is the request lost?
- Could a race condition cause a **double charge**?
- Refund and reconciliation nightmares?

The backend must think about these questions. The industry's answer is **Graceful Shutdown**: teaching the server to “leave politely”.

Analogy: while guests are still in your home, you do not push them out the door at closing time and slam it; you wrap up the conversation, see them off, tidy up, and only then close the door.

Benefits: a better user experience, and less data corruption, double charging, and lost transactions.

### 2. Process lifecycle

A backend runs in the OS as a **process**. A process has a lifecycle: startup (birth) → running (alive) → termination (death).

Graceful shutdown is all about “how it ends”. The OS **does not** kill a process power-switch style outright (unless it comes to SIGKILL); instead it communicates according to a protocol:

- OS: “Time to stop.”
- Application: “Give me a few seconds to tidy up, then I will go.”

The medium of this communication is **signals**.

### 3. Signals — IPC on Unix/Linux (and macOS)

99% of servers run Linux. Signals are one of the inter-process communication (IPC) mechanisms. The application **registers a handler**: when a specific signal arrives, it runs predefined cleanup and exit logic.

#### 3.1 SIGTERM (terminate) — a polite request

- Meaning: please wrap up and leave as soon as you can (a tap on the shoulder, not an instant knockout).
- The application gets a window to: finish the work in hand → clean up resources → exit.
- **Who sends it**: deployment systems, process managers, orchestration platforms — **Kubernetes**, systemd, **PM2**, and so on.

High-level steps after receiving SIGTERM:

1. **Finish existing / in-flight requests**
2. **Clean up resources**
3. **Exit**

#### 3.2 SIGINT (interrupt) — usually Ctrl+C

- Triggered by a developer pressing **Ctrl+C** in a terminal.
- Mostly a **user-initiated** local shutdown.
- **Handle it the same way as SIGTERM**: the intent in both cases is “stop cleanly”, whether a person or a program initiated it.

#### 3.3 SIGKILL (kill) — the uncatchable “power pull”

- It **cannot be caught, and cannot be ignored**.
- The application has no time to clean up; it dies instantly.
- Analogy: instead of clicking shut down, you pull the plug.

If you do not respect SIGTERM/SIGINT, the orchestrator will eventually **SIGKILL** you — the graceful shutdown window is taken away, and in-flight requests and resource cleanup all come to nothing. So the core of graceful shutdown is: **respond seriously to the polite signals and finish draining within the deadline**.

### 4. Connection draining — the restaurant closing metaphor

When a restaurant is about to close:

1. **No new guests are let in at the door**
2. **Guests already dining are told**: you have 15–20 minutes to finish eating, pay, and leave
3. Then the doors really close

The backend works the same way after receiving the shutdown signal:

1. **Stop accepting new connections / new requests** (stop piling new work onto the plate)
2. **Let the in-flight (on-the-fly) requests already being processed finish**
3. **Close the connections and exit**

The details differ across architectures, but the principle is the same:

| Type | Graceful behavior |
|------|----------|
| **HTTP backend** | Stop accepting new HTTP; wait for in-flight requests to finish |
| **Database process** | Stop new queries/transactions; finish the existing ones; then close connections |
| **WebSocket** | Notify clients of the imminent close first, then close the socket (never cut it off abruptly) |

#### Timeout — the hard limit

You cannot wait forever. **30s** is common in production (60s also exists, depending on the business). After the timeout, shutdown is forced (which may still end in SIGKILL).

Trade-offs in timeout design:

- **Too short**: interrupts legitimate long requests
- **Too long**: deployments slow down and the system becomes sluggish

Basis: **typical request duration** plus operations requirements. 30s is often enough for an ordinary API; WebSockets / long-running tasks need a separate evaluation.

#### Coordinating with load balancing / service discovery / health checks

Connection draining also has to be coordinated with **LB, service discovery registration/deregistration, and health checks**: when an instance is about to go offline, it should be removed from the traffic pool as quickly as possible, so that new requests stop coming in. (The course only mentions this in passing: it is an advanced topic, coordinated with things like K8s readiness.)

**K8s / rolling deployment scenario (how it chains together)**:

1. The new Pod becomes Ready and starts taking traffic
2. The old Pod receives **SIGTERM**
3. The old Pod: fails readiness / deregisters from service discovery → **stops accepting new requests** → waits for in-flight ones (within `terminationGracePeriodSeconds`) → closes DB/Redis, etc. → exits
4. If it has not exited when the timeout expires → **SIGKILL**

Therefore: the application's graceful shutdown timeout should be **less than** the force-kill grace period the platform gives it, with headroom left over.

### 5. Resource cleanup

“Resources” are system objects held at runtime, for example:

- File handles
- Network connections
- Database connections / connection pools
- Temporary files, caches
- Other system resources

Not cleaning up → handle and connection leaks → memory and FD exhaustion, degraded performance.

**Databases**: before shutdown, transactions should be **explicitly committed or rolled back**, otherwise you risk inconsistency, deadlocks, and corruption.

**Cleanup order: release resources in the reverse order you acquired them**

Example: you connected to Redis first, then to the DB → at shutdown, close the DB first, then Redis (or by dependency: stop the services on the upper layer first, then close the underlying connections). Avoid “a dependency being shut down while something still uses it”.

### 6. Code-level intuition (language-agnostic)

Typical framework flow (the course demonstrates with Go, but the concepts are universal):

1. Register a handler listening for **SIGINT / SIGTERM**
2. When triggered, invoke shutdown:
   - First **HTTP Server Shutdown**: the framework internally stops accepting and drains the existing connections
   - Then **close the DB**: stop new queries, finish the ones in progress, close the pooled TCP connections
   - Then shut down **background tasks / Redis** (e.g. async queue workers exit gracefully)
3. Log: signal received → each component closes → “server exited”

Locally, even with no in-flight requests, pressing Ctrl+C may show an orderly shutdown log sequence on the order of a second — a sign that the full flow ran rather than an instant crash.

Most languages/frameworks have ready-made APIs (copying the official example is enough), but you **must understand what is happening and why it matters**.

---

## Checklist

- [ ] Handle both SIGTERM and SIGINT, with identical logic
- [ ] Stop accepting new requests → finish in-flight ones → release resources in reverse order → exit
- [ ] Set a sensible shutdown timeout; align it with the K8s `terminationGracePeriodSeconds`
- [ ] DB transactions are explicitly committed/rolled back; connection pools are closed
- [ ] WebSocket / long-lived connections get an “about to close” notification
- [ ] Background workers wait for the current task to finish before exiting
- [ ] During rolling deployments, coordinate with readiness: remove traffic first, then SIGTERM and drain
- [ ] The shutdown process has structured logs, making it easy to confirm whether it was truly graceful

## Common pitfalls

1. **Ignoring signals**: you end up SIGKILLed with payments/DB writes cut off halfway.
2. **Stopping HTTP only, forgetting DB/Redis**: connection leaks or hanging transactions.
3. **Wrong cleanup order**: closing the DB while caches are still being flushed → an error storm.
4. **Timeout mismatched with the K8s grace period**: the platform has already SIGKILLed you while the application still believes it is draining.
5. **LB still hitting the old instance**: health checks were not failed first / service discovery was not deregistered.
6. **Cutting off WebSockets abruptly**: poor client experience and inconsistent state.

## Relation to neighboring lessons

- **Before**: lesson 17 covers configuration, including timeouts; lesson 18 covers making application shutdown logs observable.
- **After**: lesson 21 on horizontal scaling and rolling deployments depends on graceful shutdown even more; lesson 29 on DevOps / K8s deployment strategies (rolling, red-green) is directly related; lesson 22 on concurrency touches in-flight requests and workers.

## References and sources

- Source subtitles: `待整理的后端开发课程/19.md`
- Roadmap: signals (SIGTERM/SIGINT/SIGKILL), stop accepting requests, finish in-flight work, close external resources, then terminate the process; restart / scale-down / microservices / long-running-task scenarios
