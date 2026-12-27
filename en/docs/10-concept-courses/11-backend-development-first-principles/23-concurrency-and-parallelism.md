<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/23-并发与并行.md sha256:544eb1771774a91e0687cf90f5a10b30b00c5d697eca52a4cb38a2a0e960b120 -->
# 23 · Concurrency and parallelism

One-sentence intuition: backends spend most of their time **waiting on I/O** (databases, outbound calls, disks) while the CPU sits idle; **concurrency** lets the program do other things while waiting, while **parallelism** is multiple cores truly computing at the same instant — most web APIs need concurrency more, and only CPU-heavy work needs parallelism more.

## What this lesson sets out to solve

- If a web server could only handle one request at a time, why would it be unusable in production?
- During the tens to hundreds of milliseconds waiting on the DB, what is the CPU doing? How much gets wasted without concurrency?
- How do you tell **I/O-bound** from **CPU-bound**? Which side do backends usually lean toward?
- What is the difference between **concurrency** and **parallelism**? Can a single core “handle” multiple requests at the same time?
- How do OS-level **threads**, the **event loop**, and Go's **goroutines** each work? What do they cost?
- What is `async/await` doing underneath? Does single-threaded async mean no race conditions?
- How does shared state cause races? What is the intuition behind locks / mutexes / channels?

This lesson leans toward **mental models**, not a list of tricks to “copy-paste and ship”; understanding them pays off in debugging, structuring code, and choosing architectures.

---

## Core concepts in detail

### 1. Why you must be able to “do several things at once”

If a server is synchronous and handles one browser request at a time: the other thousand-odd users can only queue up or receive a “busy”. Unacceptable in production.

Every language/runtime (Node, Python, Rust, Go…) provides a way to express “handling several things at once” (`async/await`, threads, goroutines, virtual threads, etc.). Many people can use these keywords without understanding the machinery behind them — this lesson fills in that foundation from the root.

---

### 2. The cost of skipping concurrency: an idle CPU while waiting on I/O

A typical API: receive request → query DB → wait for the result → return.

While waiting on the network (~1–2ms local; ~20–30ms cross-AZ; ~90–100ms cross-region), if the program is **fully synchronous and one request at a time**:

- The CPU sits **idle**, just waiting for packets;
- Rough arithmetic for a modern CPU: about **3 billion instructions/second ≈ 3 million instructions/millisecond**; idling for 100ms ≈ wasting about **300 million** instructions that could have executed.

A more realistic mid-complexity API: 3–5 DB calls plus email/Redis etc., about 5 network round trips in total; if each averages 50ms of waiting → about **250ms of pure I/O wait**, with only about **10ms** of real CPU work → the hardware sits **idle ~95% of the time**.

The course's summary: a typical backend spends **>70% of its time on I/O** (network, files, stdin/stdout). What concurrency solves is exactly this: while waiting on I/O, use the CPU/memory to work on **other requests or tasks**.

---

### 3. I/O-bound vs CPU-bound

| Type | Meaning | Examples |
|------|------|------|
| **I/O-bound** | The bottleneck is waiting on the outside world (network/disk etc.); the CPU cannot help | DB, outbound HTTP, reading files, writing logs |
| **CPU-bound** | The bottleneck is computation | JSON parsing/validation (usually short), image matrix math, cryptographic JWT verification, video encoding |

Most backend paths are **I/O-bound** → **concurrency is nearly a hard requirement**: otherwise you cannot keep a large number of waits suspended at once.  
CPU-heavy work (images, video, heavy crypto) benefits more from **parallelism (multiple cores)**. Most SaaS APIs need both, but lean overall toward concurrency; unless the business itself is transcoding/encryption intensive.

---

### 4. Concurrency vs parallelism (keep them straight)

**Parallelism**  
Executing multiple instructions at the same instant → requires hardware: at least two cores for two instructions to be truly parallel. One core can execute only one instruction at any moment.

**Concurrency**  
About **how you structure the program**: multiple pieces of work can be started, paused, and resumed, giving the impression of “advancing simultaneously”; **a single core can do it**. At any instant only one instruction still runs, but they interleave across time slices.

The mnemonic (as the course puts it):

- Parallelism = **doing** multiple things at the same time;
- Concurrency = **dealing with** multiple things at the same time (even if only one is being done at any given moment).

#### Timeline intuition (concurrency on one core)

Requests A and B arrive at the same time, with only one core:

1. A uses the CPU first for validation/deserialization, about 5ms;
2. A issues a DB query and enters a wait → the scheduler hands the CPU to B;
3. B computes for a while and then also waits on the DB;
4. A's DB result returns first → A gets the CPU again, wraps up, and responds; the same for B.

From the client's perspective, A and B are “both being processed”; zoom into any instant and the CPU serves only one of them. That is concurrency. With two cores, A and B can be truly parallel **within the same time window**.

The server is also writing logs, sending telemetry, and running background tasks — the CPU hops among the many tasks “waiting on I/O”, avoiding idle time.

---

### 5. The two underlying mechanisms: threads and the event loop

goroutines, `async/await`, Java virtual threads and the like are mostly built on top of these two (or variants of them).

---

### 6. The thread model

A thread = an independent execution flow provided by the OS. When creating a thread, the OS prepares:

- A **stack**: the function call chain and local variables;
- An **instruction pointer**: which line execution reached, so it can switch back.

**Scheduling**: the **OS scheduler** decides who runs and who stops. Each thread usually gets a time slice (millisecond level), and when it expires the OS **preempts** — pausing and switching away whether the thread likes it or not.

On **blocking I/O** (reading a socket, waiting on the DB): the thread tells the OS “I'm stuck” → marked as blocked → the CPU switches to another runnable thread; once the I/O completes it becomes runnable again and waits for the scheduler to pick it (not necessarily getting the CPU right away).

**Processes vs threads**: separate processes have isolated memory; **threads within one process share the heap/globals** — they can read and write the same objects through pointers, communication is fast (no copying, no serialization), but races are extremely easy (more below).

With multiple cores, multiple threads can be truly parallel, speeding up CPU-bound work.

#### The three big costs of threads

1. **Memory**: on Linux the stack can reach ~8MB virtual (physical allocated on demand), still a real cost. With “one native thread per request”, a 10,000-concurrency spike × 0.5–1MB ≈ several GB for stacks alone, easily OOM.  
2. **Creation**: requires a syscall; the kernel builds the stack, data structures, and hooks it into the scheduler — microseconds to milliseconds, a source of latency under high concurrency.  
3. **Context switches**: saving registers, bookkeeping, picking the next thread, restoring — about 1–10µs; when threads vastly outnumber cores, much of the time goes to switching rather than working. Under high concurrency, “one thread per request” often struggles.

Recommended further reading (mentioned in the course): *Operating Systems: Three Easy Pieces*.

---

### 7. The event loop model

The typical shape: a **single thread** plus callbacks/queues, piling up concurrency without “many OS threads”.

The key rule: **never block the event loop**.

A request needs a DB query: instead of dumbly waiting, it uses a language primitive (usually `async`) to register “continue when the result comes back” and hands CPU control back to the event loop; the task goes into a queue. Each loop iteration checks whether I/O has completed (OS capabilities like Linux **epoll** and macOS **kqueue** can watch large numbers of connections at once), and runs the corresponding callback when it has.

For **I/O-bound** work, the event loop is usually more efficient than “massive thread counts” — no enormous stacks, no frantic context switching.  
For **CPU-bound** work, threads + parallelism are often faster; run a 100ms heavy computation on the event loop thread and the **whole loop stalls**, with every request suffering together.

That is why languages like JS heavily promote callbacks / Promises / `async/await`, guiding you to hand over control at I/O points.

#### What async/await is

Compared with “callback hell” (nesting `db.query(..., cb)` many layers deep), `async/await` is **syntactic sugar**: the code from `await` to the end of the function is logically equivalent to “the callback after the I/O completes”. Control is handed over for **that function** while the event loop does other things; when the result returns, execution continues from the line after the `await`.

Underneath, think of it as a **state machine**: each `await` is a state boundary; an `async` function compiles into a state machine that can be paused/resumed. This also explains:

- Why you can only `await` inside an `async` function (the whole function has to become a state machine);
- Why blocking the event loop is fatal (the state machine cannot advance to its next state).

---

### 8. Goroutines / virtual threads (Go as the example)

If “thread” means a native OS thread → heavy. Go provides the **goroutine** (conceptually like a virtual thread, though the docs do not call it that): managed by the **Go runtime scheduler**, rather than one live OS thread apiece.

- The HTTP standard library commonly starts a goroutine **per request**; because they are so light, this is affordable.  
- `GOMAXPROCS`: by default, about as many OS threads (Ms) as CPU cores; goroutines (Gs) enter the threads' queues.  
- When a G blocks on I/O → the runtime pauses that G and another G runs on the same M; the switch is often close to **changing a pointer**, far lighter than an OS context switch.  
- Tens of thousands of goroutines can exist at once, mapped onto a small number of OS threads.

Intuition: like the thread model, but with one more layer of user-space scheduling, efficient for both I/O and CPU. Java's newer virtual threads belong to the same “lightweight user-space task” family.

---

### 9. Comparing the three models on “two requests + a DB”

| | Thread model | Event loop | Go goroutine |
|--|----------|----------|--------------|
| Pausing | The OS blocks/switches threads | Register a callback; single-threaded loop | The runtime pauses the G and switches to another G |
| Resuming | The OS scheduler | Callback / await continuation | The runtime scheduler |
| Typical cost | Heavy stacks + switching | Light single thread, but afraid of CPU jams | Extremely light; one G per request is acceptable |

Their outward behavior (all can serve multiple requests simultaneously) is similar; efficiency and programming constraints differ.

---

### 10. Races and shared state (concurrency's “tax”)

Most concurrency problems come from **shared mutable state**.

#### Lost update

Two threads do `+1` on the same `counter`; the ideal result is 2. In reality the read → add → write steps can interleave — both threads read 0, both write 1 → **one update is lost**. That is a **race condition**.

#### Single-threaded async is not immune either

Example: a global `balance=100`, two concurrent `withdraw(100)` calls:

1. The first checks `balance >= 100`, passes, and `await`s the withdrawal → hands over control;  
2. The second passes the same check (still seeing 100);  
3. The first comes back and reduces balance to 0;  
4. The second subtracts again → **-100**.

The `await` boundary is the interleaving window. **Single-threaded async ≠ race-free**.

#### Common countermeasures (at the intuition level)

- **Locks / mutexes**: grab the lock before entering the critical section, allowing only one actor at a time to modify shared state;  
- **Channels (Go)**: use message passing, with a **single** goroutine owning and updating the state, so multiple actors never write the same variable directly.

The details can go extremely deep; this lesson's goal is to build the I/O vs CPU and concurrency vs parallelism framework, then go learn synchronization primitives with the right questions in mind.

---

### 11. Tying this lesson together

- **I/O-bound + high concurrency** (web, gateways, lots of outbound calls): `async/await`, event loops, and goroutines/virtual threads usually fit better.  
- **CPU-bound** (images/video/heavy computation): threads + **parallelism** often fit better.  
- Concurrency: don't waste the CPU while waiting on I/O.  
- Parallelism: multiple cores computing more at the same instant.  
- Most backend work leans **toward concurrency**; understanding the difference is what lets you pick the right tool.

---

## Backend rules and best practices (checklist)

- [ ] When designing an API, tell apart: is this part waiting on I/O, or eating CPU?  
- [ ] I/O-heavy services: avoid “synchronous blocking + extremely low concurrency” wasting machines.  
- [ ] Event-loop languages: no long CPU-heavy work between callbacks/`await`s; offload heavy work to workers/thread pools.  
- [ ] Do not assume “one OS thread per request” to sustain high concurrency (unless you have a lightweight model like virtual threads/goroutines).  
- [ ] Shared mutable state (in-memory counters, balances, cache maps): assume races by default; use locks, a single writer, or put the truth in a DB transaction.  
- [ ] Do not assume there are no races just because you use `async/await`.  
- [ ] When choosing: concurrency solves “waiting on lots of I/O at once”; parallelism solves “computing faster” — ask the right question before picking a model.

---

## Common pitfalls and anti-patterns

1. Synchronously blocking the whole request chain: the machine's CPU is idle while users queue.  
2. Doing heavy image processing in Node / a single-threaded event loop → the whole site freezes.  
3. Treating concurrency and parallelism as synonyms and expecting “true simultaneous computation” on a single core.  
4. Thread explosion: creating native threads without a cap → memory and context switching wreck latency.  
5. Multiple threads modifying a shared map/counter without synchronization → occasional wrong balances, hard-to-reproduce bugs.  
6. Async withdrawals/inventory: an `await` inserted between the check and the decrement → double spending or overselling.  
7. Learning only keyword usage, then being unable to debug scheduling/blocking problems.

---

## Relation to neighboring lessons

- **Before (lessons 21–22)**: scaling and performance, scaling out to multiple machines; this lesson explains how **inside one machine** multiple requests are handled at once.  
- **Before (lessons 14, 18)**: background tasks and observability — under concurrency, tasks and metrics are even more sensitive.  
- **After (lessons 24–25)**: uploads and downloads are classic long I/O; you will run into “don't let big files drag down the worker/event loop” again.  
- In language lessons/practice: Go's per-request goroutine by default, Node's event loop, Java's virtual threads — all map onto this lesson's models.

---

## References and sources

- Original course subtitles: `待整理的后端开发课程/23.md`
