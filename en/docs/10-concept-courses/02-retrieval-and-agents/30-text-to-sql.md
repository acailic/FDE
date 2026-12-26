<!-- en-source: docs/10-概念课程/02-检索与Agent/30-Text-to-SQL.md sha256:9dad9ea4d9d657be51d899e1489f8c5e3a49c6ae1f6d02aeddbd1914a312e4f2 -->
# 30 · Text-to-SQL

## One-sentence intuition

**Ask for data in natural language, but the database only ever sees controlled SQL** — the model drafts the query, the gateway executes it safely.

---

## Intuition

Text-to-SQL compiles a user question into SQL. High value, and high risk: a single hallucinated join can grind a table to a halt or leak data. The enterprise-grade approach is 'compiler + sandbox', not 'model wired straight to the production database'.

Security control checklist:

| Control | Approach |
|------|------|
| Account | Read-only, row-level permissions, restricted databases and tables |
| Table allowlist | Expose only the tables/views the semantic layer allows |
| Semantic layer | Metric definitions predefined, less ad-hoc SQL |
| Static analysis | Forbid DROP/UPDATE/large-table exports, cap join depth |
| Execution | Timeout, row-count cap, queueing |
| Audit | Log question, SQL, user, and duration for every query |
| Confirmation | HITL for expensive queries |

```mermaid
flowchart LR
  Q[Natural language] --> Schema[relevant schema retrieval]
  Schema --> Gen[generate SQL]
  Gen --> Check[validate/rewrite]
  Check --> Run[read-only execution]
  Run --> NL[explain the result]
```

Accuracy depends on: the quality of table and column comments, example Q&A pairs, metric definitions, and whether multi-step clarification is allowed.

---

## Worked example

**Question**: 'Last month's GMV for paid orders in the East China region?'  
**Good SQL**: carries date boundaries, a region code, and the payment-status enum, and reads from the summary view.  
**Bad SQL**: scans millions of detail rows, uses the wrong time zone, or treats 'ordered' as 'paid'.

**Pipeline enhancements**:

1. First retrieve the 'metric dictionary' to get the official definition  
2. Generate the SQL  
3. EXPLAIN / static checks  
4. Execute on a sample  
5. The model summarizes the result in a table and shows the SQL for analysts to expand  

**Evaluation**: execution accuracy, definition-consistency rate, dangerous-SQL block rate, P95 duration.

---

## Trade-offs interviewers ask about

**Q: Can you show the model the whole database schema?**  
A: Not for large databases. Retrieve the relevant table structures instead, to prevent context-window explosion and runaway joins.

**Q: How is it different from a BI bot?**  
A: With a semantic layer/metric service it is far more stable; pure Text-to-SQL suits exploration, not ungoverned official financial numbers.

**Q: Write operations?**  
A: Forbidden by default. Any write SQL goes through the ticketing system.

| Trade-off | Free-form SQL | Semantic layer + templates |
|------|----------|-------------|
| Flexibility | High | Medium |
| Trustworthiness | Low | High |
| Enterprise default | No | Yes |

---

## How FDEs use this in the field

Deliver 'metric Q&A' first, not 'arbitrary SQL'. Co-build the semantic layer with the data warehouse team. Use a read-only replica for the POC. Make 'show the SQL' part of the trust design rather than hiding it.

---

## Related notes in this knowledge base

- Same directory: `08-工具与函数调用`, `10-Guardrails护栏`, `18-权限感知RAG`, `20-有界自主与人在回路`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interviews: `17.工具调用失败.md`

---

## Semantic layer example

The metric `paid_gmv` = the sum of paid order amounts, time zone `Asia/Shanghai`, test channels excluded.  
When the user says 'GMV' it must map to that metric, not to the model improvising a sum over some column.

## Clarifying dialogue

If the time range is missing, ask; don't default to 'recent'. Clarification rounds count against the experience, yet they are cheaper than wrong numbers.

---

## Exercises and self-check

After finishing this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to an FDE's daily work than just bookmarking the article.

---

## Quick recap

The core of this note compresses into three sentences, handy to pull out on the spot in interviews or customer conversations:

1. **The essence of the problem**: what failure is this topic meant to solve.  
2. **The default approach**: what enterprises usually do first in this scenario.  
3. **Escalation signals**: which metric or bad case triggers a heavier solution.  

Using the tables and examples above, rewrite these three sentences in the language of your customer's industry; if you can't, the concept hasn't been internalized yet — go back to the worked example section and redo the role-play.

## Implementation checklist

- Are owners and the data/tool boundaries written down clearly  
- Is there a regression-capable eval or assertion  
- Are the trade-offs among latency, cost, and permissions explicit  
- Is there failure degradation and auditing  
- Is the terminology consistent with neighboring notes in this knowledge base  

Finish the checklist before moving on to the next concept, so you don't end up having 'read every note, yet failing to speak when it matters in the field'.

---

## References and sources

- Original synthesis: the security architecture and evaluation of enterprise Text-to-SQL (this note)  
- Text-to-SQL academic and industry benchmarks (Spider and others) as capability references  
- General practice for warehouse semantic layers / metric platforms
