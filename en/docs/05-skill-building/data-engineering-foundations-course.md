<!-- en-source: docs/05-能力补强/数据工程基石课程.md sha256:328ddfd84560be0db5a46f4c998b699684b713346d315db9824d1c53d9f7fa7d -->
# Data engineering foundations course

> Compiled and expanded from Awesome Forward Deployment Engineering.  
> FDE work often starts with a "data audit": if you can't untangle the customer's twenty years of dirty schemas, you can't build AI on top of them.

Related: [Snowflake/Databricks in the field](./snowflake-and-databricks-in-the-field.md), [GCP cloud architecture](./gcp-cloud-architecture-and-infrastructure.md), [Domain-specific data analysis assistant](../06-industry-cases/06-scoped-data-analysis-assistant.md).

---

## 1. Why this is the foundation

Field work rarely starts from a "perfect data lake". What you face is:

- Broken or inconsistent schemas  
- Shadow Excel files / personal Access databases  
- Tables with no primary key and no update timestamp  
- Promises that "the data will be ready in two weeks"  

**If you can't build a trustworthy baseline in week one**, every RAG/agent built on top later is a castle on sand.

---

## 2. Skills you must master

### 2.1 Advanced SQL and query tuning

More than just `JOIN`:

| Skill | Field use |
|------|----------|
| Window functions | "Latest row per user", rankings, rolling stats |
| Recursive CTEs | Org trees, billing hierarchies |
| `EXPLAIN` / query profiling | Why it scanned 10TB, whether to add partitions or rewrite the query |
| Partitioning/clustering intuition | Controlling cost and latency (varies by warehouse) |

**Exercise**: take a public dataset, write "most recent order amount per customer", and compare the slow and fast ways to write it.

### 2.2 Data modeling for the real world

- **Star schema**: fact tables + dimensions; analytics-friendly  
- **One big table (OBT)**: simple to consume; expensive to refresh and keep consistent  
- Be explicit about the **system of record** so you don't build on stale copies  
- When preparing data for AI: prefer subject areas that are "narrow and true" over an "everything-bucket lake"  

### 2.3 Medallion (bronze/silver/gold)

| Layer | Meaning | FDE checkpoint |
|----|------|------------|
| **Bronze** | Raw landing, immutable where possible | Can you trace back to the source file/batch |
| **Silver** | The cleaned, joined layer of record | Primary keys, dedup, clocks, quality rules |
| **Gold** | Business-ready aggregates | Who owns each metric definition |

AI retrieval usually plugs into controlled views over Silver/Gold, not straight into the Bronze junkyard.

### 2.4 Distributed computing intuition

- Spark/Ray partitions and shuffles  
- **Data skew**: hot keys blowing up jobs  
- **OOM**: your laptop can't run the customer's full volume — switch to sampling, push compute into the warehouse, or restructure the job  

You don't need to write large-scale jobs every day, but you must be able to **follow the platform team's diagnosis and fix the design together with them**.

### 2.5 Data quality and observability

Build circuit breakers for your data:

- Freshness: arriving later than the SLA → alert; mark dashboards "data stale"  
- Completeness: null rate spikes → block downstream Gold  
- Volume: row counts collapse → the upstream may be down  

Principle: **you should get the alert before the CEO sees bad numbers.**

---

## 3. Suggested actions for your first week in the field

1. Map the data sources: systems, refresh cadence, owners, quality traps  
2. Profile a sample: nulls, primary keys, timestamps, duplicate rates  
3. Name the systems of record vs the shadow IT  
4. Define the minimal Bronze→Silver path (one subject area)  
5. Write down "data won't be ready for two weeks"-type risks and escalate them  

For template ideas see [Site survey](../08-toolbox-and-checklists/site-survey-and-scope-document.md).

---

## 4. Data readiness checks for AI projects

- [ ] Subject-area table allowlist and metric definition docs  
- [ ] Whether row/column-level permissions can be enforced in the warehouse or views  
- [ ] Whether PII columns are identified and the masking policy is clear  
- [ ] Whether non-production samples exist for safe development  
- [ ] The AI-side degradation strategy when a refresh fails  

---

## 5. Two-week self-study micro-path (if you know SQL)

| Day | Action |
|----|------|
| 1–2 | Window functions deep dive + 5 business problems |
| 3–4 | A profiling report on a dirty CSV (nulls/duplicates/types) |
| 5–6 | Design a star schema or OBT for some business, and write down the trade-offs |
| 7–8 | Run a small Bronze→Silver sample locally with DuckDB |
| 9–10 | Write 3 data quality rules as pseudocode/SQL |
| 11–14 | Following the [domain-specific data analysis assistant](../06-industry-cases/06-scoped-data-analysis-assistant.md) approach, list golden questions |

---

## 6. Recommended resources

| Resource | Link | Use |
|------|------|------|
| Select Star SQL | https://selectstarsql.com/ | Interactive SQL |
| DDIA | https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/ | How data systems work underneath |
| dbt Fundamentals | https://courses.getdbt.com/courses/fundamentals | Analytics engineering |
| DuckDB Docs | https://duckdb.org/docs/ | Fast local analysis |

---

## 7. Do this right after reading

- [ ] For one business you know well, write down who the SoR is  
- [ ] Write 3 data quality rules you would monitor  
- [ ] Use EXPLAIN (or the warehouse equivalent) on a slow query once  

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| Awesome FDE — Phase 1 Data Engineering | Compiled notes | Chinese expansion |
| Resources in the table above | — | Further reading |
