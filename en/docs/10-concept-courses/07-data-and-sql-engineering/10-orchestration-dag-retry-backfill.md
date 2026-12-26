<!-- en-source: docs/10-概念课程/07-数据与SQL工程/10-编排DAG重试回填.md sha256:6e8651b113ec6c17e4e5eae0f5459e06f8559ad7dae2b548f4846f36f8239856 -->
# Orchestration: DAGs, retries, and backfills

One-line intuition: orchestration gathers "a pile of jobs" into a DAG you can depend on, retry, and backfill — without it, a data platform is just cron scripts gambling on luck.

## Intuition

**Orchestration** decides when tasks run, what they depend on, what happens on failure, and how history gets recomputed. The common abstraction is the **DAG (directed acyclic graph)**: nodes are tasks/assets, edges are dependencies.

Core capabilities:

| Capability | Meaning |
|------|------|
| Scheduling | cron / event triggers / sensors waiting for a condition |
| Dependencies | Downstream runs only after upstream succeeds; cross-DAG dataset dependencies |
| Retries | Transient failures rerun automatically (requires idempotency) |
| Alerting | Failures, timeouts, SLA breaches |
| Backfill | Bulk reruns for historical logical dates |
| Lineage | Who produced this table |

```mermaid
flowchart TD
  A[Extract] --> B[Bronze validation]
  B --> C[Silver transform]
  C --> D[Quality gate]
  D --> E[Gold]
  D --> F[Vector index]
```

Tools are only carriers (Airflow, Dagster, Prefect, cloud-native schedulers, etc.). The FDE watches the semantics: the logical date `ds`, the execution time `run_id`, the data interval — don't conflate "ran today" with "is about which day's data".

## Worked example (numbers/scenarios)

**Scenario A: a failed quality gate blocks the pipeline**

Silver's null rate crosses the threshold → the task fails → Gold and the index don't update → the dashboard shows yesterday's numbers with a yellow banner. Safer than silently writing bad Gold.

**Scenario B: retries amplify an incident**

A non-idempotent "send the daily digest email" task fails and retries 5 times → customers receive 5 copies. Fix: an idempotency key for side-effect tasks + a retry policy that distinguishes "retryable/not retryable".

**Scenario C: backfilling three weeks**

A definition change: the last 21 days must be recomputed. Run the backfill window at parallelism=4, avoiding business peaks; run reconciliation after the backfill. Note: backfills can hammer the source API or warehouse slots — rate-limit them.

| Parameter | Suggested starting point |
|------|----------|
| Transient-error retries | 3 attempts, exponential backoff |
| SLA | Daily numbers ready before 08:00 |
| Backfill parallelism | Start at 2–4, watch the slots |
| Timeouts | 2× the historical P95 |

## Trade-offs interviewers ask about

1. **Time-based vs data-aware scheduling**  
   - Clock-only: simple, but a late upstream means empty runs.  
   - Wait for partition readiness: steady, but the sensors must be reliable.

2. **One fat DAG vs many small DAGs**  
   - Fat: everything visible at once, easily becomes a monolith.  
   - Small: clear, but cross-graph dependencies and permissions need design.

3. **Business logic inside the orchestrator?**  
   - Thin orchestration, thick transformation (SQL/Spark jobs). Orchestration only wires things up and sets policy.

4. **Auto-backfill after failure?**  
   - Careful; alert and get human confirmation first, especially for gold and outbound pushes.

## How FDEs use this in the field

1. Draw the DAG of the AI-critical paths: sources → usable views/indexes.  
2. Tag every external side effect with whether it may auto-retry.  
3. Write the backfill manual: who is authorized, how to rate-limit, how to verify.  
4. Wire freshness SLAs into orchestration alerts, not just a pinned chat message.  
5. Even a POC needs at least "visible failure" — manually running notebooks is not orchestration.

Pitch line: "Orchestration's value is predictable failure and replayable history, not a pretty cron canvas."

## Related notes in this knowledge base

- Same track: [03-idempotent data pipelines](./03-idempotent-data-pipeline.md), [02-data quality and validation](./02-data-quality-and-validation.md), [08-batch vs stream processing](./08-batch-vs-stream-processing.md), [04-ETL-vs-ELT](./04-etl-vs-elt.md)  
- Production: [04-production system design/03-retry exponential backoff and jitter](../04-production-system-design/03-retry-exponential-backoff-and-jitter.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)

## Going deeper: SLAs, sensors, and change

### The logical date is a first-class citizen
Every task log prints `ds`/`data_interval`. When a customer complains the numbers are wrong, first confirm which day's logic actually ran.

### Sensor reliability
File-arrival sensor false positives/negatives both create empty runs or false waits. Add a secondary "source row count > 0" check when needed.

### Change windows
A definition change = code change + backfill + communication. Forbid "changing the SQL without backfilling" and then claiming history stays comparable.

### Permissions
Who can trigger production backfills? Keep it separate from warehouse write permissions to prevent accidentally flushing gold tables.

### Recap
Orchestration's product is "a schedule you can trust"; retries and backfill are loaded weapons — idempotency and permissions are the safety manual.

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

- Original synthesis: minimal practice of DAGs/retries/backfill in FDE data and AI preparation (this note).  
- The dataset/dependency concepts in mainstream orchestrator documentation (choose by the customer's stack).  
- The idempotency and retry notes in this knowledge base.  
- Reminder: automatic retries without idempotency are an incident generator.
