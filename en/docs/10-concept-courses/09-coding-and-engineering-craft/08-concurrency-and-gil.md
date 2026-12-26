<!-- en-source: docs/10-概念课程/09-编码与工程手艺/08-并发与GIL.md sha256:c5d3532604fe3b54ae33a2978a5a34943fbb2946da830f986c97a5b7501b2366 -->
# 08 · Concurrency and the GIL

One-sentence intuition: Python's GIL means multithreading **can barely speed up CPU-bound work**, but I/O waits can still overlap; before choosing threads, processes, or asyncio, ask whether the bottleneck is CPU, waiting, or shared-state correctness.

## Intuition

**Concurrency**: the structure lets multiple tasks interleave their progress.  
**Parallelism**: genuinely executing on multiple cores at the same instant.  
**GIL (Global Interpreter Lock)**: the mutex in CPython that lets only one thread execute bytecode at any moment. The result:

| Workload | Threads | Processes | asyncio |
|------|--------|--------|---------|
| CPU-bound (pure Python) | Hard to speed up | Can parallelize | Poor fit |
| I/O wait (HTTP/DB) | Often effective | Effective but heavy | Best for many concurrent connections |
| Mixed | Split it: processes compute, async does I/O | Split at boundaries | Event loop + thread pool to offload CPU |

The GIL does not mean "no thread safety": shared structures still need locks; the GIL only protects the interpreter's internal consistency, not your business invariants.

```mermaid
flowchart TB
  Q[What is the bottleneck?] --> CPU[CPU-bound]
  Q --> IO[I/O wait]
  Q --> State[Shared mutable state]
  CPU --> MP[Multi-process / native extensions that release the GIL]
  IO --> TH[Thread pool or asyncio]
  State --> Lock[Locks / queues / immutable messages]
```

## Worked example (numbers/scenarios)

**Scenario A: batch-embedding 10,000 text segments**

Pure serial: at 50ms RTT per segment, roughly 500s.  
`ThreadPoolExecutor(max_workers=32)`: mostly waiting on the network, so throughput scales near-linearly until the rate-limit wall.  
With local ONNX CPU inference: extra threads may barely speed it up — go multi-process or batch into vectorized kernels (C/CUDA usually releases the GIL).

**Scenario B: a request processed twice**

Interview/incident question: a Python worker under "at-least-once" delivery, where timeout retries cause duplicate side effects.  
The usual root cause: non-idempotent processing + concurrent acks. Fixes: idempotency keys, moving side effects outside the transaction, a visible "in progress" state — "just add a thread lock" is not where it ends.

**Scenario C: asyncio + a blocking library**

Calling `requests.get` or heavy CPU parsing directly inside an async route → blocks the event loop, and tail latency across the whole site explodes.  
Offload to `asyncio.to_thread` or a process pool; or switch to a natively async driver.

**Scenario D: a small box in the customer VPC**

On a 4-core box, `multiprocessing` with 16 heavy model processes → memory exhaustion, which kills you faster than the GIL. Derive concurrency backwards from **RAM / connection count / provider RPM**, not from "bigger is better".

## Trade-offs interviewers ask about

1. **Why does the GIL exist?**  
   - A historical choice that simplified CPython object management and the C-extension ecosystem.  
   - Explaining the impact scores better than reciting the history: CPU-bound multithreading doesn't scale.

2. **Is it thread-safe?**  
   - Operation atomicity: a single bytecode step ≠ business-level atomicity.  
   - Concurrent writes to a `dict` can still corrupt it; transferring ownership through a queue is simpler.

3. **Can asyncio break through the GIL?**  
   - No. It uses single-threaded cooperative switching to raise I/O utilization.

4. **Free-threaded Python (the no-GIL experiment)**  
   - Knowing the ecosystem is changing is enough; version and extension compatibility at a customer site has to be measured for real — never gamble on it mid-delivery.

## How FDEs use this in the field

- **Measure first**: flame graphs / cProfile to tell CPU apart from wait.  
- **Default for I/O**: thread pool or asyncio; **default for CPU**: processes, batching, pushing the hot spot down into the vector store / inference service.  
- **Shared state**: prefer message queues and immutable events; share less mutable memory.  
- **With rate limiting / backpressure**: concurrency is the backpressure knob — see the streaming note and the production rate-limiting note.  
- **Coding round**: if asked "does multithreading speed up JSON parsing" — first ask whether the workload is CPU-bound, then bring in the GIL.

## Related notes in this knowledge base

- Same track: [Streaming and backpressure](./03-streaming-and-backpressure.md), [Testability and dependency injection](./02-testability-and-dependency-injection.md)  
- Production: [Idempotency](../04-production-system-design/04-idempotency.md), [Rate limiting](../04-production-system-design/05-rate-limiting.md), [Message queues and pub/sub](../04-production-system-design/15-message-queues-and-pubsub.md)  
- Interviews: [Coding and Learning round](../../04-interviews/coding-and-learning-rounds.md)

## Going deeper: a selection checklist and the pitfalls

### Decision table (practical)

1. Does native code that releases the GIL dominate? → threads may truly parallelize.  
2. Can the task be split without shared state? → process pool + result queue.  
3. Are there 10,000+ connections, almost all waiting? → asyncio.  
4. Must it coexist with a synchronous SDK? → isolate it in a small thread pool; don't pollute the event loop.

### Lock granularity

- Too coarse: pseudo-serial execution.  
- Too fine: deadlocks and complexity.  
- Middle ground: shrink the critical section to the few lines that update shared structures; no I/O inside the lock.

### Testing concurrency

- Inject clocks and fake I/O in unit tests (the testability note).  
- Stress-test "duplicate processing" and "lost acks" — more useful than a flaky test that sleeps 0.1 seconds.

### The 30-second verbal version

"The CPython GIL limits CPU-bound multithreaded parallelism; I/O can still overlap its waits with threads or asyncio. Shared mutable state needs locks or queues. I would profile first, then choose processes/threads/async, and make side effects idempotent."

## Recap

The scoring point in concurrency questions is **bottleneck classification + correctness**, not reciting jargon. The GIL is a CPython constraint, not a business lock. The next note moves to numerical stability — where silent NaNs come from in softmax and log probabilities.

## Field capacity estimation worksheet

Assumptions: each request spends 200ms purely waiting on the provider, 5ms of local CPU.

- Single thread: on the order of 5 QPS (dominated by waiting)  
- Thread pool of 40: in theory tens of QPS, up to the provider's rate limit  
- If local parsing becomes 80ms of CPU: the thread pool's gains collapse — push parsing down or go multi-process  

Fill in this table before arguing about "whether to adopt asyncio"; the argument gets an order of magnitude better.

## The dividing line with message queues

"Parallelism within threads" solves single-process utilization; "queues" solve peak shaving and the retry boundary. For duplicate-processing problems, look at delivery semantics and idempotency first — not locks.

## References and sources

- Original synthesis: choosing between GIL/threads/processes/asyncio in FDE scenarios (this note)  
- Public CPython GIL documentation and discussions (concept level)  
- This knowledge base's notes on idempotency, rate limiting, and backpressure
