<!-- en-source: docs/10-概念课程/07-数据与SQL工程/02-数据质量与校验.md sha256:e373d73994d377a94eb8ab5e04eecc9f36dd10ea2e5939df674fcbfea5d9f87a -->
# Data quality and validation

One-sentence intuition: bad data fed into AI only becomes "confident wrong answers" — quality rules should act like circuit breakers, catching it before the CEO sees it.

## Intuition

**Data quality** is not the feeling that "the table looks clean"; it is a set of measurable properties. Six dimensions are common in FDE field work:

| Dimension | Meaning | Typical signals |
|------|------|----------|
| Completeness | Are the expected fields/rows there | A sudden spike in null rates, a collapse in row counts |
| Uniqueness | Are primary/business keys unique | Duplicate rates, conflicting keys |
| Accuracy | Does it match reality and the authoritative source | Reconciliation failures against the SoR |
| Consistency | Do tables/systems agree on definitions | Amounts that don't reconcile across the two sides |
| Timeliness | Does it arrive within the SLA | Freshness delays |
| Validity | Does it fall within the legal domain | Enums, ranges, regexes |

**Validation** turns rules into a product: run assertions at key pipeline nodes, and on failure alert, quarantine the bad batch, or block downstream. Rules should be layered:

1. **Schema level**: types, non-null, primary keys  
2. **Statistical level**: distribution drift, row count vs yesterday ±X%  
3. **Business level**: order amount ≥ 0, a closed order must have a close time  
4. **Cross-table level**: fact-table foreign keys must exist in dimensions  

```mermaid
flowchart TD
  S[source systems] --> B[Bronze landing]
  B --> V1[structure + volume checks]
  V1 -->|pass| Si[Silver cleansing]
  V1 -->|fail| Q[quarantine queue + alerting]
  Si --> V2[business + reconciliation checks]
  V2 -->|pass| G[Gold / AI views]
  V2 -->|fail| Q
```

Principle: **before the CEO sees bad numbers, you should already have an alert.** Hooking an AI assistant to unvalidated Bronze turns hallucination into an API.

## Worked example (numbers/scenarios)

**Scenario A: freshness of a support RAG knowledge base**

| Rule | Threshold | Action |
|------|------|------|
| Policy PDF `updated_at` differs from index `indexed_at` by > 24h | Hourly | Alert the retrieval owner |
| Chunk count down > 30% vs yesterday | Daily | Block the rebuild release |
| Null rate of permission labels > 0 | Every ingestion | Refuse the load |

**Scenario B: daily batch for the orders Silver table**

Suppose yesterday had 1.2 million orders and today only 400,000, with no promotion to explain it:

1. The volume rule fires as "suspicious"  
2. The job is tagged `data_quality=suspect`, and the Gold dashboard shows a yellow banner "data may be incomplete"  
3. Don't silently train the weekly-report agent on partial data  

**Scenario C: amount reconciliation**

Daily GMV differs by > 0.5% between the ERP and the warehouse → open the reconciliation report and break the difference down by store. The FDE isn't responsible for fixing the ERP, but must be able to point out "who is the system of record, and which pipeline segment diverges".

**Example metrics**:

```text
null_rate(customer_email) P95 < 2%
duplicate_pk_rate = 0
freshness_hours(orders_silver) < 4
```

Write the thresholds as monitoring, not as a verbal question at the weekly meeting.

## Trade-offs interviewers ask about

1. **Blocking vs alert-only**  
   - Money, compliance, and customer-facing committed metrics: lean toward blocking or degraded display.

2. **How many rules are enough?**  
   - In week one, 5–10 high-leverage rules beat 200 assertions nobody maintains.  
   - Rules need an owner; an ownerless rule is as good as none.

3. **Fixing at the source system vs in the pipeline**  
   - If the root cause is at the source, push for a fix there; the pipeline can apply a temporary fix, but it must be logged as "tech debt + expiry date".  
   - Permanently "guess-filling" inside the ETL poisons the AI.

4. **Relation to model evaluation**  
   - Poor data quality shows up as "the model got dumber". First determine whether it is a data regression or a prompt/model regression.

| Trade-off | Lean fast | Lean safe |
|------|------|------|
| Check depth | Primary key + row counts | + reconciliation + drift |
| Failure strategy | Log | Quarantine + block Gold |
| Tooling | SQL assertion scripts | Platform DQ + event bus |

## How FDEs use this in the field

Onboarding checklist:

1. Map out source → Bronze → Silver → Gold → AI consumption points  
2. Name the **system of record** and the owner for each key table  
3. Sample profiling: nulls, duplicates, timestamp monotonicity, illegal enum values  
4. Set the minimal circuit breaker: freshness, volume, primary-key uniqueness  
5. Agree with the business on what "yellow/red banner" means (can it be shown to executives)  

Extra requirements for AI projects: datasets entering prompts or the index must carry a quality-gate version number; the eval set itself must also be protected against contamination (conflicting annotations, stale policies).

Talking point: "When accuracy drops, look at the data circuit breaker first, then the model."

## Related notes in this knowledge base

- Same track: [03-Idempotent data pipelines](./03-idempotent-data-pipeline.md), [04-ETL vs ELT](./04-etl-vs-elt.md), [07-Lakehouse Delta and the medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md), [10-Orchestration: DAG retries and backfills](./10-orchestration-dag-retry-backfill.md)  
- Foundations: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Evaluation: [03-Evaluation and ML basics/06-Golden datasets and eval sets](../03-evaluation-and-ml-fundamentals/06-golden-set-and-eval-set.md), [09-Evaluating RAG systems](../03-evaluation-and-ml-fundamentals/09-evaluating-rag-systems.md)  
- Production: [04-Production systems design/06-Observability for AI systems](../04-production-system-design/06-ai-system-observability.md)

## Going deeper: quality gates and the AI consumption contract

### Rules as contracts
Write quality rules as contracts shared with downstream consumers: field meanings, allowed nulls, legal enums, freshness SLAs. If the AI team keeps a separate set of "we know it in our heads" assumptions, the eval set will drift from production.

### Statistical drift is not just an ML topic
Sudden changes in row counts, null rates, and category distributions often announce "upstream changed its export logic" earlier than any model weight update. Put these curves on the same weekly review as the model metrics.

### Bad-batch isolation patterns
| Pattern | How it works |
|------|------|
| Quarantine zone | Write to a `quarantine` schema, not into Silver |
| Shadow Gold | Compute the results but don't switch the external view |
| Degraded display | Banner the dashboard yellow; the agent declines with "data is stale" |

### How it meshes with idempotency and orchestration
A quality failure should fail the orchestration or route to a branch, not "alert and keep succeeding". Otherwise retries and backfills will cement the bad logic in place.

### Recap
Quality is a circuit breaker, not post-hoc report polish. Start with 5 high-leverage rules and a clear owner before talking about a platformized DQ center.

## References and sources

- Original synthesis: mapping the classic data quality dimensions onto FDE/AI delivery circuit breakers (this note).  
- This knowledge base: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md).  
- Common industry practice: Great Expectations / dbt tests / warehouse constraints, among others (the concepts are universal; pick tools by the customer's stack).  
- Reminder: quality rules need change management just like metric definitions do, to avoid "rules quietly changing and reports quietly drifting".
