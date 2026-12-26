<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/05-特征商店Feature-Stores.md sha256:af8fc9f5f0b688027ff209331a051b34e8a41e0d2be460d4fef905ff0e9cc32d -->
# Feature stores

One-line intuition: a feature store makes "the numbers used at training time" and "the numbers used in live inference" come from the same definitions and services — the dedicated cure for training-serving skew and reinvented wheels.

## Intuition

A **feature** is a reusable model-input signal: user activity over the last 7 days, a device risk score, side statistics around document embeddings, and so on.  
A **feature store** provides:

1. **Registration and documentation**: name, type, owner, semantics;  
2. **Offline store**: the big historical table, for point-in-time-correct joins at training time;  
3. **Online store**: low-latency key-value access for inference;  
4. **Materialization and monitoring**: job scheduling, freshness, distributions.

The core difficulty is the **point-in-time join**: a training sample at time T may only use features from ≤T; otherwise "future leakage" inflates offline metrics and collapses at launch.

```mermaid
flowchart LR
  A[Raw events] --> B[Feature definitions/transforms]
  B --> C[Offline store]
  B --> D[Online store]
  C --> E[Point-in-time training join]
  D --> F[Online inference]
  E --> G[Model]
  F --> G
```

In LLM/RAG projects, not every team ships a "classic feature store", but the **same idea** still applies:

- User profiles/permission attributes served centrally;  
- Document metadata and ACL views on the retrieval side;  
- Cached "precomputed context snippets".

Don't force in Feast for a résumé keyword; build it for "shared across models, leakage-proof, less skew".

## Worked example (numbers/scenarios)

**Scenario A: two anti-fraud models sharing features**

| Feature | Offline use | Online SLA | Shared by |
|------|----------|----------|--------|
| `acct_txn_7d_sum` | daily batch training | P99 <20ms | fraud + limits |
| `device_risk_score` | streaming updates | P99 <10ms | login + payments |
| `geo_mismatch_24h` | windowed aggregation | P99 <15ms | three models |

Without a store, two teams each write their own SQL, the definitions differ by a one-day window, and live serving uses real-time for one and T+1 for the other — the AUCs won't line up.

**Scenario B: a point-in-time leakage incident**

Training joins "current-month delinquency labels" with "end-of-month aggregate features for the same month"; offline recall looks beautiful; live serving only has intraday features. The fix: every aggregation carries an `as_of` time-travel query, and CI spot-checks "feature time ≤ sample time".

**Scenario C: LLM-assisted decisions**

Don't stuff the whole store into the prompt; the feature service returns `customer_tier`, `open_cases`, `last_policy_version`. The prompt consumes only **governed fields**, and logs carry `feature_vector_version`.

## Trade-offs interviewers ask about

1. **Adopting a feature store vs first regularizing a few "golden feature tables"**  
   - Small team, few models: well-governed tables + contract tests are often enough; platformize when teams/models multiply.

2. **Streaming features vs batch features**  
   - Streaming is fresh, expensive, complex; batch is simple and drifts. Choose by the business's freshness SLO, not by showing off.

3. **Features stored in the store vs computed on the fly at inference**  
   - Heavy computation, high reuse → materialize; lightweight, strongly consistent, must read the source → compute online (mind timeout fallbacks).

4. **Do embeddings count as features?**  
   - Yes, and they are extremely version-sensitive; bind them to model/index versions (see the drift note in the retrieval track).

## How FDEs use this in the field

- **Diagnosis**: if offline is great and live is bad, check feature time travel and missing-value defaults first.  
- **Minimum viable**: one feature catalog (a spreadsheet is fine) + the same transformation code path for offline and online.  
- **Ownership**: every feature has an owner; retirement goes through deprecation, and silently changing semantics is forbidden.  
- **With the data platform**: for partitioning and cost when integrating with BigQuery/warehouse tables, see [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md) and [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md).  
- **Permissions**: online features can contain PII — treat them with the same seriousness as retrieval ACLs.

## Related notes in this knowledge base

- Same track: [01-Data drift and concept drift](./01-data-drift-and-concept-drift.md), [04-Model monitoring](./04-model-monitoring.md)  
- Retrieval: [Permission-aware RAG](../02-retrieval-and-agents/18-permission-aware-rag.md), [Embedding versions and drift](../02-retrieval-and-agents/24-embedding-versions-and-drift.md)  
- In production: [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

## Recap

The essence of a feature store is the **productization of features**: discoverable, point-in-time-correct, online, monitored. FDEs use the idea to eliminate skew; platform choice serves the scale of collaboration. The next note focuses on versioning and migration when vendor models change generations.


## Going deeper: the minimal substitute when there is no platform

1. **A feature catalog table** (name, SQL/code path, owner, SLA, PII level);  
2. **One transformation library**, imported by both the training job and online serving;  
3. **Contract tests**: simulated online requests vs offline rows, key feature difference = 0;  
4. **Freshness monitoring**: alert on `feature_as_of` lag.

Wait until more than 3 models collaborate and duplicated features pile up, then evaluate Feast/cloud-vendor stores.

### Field checklist
- [ ] The point-in-time join has a unit test or a spot check
- [ ] Online defaults match training and are documented
- [ ] Feature semantic changes go through version numbers, never silent edits
- [ ] PII features have access auditing
- [ ] Embedding-type features are bound to model/index versions

### Common misconceptions
Adopting a heavy platform just to "have a feature store"; one set of SQL online and a different notebook offline; setting the real-time feature SLA to "as fast as possible", so it can't be measured.


## Boundary with RAG/agents

A feature store does not replace the document index: unstructured knowledge still goes through retrieval; structured, low-latency, strongly consistent user/account attributes go through the feature service. Before a tool call, an agent can also pull a "decision feature package", reducing how often the model has to guess state from the conversation.

### A one-week implementation (no platform)
| Day | Action |
|----|------|
| D1 | List the 10–20 fields the models actually use |
| D2 | Consolidate into a single transformation module |
| D3 | Point-in-time join spot-check script |
| D4 | Stamp feature_version on the online path |
| D5 | Missing rates into monitoring |

## References and sources

- Original synthesis: point-in-time correctness, training-serving consistency, and the "governed fields" usage on the LLM side.  
- Feature store industry common knowledge (Feast/Tecton and similar product shapes as conceptual references).  
- Classic pitfalls of data leakage and time-travel joins (ML engineering consensus).  
- This knowledge base's data engineering notes and productionization checklist.
