<!-- en-source: docs/05-能力补强/Snowflake与Databricks现场.md sha256:b9e7df664dd7de875becd26d93025025f527488519290e5e60bb4a3486a9cc56 -->
# Snowflake and Databricks essentials for the field

At data-platform customers (or Databricks-like employers), FDEs often have to deliver on a **lakehouse / cloud data warehouse**, not just call a Chat API. This note gives you hands-on depth: enough to hold a conversation with the data platform team and finish a pilot.

Related: [Data engineering foundations](./data-engineering-foundations-course.md), [Domain-specific data analysis assistant](../06-industry-cases/06-scoped-data-analysis-assistant.md), [SSO and permissions](./enterprise-sso-and-permission-model.md).

---

## 1. One diagram you need to be able to explain

```mermaid
flowchart LR
  Src[Business systems/files]
  Ingest[Ingestion and transformation]
  Store[Warehouse or Lakehouse]
  Gov[Governance and permissions]
  Serve[BI_AI_features]
  Src --> Ingest --> Store --> Gov --> Serve
```

| Layer | Snowflake terms | Databricks terms |
|----|----------------|-----------------|
| Storage/compute | Cloud data warehouse; virtual warehouses manage compute | Lakehouse; clusters / SQL Warehouse / Serverless |
| Table format | Native tables + external tables, etc. | Delta Lake, etc. |
| Governance | Roles, row access, masking | Unity Catalog, etc. |
| Jobs | Tasks / dynamic tables / partner ETL | Jobs / Workflows / dbt, etc. |
| AI | Cortex, etc. (products evolve fast) | Mosaic AI, etc. (products evolve fast) |

Product names change fast — **trust hands-on testing in the customer's tenant and the official docs**; this note teaches the stable concepts.

---

## 2. High-frequency field tasks for FDEs

| Task | What you deliver | Common pitfall |
|------|------------|--------|
| Discovery | A map of subject areas, metric-definition owners, refresh and quality traps | Believing "it's all in the warehouse" |
| Permissions | A minimal role for the AI; row/column-level can be inherited | An all-powerful service account |
| Performance and cost | Avoid full table scans; auto-suspend; queues | Demoed on the largest warehouse and forgot to shut it down |
| Preparing data for AI | Semantic layer / wide tables, PII handling, read-only replicas | Hitting arbitrary production tables directly |
| Implementation | Evals and logs written to queryable tables | Evals living only in a notebook |

---

## 3. Permission model intuition (applies to both)

| Question | Good habit |
|------|--------|
| What identity does the AI service use? | A least-privilege role; authorize by subject area |
| Do different users see different data? | Row-level policies / secure views; don't fake it at the application layer |
| Training / logging? | Be explicit about whether it's allowed; isolate in a sandbox database |
| Sharing externally? | Secure views + approval; never share the underlying tables directly |
| Development isolation? | Separate databases or schemas for Dev/Test/Prod |

Read together with the [SSO note](./enterprise-sso-and-permission-model.md): enforcement on the warehouse side + identity propagation on the application side.

---

## 4. Platform checklist for Text-to-SQL / analysis assistants

- [ ] Read-only role + table allowlist  
- [ ] Query timeouts and resource queues / warehouse sizing policy  
- [ ] An official metrics table or semantic layer exists and has an owner  
- [ ] Default `LIMIT`; no multi-statement queries  
- [ ] Cost attribution tags (user/team)  
- [ ] Audit: who ran which SQL  
- [ ] A golden question set (including error-prone metric definitions)  

Case study: [Domain-specific data analysis assistant](../06-industry-cases/06-scoped-data-analysis-assistant.md).

---

## 5. Cost and performance: what an FDE should be able to say

| Symptom | Likely cause | Action |
|------|----------|------|
| Bill spikes | Large warehouses always on, full scans, repeated refreshes | Auto-suspend, partition pruning, cache results |
| Slow queries | Missing partitions/clustering, data skew | Look at the query profile together with the platform team |
| The AI scans the raw layer every time | No Gold / semantic layer built | Prepare the data before wiring up the LLM |

**Demo discipline**: use a small warehouse / small cluster; shut it down when you're done; don't burn the customer's production quota on experiments.

---

## 6. Two-week self-study micro-path

| Day | Action | Acceptance |
|----|------|------|
| 1–2 | Quickstart: create databases and tables, run SQL, inspect permission objects | Can explain Roles/Catalogs |
| 3–4 | A small "daily sales" model + metric definition doc | Has a README |
| 5–6 | Read-only role; verify invisibility with a second user | Screenshot or test record |
| 7–8 | A scheduled job refreshes the wide table | Document clearly how failure alerts work |
| 9–10 | 20 business questions → golden SQL | Includes 3 error-prone definitions |
| 11–14 | Minimal NL→SQL demo + guardrails | Allowlist, LIMIT, read-only |

---

## 7. Good questions for customer meetings

1. Which table/domain holds the "single source of truth" for the data?  
2. What is the refresh SLA? What does the business do when data is late?  
3. How is row-level permission implemented today? Can the AI reuse it?  
4. Who signs off on metric definitions?  
5. How are Dev/Test/Prod isolated?  
6. Who pays the monthly compute bill, and how are alerts set up?  
7. Is using query logs to improve the AI allowed?  

---

## 8. Anti-patterns

- Giving the AI `ACCOUNTADMIN` / workspace admin  
- Text-to-SQL straight against the whole database with no semantic layer  
- Running exploratory full-table `SELECT *` on the production warehouse  
- Metric definitions living only in chat, not in docs / a metrics table  
- Syncing customer data to a personal account for experiments  

---

## 9. How to present this in an interview

Weak: "I've used Snowflake."

Strong: "On the warehouse I built a read-only semantic layer and 20 golden SQL queries for subject area X; the assistant was allowlist-only; cost was attributed by team; the row-level policy passed the pilot gate after a joint review with the platform team."

---

## 10. Do this right after reading

- [ ] Draw the "ingest → govern → serve" diagram for your target stack  
- [ ] List the minimum permissions the AI service account needs  
- [ ] Write 5 golden business questions (including 1 that should be refused)  

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| Snowflake documentation | https://docs.snowflake.com/ | Concept mapping |
| Databricks documentation | https://docs.databricks.com/ | Concept mapping |
| This note | — | Original expansion |
