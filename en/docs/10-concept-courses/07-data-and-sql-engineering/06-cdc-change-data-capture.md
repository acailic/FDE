<!-- en-source: docs/10-概念课程/07-数据与SQL工程/06-CDC变更数据捕获.md sha256:b17696687d002261927ce22070817c1f9cdda3617772312054c03a94840ba14e -->
# CDC: change data capture

One-sentence intuition: CDC doesn't rely on "scraping the whole table every night"; it continuously captures the source database's inserts/updates/deletes, so downstream stays close to the truth.

## Intuition

**CDC (change data capture)** reads row-level changes from the database transaction log (or an equivalent change stream) and publishes them as events or applies them to target tables. Compared with batch snapshots, CDC has lower latency and is gentler on the source (no repeated full-table scans).

Common forms:

| Form | Mechanism | Characteristics |
|------|------|------|
| Log-based CDC | Reads binlog / WAL / redo | Mainstream; needs privileges and log retention |
| Trigger-based | Source-table triggers write shadow tables | Invasive at the source; rare in new systems |
| Timestamp polling | `updated_at > ?` | Simple but misses soft deletes / clock issues |
| Query diffing | Periodic full comparison | Heavy; use as supplementary validation |

```mermaid
flowchart LR
  DB[(source DB)] --> Log[transaction log]
  Log --> C[CDC Connector]
  C --> T[Topic / change table]
  T --> M[MERGE into warehouse]
  M --> S[Silver truth]
```

The key semantic questions:

1. **Ordering**: changes to the same primary key must be applied in transaction order.  
2. **Deletes**: hard deletes need tombstones; soft deletes need an agreed-upon field.  
3. **Schema changes**: how the pipeline evolves when columns are added or types change.  
4. **Initial snapshot**: before CDC starts "from now", you usually need one consistent snapshot.  
5. **Exactly-once**: in practice usually at-least-once plus a downstream idempotent MERGE.  

## Worked example (numbers/scenarios)

**Scenario A: orders into the lakehouse near-real-time**

- The connector reads the MySQL binlog → Kafka topic `orders.cdc`  
- Downstream MERGEs into `orders_silver` every 1–5 minutes  
- An AI "order status assistant" reads Silver with a freshness SLA of 15 minutes  

**Scenario B: missed deletes causing "ghost inventory"**

The source hard-deleted a SKU, but if CDC handles only upserts and not deletes, the target still shows it in stock. Fix: enable delete events and, at MERGE time, `WHEN MATCHED AND deleted THEN DELETE` or set an `is_deleted` flag.

**Scenario C: backfills and stream outages**

The log is retained for 3 days and the pipeline was down for 5 → the log can't catch up; you need a fresh snapshot + offset reset. This must be written down explicitly in the runbook.

| Metric | Example |
|------|-----|
| Capture latency | Source commit → event visible < 30s |
| Apply latency | Event → visible in Silver < 10min |
| Miss window | Log retention ≥ 7 days (set by risk) |

**A feel for the numbers**: for a 500-million-row table with a daily change rate of 2%, CDC traffic is far smaller than a daily full copy; but during peak promotions, change storms need backpressure and a scaling plan for downstream.

## Trade-offs interviewers ask about

1. **CDC vs daily batch snapshots**  
   - Near-real-time needed and source pressure to be reduced → CDC.  
   - Source can't enable its log, changes are rare, or compliance forbids replication → snapshot / controlled export.

2. **Push to Kafka then into the warehouse vs loading straight into the warehouse**  
   - Kafka helps with multiple consumers and replay; it adds one more operational hop.  
   - Loading straight into the warehouse is simpler and sufficient when the consumption pattern is single.

3. **Why is timestamp polling dangerous?**  
   - Clock rollbacks, missing `updated_at`, invisible hard deletes, and batch updates sharing one timestamp being misread.

4. **How does it differ from event sourcing?**  
   - CDC "exports changes from an existing database"; event sourcing means "the business writes events first". Don't conflate the two.

## How FDEs use this in the field

1. On day one, ask: the source database type, whether you can read its log, the retention period, and whether replicas are allowed.  
2. Name the primary keys and the soft-delete strategy; tables without a primary key don't suit naive CDC.  
3. Define the freshness SLA for the AI's data, and work backwards to the CDC and MERGE frequency.  
4. Drill: rebuilding after the pipeline is down past the retention period; a schema change that adds a column.  
5. Security: CDC streams often contain PII — design encryption, ACLs, downstream masking, and residency together.

Talking point: "Near-real-time isn't magic; it's the engineering combination of log privileges, retention periods, and idempotent MERGEs."

## Related notes in this knowledge base

- Same track: [03-Idempotent data pipelines](./03-idempotent-data-pipeline.md), [08-Batch vs streaming](./08-batch-vs-stream-processing.md), [07-Lakehouse Delta and the medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md), [02-Data quality and validation](./02-data-quality-and-validation.md)  
- Production: [04-Production systems design/15-Message queues and PubSub](../04-production-system-design/15-message-queues-and-pubsub.md)  
- Security: [08-AI security, privacy and governance/02-PII handling and masking](../08-ai-security-privacy-and-governance/02-pii-handling-and-masking.md)  
- Foundations: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)

## Going deeper: consistency windows and the runbook

### The seam between snapshot and incremental
The initial snapshot and the CDC start point must be seamless or reconcilable. Common practice: align the snapshot's transaction point with a binlog position; after go-live, run dual-track comparison for a while.

### Schema evolution playbook
Adding columns with defaults, changing types, changing primary keys — rehearse in advance. Write into the runbook which breaks first: the downstream MERGE or the type system.

### The four monitoring essentials
1. Source log lag  
2. Connector errors and retries  
3. Consumer lag  
4. Sampling reconciliation differences between Silver and the source  

### Security
A CDC stream is a potential full copy of the data. Encryption, topic ACLs, masked projections, and residency regions deserve the same seriousness as the source database itself.

### Recap
CDC's hard parts are delete semantics, positions, and schema — not "whether you can configure the connector".

## Quick checklist and a one-week rollout

### The 60-second onboarding self-check
- Are the success criteria measurable and alertable?
- On failure, can you block downstream or degrade instead of failing silently?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls shipped in the same iteration as the feature, not as go-live stickers?

### A suggested one-week rhythm
| Day | Action |
|----|------|
| D1 | Map the current state and the blast radius; name the systems of record / identities / boundaries |
| D2 | Set minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Implement the minimal control or pipeline slice |
| D4 | Validate with production-scale / red-team samples |
| D5 | Write the runbook, the customer communication points, and the residual risks |

### The 60-second interview version
First state the problem's business blast radius, then 2–3 key controls with observable evidence, and finally give the rollback/gate. FDE points come from being operable, not from stacking jargon.

### Common anti-patterns (repeated for emphasis)
- Only a happy-path demo, no negative tests  
- Retries/automation amplifying the incident (missing idempotency or a kill switch)  
- Treating prompts/documentation as the only enforcement point  
- Metrics that can't be computed or that nobody looks at  
- Cost, quality, and security telling three mutually contradictory stories  

### The handoff line to upstream and downstream
"The exit of this concept page is a gate you can write into an SOW and an operations note someone can be on call with; the next note continues filling in adjacent capabilities."

## References and sources

- Original synthesis: a CDC decision framework for lakehouses and AI freshness SLAs (this note).  
- General principles of transaction-log-based CDC (for specific connectors, defer to Debezium/vendor documentation).  
- This knowledge base's notes on message queues and idempotency (a comparison of delivery semantics).  
- Reminder: a "CDC" without delete semantics and a snapshot strategy is only half a solution.
