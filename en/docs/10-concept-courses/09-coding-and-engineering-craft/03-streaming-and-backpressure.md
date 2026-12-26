<!-- en-source: docs/10-概念课程/09-编码与工程手艺/03-流式与背压.md sha256:a15cad92d887a9e4e3f9b6146101cd8a5e5230b6388bc6d77d715a427ecdf7c0 -->
# 03 · Streaming and backpressure

One-line intuition: streaming lets users see the first token sooner, but when the two ends of the pipeline don't match speeds, **backpressure** decides whether you shed load smoothly or blow up memory and then cascade.

## Intuition

**Streaming**: the producer pushes while computing; the consumer displays/processes while receiving (LLM token streams, log tailing, partitioned message consumption).  
**Backpressure**: when downstream can't keep up, it signals upstream to "slow down / pause / drop or degrade", keeping the system running within finite bounds.

Streaming without backpressure ≈ an infinite queue: latency disguises itself as throughput, until OOM or a storm of timeouts.

```mermaid
sequenceDiagram
  participant U as User/downstream
  participant G as Gateway
  participant W as Worker/model
  U->>G: subscribe to stream
  G->>W: pull/forward
  W-->>G: chunk
  G-->>U: chunk
  Note over U,G: downstream slow → window full
  G->>W: pause pulling / reduce concurrency
```

Key quantities:

| Concept | Meaning |
|------|------|
| TTFT | time to first token/first byte (experience) |
| Throughput | tokens/s or messages/s |
| Buffer watermark | queue depth and byte count |
| Join point | where multiple producers converge on one consumer |

Division of labor with "circuit breaking": a circuit breaker stops fast on failure; backpressure matches speeds. The two often appear together.

## Worked example (numbers/scenarios)

**Scenario A: LLM SSE to the frontend**

The model produces 80 tokens/s; the frontend, because of rendering/translation plugins, actually consumes 20 tokens/s. If the gateway buffers without limit:

- a single connection's buffer grows to several MB  
- 1000 concurrent connections → a memory spike  
- after the client disconnects, the server still generates to completion (wasting \$)

Approach:

1. cancel at the read end → cancel upstream generation (cooperative cancel)  
2. bounded buffers (say N chunks); when full, block pulling or downsample non-critical streams  
3. heartbeats and idle timeouts, so half-open connections don't hold slots  

**Scenario B: an embedding pipeline**

Document parsing runs at 5k pages/minute; the embedding service can only do 800 pages/minute. Without backpressure: parsing temp files pile up until the disk is full.  
With backpressure: the parsing stage throttles on "pages in flight"; or when queue depth exceeds a threshold, it pauses pulling from object storage.

**Scenario C: a multi-tenant streaming API**

One stream from a big customer hogs the GPU's continuous batching. Use a **per-tenant budget of in-flight requests/tokens** as the backpressure entrance; return 429 + Retry-After when over budget, instead of letting everyone's P99 explode.

## Trade-offs interviewers ask about

1. **Push vs pull**  
   - Push: simple to implement, easy to overload.  
   - Pull/credit-based (the reactive streams idea): natural backpressure, higher complexity.  
   - HTTP/2, gRPC, and Kafka consumers each ship ready-made semantics — reuse before you build your own.

2. **Blocking backpressure vs dropping/degrading**  
   - Blocking: preserves completeness, but can cause head-of-line blocking.  
   - Dropping: preserves liveness, but the business must allow it (fine for metric sampling, not for billing flows).  
   - LLM conversations: prefer cancellation and rate limiting, not quietly dropping tokens.

3. **Should streaming always be on?**  
   - Interactive chat: usually yes.  
   - Batch extraction: whole segments are better for validation and retry.  
   - Intermediate tool-calling states: streaming the "thinking" can leak the system prompt — needs product review.

4. **Backpressure and retries**  
   - When downstream returns 429, upstream retries must add jitter, or the backpressure signal turns into a retry storm (see the production track's notes on rate limiting/retries).

## How FDEs use this in the field

- **Before the demo**: verify the cancellation chain — close the browser tab and GPU concurrency should drop.  
- **SLOs**: report TTFT, end-to-end latency, cancellation rate, and queue depth together.  
- **Contract**: the streaming API states clearly: heartbeats, maximum buffering, and whether billing stops after a disconnect.  
- **Debugging mantra**: "is it slow, or is the buffer growing?" — watching watermarks surfaces missing backpressure sooner than watching CPU.  
- **Align with the customer's infrastructure team**: their API gateway's buffering and timeouts usually choke the stream before your service does.

## Related notes in this knowledge base

- Same track: [08 Concurrency and the GIL](./08-concurrency-and-gil.md), [10 Big-O: complexity that really matters](./10-big-o-complexity-that-really-matters.md)  
- Production: [Circuit breaking and backpressure](../04-production-system-design/09-circuit-breaking-and-backpressure.md), [Retries with exponential backoff and jitter](../04-production-system-design/03-retry-exponential-backoff-and-jitter.md), [Rate limiting](../04-production-system-design/05-rate-limiting.md), [Latency optimization](../04-production-system-design/07-latency-optimization.md)  
- Agent event streams: [The AG-UI protocol](../02-retrieval-and-agents/28-ag-ui-protocol.md)

## Going deeper: a bounded-design checklist

### Four questions for every streaming pipeline

1. **Where is the bound?** memory/disk/in-flight requests  
2. **What happens when it's full?** block / 429 / degraded summary / drop sampled items  
3. **How does cancellation propagate?** from UI → API → worker → vendor  
4. **How do you observe it?** watermarks, wait time, tokens still generated after cancellation  

### Pseudocode watermark

```text
buffer = bounded(n)
on_chunk(c):
  if not buffer.try_put(c):
    metrics.backpressure++
    pause_upstream()
on_consume():
  resume_upstream_if_low_watermark()
```

### Its relationship with "feels fast"

Streaming improves **perceived latency**, not necessarily total completion time. If a downstream tool needs the complete JSON anyway, streaming too early adds half-parsed complexity — segment with "structured completion events" instead of streaming blindly.

## Recap

Streaming is the experience lever; backpressure is the survival lever. When an FDE delivers streaming, they must deliver cancellation, bounded buffers, and watermark metrics with it. The next note returns to algorithm craft: two pointers and sliding windows — the shared skeleton of rate-limiting and substring problems.

## References and sources

- Original synthesis: streaming and bounded backpressure in LLM/data-pipeline settings (this note)  
- This knowledge base's production-track notes, "Circuit breaking and backpressure" and "Rate limiting"  
- Public specifications such as Reactive Streams and gRPC flow control (concept level)
