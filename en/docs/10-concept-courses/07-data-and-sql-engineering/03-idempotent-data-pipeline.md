<!-- en-source: docs/10-概念课程/07-数据与SQL工程/03-幂等数据管道.md sha256:a79ee36117cd5fb93992afbcc50d1bb3aad77b510ec43af184caf18c4e37bf86 -->
# Idempotent data pipelines

One-sentence intuition: pipelines rerun, backfill, and deliver at least once — idempotency makes "running twice" not mean "counting the books twice".

## Intuition

**Idempotent data pipeline**: the same input batch (or the same offset range) is processed once or many times, and the target table's business state converges to the same result. In reality, messaging and schedulers are almost always **at-least-once**; without idempotency, retries create duplicate order rows, duplicate charges, and duplicate vector index entries.

Common implementation levers:

| Layer | Mechanism | Notes |
|------|------|------|
| Batch key | `batch_id` / partition date / Kafka offset range | Every run is addressable |
| Write semantics | Upsert / MERGE / overwrite partition | Avoid blind appends |
| Dedup key | Business primary key + version | A unique constraint as the backstop |
| Side effects | External APIs carry an Idempotency-Key | Calls outside the pipeline are just as dangerous |
| State store | High watermark / checkpoints | Resume from a safe point after failure |

```mermaid
flowchart LR
  R[scheduler retry] --> J[job]
  J --> M[MERGE on business key]
  M --> T[target table converges]
  J --> X[external API]
  X --> K[Idempotency-Key]
```

Keep your distance from the "exactly-once" pitch: end-to-end exactly-once is expensive and often overstated by marketing; in engineering practice it is mostly **at-least-once + idempotent writes + replayability**.

Anti-patterns: unbounded `INSERT INTO`; using "current time" as the partition key so backfills land in "today"; rerunning after a delete with non-reproducible random UUIDs as primary keys.

## Worked example (numbers/scenarios)

**Scenario A: daily partition overwrite**

```sql
-- Pseudocode: clear the day's partition first, then write; or use INSERT OVERWRITE
DELETE FROM fact_orders WHERE dt = '{{ ds }}';
INSERT INTO fact_orders
SELECT ... FROM staging WHERE dt = '{{ ds }}';
```

Rerun the same `ds` 10 times and the row count still equals the source's truth for that day (assuming the source is stable).

**Scenario B: CDC MERGE**

Key on `order_id` with `updated_at` as the version: overwrite only when the source's update time is newer. Compare versions for out-of-order events, so an old update can't beat the newer state.

**Scenario C: vector index rebuild**

Document `doc_id=POL-32` changes: the pipeline deletes the old chunks by `doc_id` and writes the new chunks, instead of appending forever. Reruns won't leave retrieval hitting 5 stale copies of the policy.

**Numerical intuition**: a job fails and retries 2 times a day on average; without idempotency, with 1% duplicates added each run, after a month the gold table can swell by tens of percentage points, and AI citations start showing "multiple versions of the same clause".

| Write pattern | Idempotency friendliness | Applies to |
|----------|------------|------|
| Partition overwrite | High | Daily-batch facts |
| MERGE upsert | High | Dimensions / CDC |
| Blind append | Low | Only immutable events with dedup downstream |
| Delete-then-insert (no transaction) | Medium | Guard against the half-success window |

## Trade-offs interviewers ask about

1. **Partition overwrite vs MERGE**  
   - Overwrite is simple and makes backfills clear; rewriting large partitions is expensive.  
   - MERGE suits slowly changing data; design the match conditions and delete semantics (soft deletes) carefully.

2. **What do you pick as the idempotency key?**  
   - Prefer stable business keys; don't use "the pipeline run id" as the business primary key.  
   - When natural keys are unstable, introduce a surrogate key, but version the mapping table along with it.

3. **Does backfilling break idempotency?**  
   - With a correct design, a backfill is just "converging again from historical input".  
   - If the logic depends on "today's exchange rate" without snapshotting it, the backfill isn't reproducible — that's a determinism problem, entangled with idempotency.

4. **Exactly-once streaming?**  
   - Acknowledge checkpoints and idempotent sinks; in an interview, saying "end-to-end semantics require source + middleware + sink" is enough — no mysticism.

## How FDEs use this in the field

1. List every step with side effects: writing tables, calling APIs, sending messages, building indexes.  
2. For each step, note: the key, the rerun strategy, and how half-finished work gets cleaned up after failure.  
3. Before asking the scheduler to "retry automatically on failure", prove idempotency first; otherwise the retry is an incident amplifier.  
4. Backfill drill: rerun one historical partition and compare row counts and checksums.  
5. AI-related: prompt caches, eval set exports, and batch scoring jobs also need idempotency, to avoid double billing and double annotation.

This complements API idempotency in production systems: this note covers the data plane; for the API side, see the production track's idempotency note.

## Related notes in this knowledge base

- Same track: [02-Data quality and validation](./02-data-quality-and-validation.md), [06-CDC: change data capture](./06-cdc-change-data-capture.md), [10-Orchestration: DAG retries and backfills](./10-orchestration-dag-retry-backfill.md), [08-Batch vs streaming](./08-batch-vs-stream-processing.md)  
- Production: [04-Production systems design/04-Idempotency](../04-production-system-design/04-idempotency.md), [03-Retry with exponential backoff and jitter](../04-production-system-design/03-retry-exponential-backoff-and-jitter.md)  
- Foundations: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)

## Going deeper: determinism, watermarks, and side effects

### Idempotency vs determinism
Idempotency: repeated executions converge to the same state. Determinism: the same input always yields the same output. If a backfill reads "the current exchange rate" without snapshotting it, both break. Pipeline parameters should be explicit: `ds`, the exchange-rate table version, the model version.

### The high watermark
Record the largest offset/timestamp successfully processed. After a failure, resume from the watermark or redo by partition. The watermark may advance only after "the target is visible and validation passes", to avoid skipped numbers.

### External side-effect checklist (template)
1. Writing tables / writing indexes  
2. Calling payment or ticketing APIs  
3. Sending email / instant messages  
4. Triggering downstream DAGs  

For each item, note the idempotency key and the compensation method (undo, reconciliation, manual).

### Acceptance cases
- Run the same `ds` twice in a row; checksums match  
- Retry after an injected failure; no duplicate external side effects  
- State is still correct after out-of-order CDC events are applied  

### Recap
Automatic retry is a privilege, and the privilege rests on proof of idempotency. Without the proof, turn retries off.

## References and sources

- Original synthesis: bringing the at-least-once reality and warehouse write semantics into FDE pipeline design (this note).  
- This knowledge base's production-track concept note on idempotency (the API/agent-side counterpart).  
- For lakehouse MERGE / partition overwrite and the like, defer to the implementing platform's documentation.  
- Reminder: idempotency is not "the code runs"; it is "the acceptance cases rerun green".
