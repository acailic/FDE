<!-- en-source: docs/06-行业案例/06-限域数据分析助手.md sha256:3873724dae039bbe4f585d3d6fc711001852c379282abd78eb015a4fc6b87829 -->
# Case: scoped data analysis assistant (Text-to-SQL)

> Status: publishable  
> Type: synthetic teaching case  
> Main pattern: subject-area semantic layer + read-only SQL tool + mandatory explanation and permissions  

## 1. Background

- **Organization**: retail/internet; business stakeholders want to "query data in natural language"  
- **Pain points**: waiting in line for analysts; self-service BI is expensive to learn; inconsistent metric definitions  
- **Risk**: wrong SQL → wrong business decisions; permission breaches; full table scans overwhelming the warehouse  

## 2. Discover

- **Users**: operations/category managers; the data platform team owns governance and cost  
- **Metrics**: share of self-service data pulls, number of metric-definition disputes, query error rate, warehouse cost  
- **Constraints**: row-level/column-level permissions; PII columns; only the read replica may be queried; some metrics have official definitions  
- **Problem statement**: within a **governed subject area**, business users get explainable data results in natural language, with the SQL and metric-definition notes attached, reducing dependence on analysts for simple queries  
- **Non-goals**: opening any database and any table; automatic writes; exporting full customer details without approval  
- **Hard points**: semantics that map to correct SQL; official metric definitions; governance of permissions and cost  

## 3. Design

- **Main pattern**: a metrics layer + table/column descriptions → LLM generates SQL → **static analysis / interpreter validation** → read-only execution → results + SQL + metric definitions displayed  
- **Guardrails**: a table allowlist; LIMIT by default; multi-statement queries forbidden; kill queries at timeout; cost estimation  
- **Pilot**: the "sales daily report" subject (5–10 tables) × one business team × 6 weeks  
- **Eval**: 80 golden-set questions (including error-prone metric definitions); execution accuracy; unauthorized-request refusal rate; P95 latency  

## 4. Deploy

- **Entry point**: internal web; coexists with existing BI  
- **HITL**: exports of >N rows or containing quasi-identifiers require approval  
- **Observability**: failed SQL, blocked queries, and high-cost queries attributed to users/teams  
- **Training**: stress "the official metric-definition docs are authoritative; if in doubt, find the metric owner"  

## 5. Review

- **Results**: self-service rate for simple data pulls rose; complex attribution still needs analysts; after one metric-definition error was fixed in the semantic layer, its recurrence rate fell  
- **Lessons**: pure Text-to-SQL without a semantic layer destroys trust; governance first, intelligence second  
- **Reusable**: subject-area allowlists, SQL validation, metric-definition binding, cost circuit breakers  
- **Next steps**: a second subject area; metric version management  

## 6. Action checklist

- [ ] Build the semantic layer/metric dictionary before wiring in the LLM  
- [ ] Read replica + table allowlist  
- [ ] Golden set includes "error-prone metric definition" questions  
- [ ] Default LIMIT and timeouts  
- [ ] Show the SQL and the metric-definition link together on the results page  

---

## 7. Request lifecycle

```text
natural language
  → intent/subject-area routing (reject if outside the area)
  → semantic layer picks metrics and dimensions
  → LLM generates SQL
  → static analysis (table allowlist, no multi-statements, LIMIT)
  → cost/row-count estimation
  → execute on the read replica
  → return: table + SQL + metric-definition link + cache hint
```

---

## 8. Guardrail checklist

- [ ] Table allowlist and column-level masking (PII)  
- [ ] Default `LIMIT`; unrestricted `SELECT *` forbidden (per policy)  
- [ ] Timeouts and concurrency quotas per team  
- [ ] Reject multi-statements, write statements, `INTO OUTFILE`, and the like  
- [ ] Approval for large exports  
- [ ] Attribution alerts for high-cost queries  

---

## 9. Common objections

| Objection | Answer |
|------|------|
| "Connect the entire data warehouse" | One subject area first; expanding the scope = expanding the governance |
| "Don't show the SQL — it will scare the business" | It can be collapsed by default but must be expandable; trust comes from explainability |
| "Let the model figure out the metric definitions on its own" | Official metric dictionary; disputes go to the owner |

---

## 10. Interview narration (90 seconds)

"Text-to-SQL means governance before intelligence: semantic layer, read replica, table allowlist, SQL validation, and cost circuit breakers. Results come with the SQL and the metric definitions. Self-service rose for simple pulls; complex attribution still belongs to analysts. Pure generation without a semantic layer destroys trust."

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md) | — | Tools vs agents |
| [Snowflake/Databricks in the field](../05-skill-building/snowflake-and-databricks-in-the-field.md) | — | Warehouse-side practice |
| This article | — | Original synthetic case |
