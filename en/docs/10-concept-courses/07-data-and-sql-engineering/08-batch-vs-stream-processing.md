<!-- en-source: docs/10-概念课程/07-数据与SQL工程/08-批处理vs流处理.md sha256:09c97093e4d599e760cc5c9d7849a6a4917b18452c5b5dc85d1b998ee38e4a4c -->
# Batch vs streaming

One-line intuition: batch is "recompute over pre-sliced time blocks"; streaming is "act as events arrive" — you are choosing among latency, cost, and correctness windows, not among buzzwords.

## Intuition

| | Batch | Streaming |
|--|--------------|------------------|
| Input | Bounded dataset (a given day's partition) | Unbounded event stream |
| Latency | Minutes to days | Seconds to minutes (depends on design) |
| Replay | Natural backfill by partition | Relies on retention and checkpoints |
| Correctness | Easy to align on whole days | Needs windows, watermarks, out-of-order strategy |
| Operations | Scheduled DAG | Long-running jobs + backpressure |

Reality is mostly a **simplified take on the Lambda idea** or a **unified batch-stream** setup: one set of lakehouse tables, with batch handling recomputation and reconciliation and streaming handling the low-latency intermediate state. Micro-batching is often the practical middle point: a small batch every 1–5 minutes, operating like batch, with latency close to near-real-time.

```mermaid
flowchart TB
  E[Event] --> Q[Queue]
  Q --> MB[Micro-batch 5min]
  Q --> ST[True streaming window]
  MB --> T[Tables]
  ST --> T
  B[Daily batch reconciliation] --> T
```

Key streaming concepts (useful in interviews and in the field):

- **Event time vs processing time**  
- **Watermark**: how much late data you are still willing to wait for  
- **Windows**: tumbling / sliding / session  
- **The exactly-once illusion**: you still need idempotent sinks  

## Worked example (numbers/scenarios)

**Scenario A: fraud scoring within 30 seconds**

Go streaming: transaction events → feature updates → model score. Daily-batch features only serve next-day analysis and can't keep up with interception.

**Scenario B: the executive daily GMV report**

Daily batch is enough; forcing streaming adds exactly-once and out-of-order costs without buying any business value. Batch plus quality reconciliation is steadier.

**Scenario C: RAG index freshness**

Policy changes should be searchable within 1 hour: use CDC/queue-triggered micro-batches to rebuild chunks; sub-second streaming embeddings are unnecessary (expensive and jittery).

| SLA | Lean toward |
|-----|------|
| T+1 reports | Daily batch |
| 15-minute ops dashboard | Micro-batch |
| <10-second reach | Streaming + a simple sink |
| Statutory reconciliation | Batch is authoritative; streaming is preview only |

**Number sense**: streaming jobs hold the cluster 24×7; batch can spin up elastically. When event rates are low, streaming's "idle cost" can exceed micro-batch's.

## Trade-offs interviewers ask about

1. **Is streaming always more advanced?**  
   - No. What's advanced is "the simplest architecture that matches the SLA".

2. **How do you avoid a double truth when batch and stream both run?**  
   - Designate an authoritative layer (usually the batch-corrected Silver/Gold); label streaming output `provisional`.

3. **Watermark set too large or too small?**  
   - Too large: latency goes up; too small: late data is dropped or needs side-output correction. Set it from the lateness distribution.

4. **Spark Streaming / Flink / in-warehouse continuous pipelines?**  
   - Follow the stack and team skills; watch semantics and operations, don't carry brand baggage.

## How FDEs use this in the field

1. Use one table to spell out each data product's latency SLA and its authoritative computation path.  
2. For AI scenarios, default to micro-batch first, then push to true streaming once value is proven.  
3. Demand a demo of "late events" and "replaying a day" — reject a streaming proposal whose team can't do these two things.  
4. Cost: put streaming's staffing and always-on fees into the unit economics, not just "low latency".  
5. Connect to the orchestration note: batch relies on DAGs; streaming relies on health checks and consumer-lag alerts.

## Related notes in this knowledge base

- Same track: [06-CDC change data capture](./06-cdc-change-data-capture.md), [03-idempotent data pipelines](./03-idempotent-data-pipeline.md), [10-orchestration DAG retry backfill](./10-orchestration-dag-retry-backfill.md), [11-Spark internals and performance](./11-spark-internals-and-performance.md)  
- Production: [04-production system design/15-message queues and PubSub](../04-production-system-design/15-message-queues-and-pubsub.md), [04-production system design/09-circuit breaking and backpressure](../04-production-system-design/09-circuit-breaking-and-backpressure.md)  
- Retrieval freshness: [02-retrieval and Agents/25-index freshness and staleness windows](../02-retrieval-and-agents/25-index-freshness-and-staleness-window.md)

## Going deeper: correctness windows and dual-track truth

### The allowed "how wrong for how long"
Is the streaming dashboard allowed to differ from the daily authoritative number by 0.5%? Write it down. Without a written window, the batch-stream dual track will quarrel for sure.

### Session windows and AI
Customer-service sessions and Agent traces often use session windows: an idle timeout cuts the segment. The timeout is a product parameter, not algorithmic mysticism.

### Backpressure
When downstream MERGEs are slow, the upstream can't pile up without limit — you need a drop policy (rarely), buffer expansion, or degraded sampling, plus alerting.

### Cost comparison table (for discussion)
| Option | Always-on cost | Staffing |
|------|----------|------|
| Daily batch | Low | Low |
| Micro-batch | Medium | Medium |
| True streaming | High | High |

### Recap
Sign the SLA first, then choose batch/stream; use late-event and replay drills as acceptance criteria, not as optional exercises.

## Quick checklist and a one-week rollout

### 60-second intake self-check
-  Are the success criteria measurable and alertable?
- When something fails, can it block downstream or degrade instead of failing silently?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls delivered in the same iteration as features, rather than slapped on at go-live?

### Suggested weekly rhythm
| Day | Action |
|----|------|
| D1 | Sketch the current state and the blast radius; name authoritative sources/identities/boundaries |
| D2 | Set minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Ship the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer communication points, and residual risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls and observable evidence, and finally the rollback/gates. FDE credit comes from being operable, not from stacking buzzwords.

### Common anti-patterns (repeated)
- A happy-path-only demo with no negative tests  
- Retries/automation amplifying incidents (missing idempotency or a kill switch)  
- Treating the prompt/documentation as the only enforcement point  
- Metrics that cannot be computed, or that nobody watches  
- Cost, quality, and security speaking as three mutually contradicting mouths  

### Handoff line for upstream and downstream
"The exit of this concept page is gates that can be written into an SOW and operating instructions someone can go on call with; the next note keeps filling in adjacent capabilities."

## References and sources

- Original synthesis: choosing batch, micro-batch, or streaming by SLA/cost/correctness window (this note).  
- The general concepts of event time and watermarks in stream processing (detailed in each engine's documentation).  
- The message-queue and CDC notes in this knowledge base.  
- Reminder: report the two latency numbers separately (capture latency vs business-visible latency).
