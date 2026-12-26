<!-- en-source: docs/09-面试题/2.RAG和Agent系统/16.设计文本转sql系统.md sha256:26b4d016df4e0a3b13cdd5ad8c949c2ef4bb311e6d994a5d5769288fa70ee9a3 -->
# Designing text-to-SQL for executives: never let a plausible-looking but wrong query mislead anyone
The scariest thing about text-to-SQL is not a syntax error — it is a query that **runs cleanly, returns a number that looks credible, but whose result is quietly wrong**. The fix is a semantic layer paired with a highly transparent UI. Here is the complete design.

## 15. Designing text-to-SQL for executives: never let a plausible-looking but wrong query mislead anyone


> One-line summary: the real risk is not syntax errors but “looks right but is wrong” queries that output clean numbers and end up in the board deck. The countermeasures: build a **semantic layer** that defines metrics once; build a read-only execution sandbox with layered validation (static checks, EXPLAIN plans, critique validation, sanity-bound validation); pair it with a plain natural-language restatement UI so executives can catch logic errors.

---

## How to approach it
Open by naming the real risk: syntax errors announce themselves, but **plausible-looking, actually-wrong** queries (for example a join that fans out rows and double-counts revenue, a missing `is_deleted` filter, or fiscal-calendar logic errors) output a clean number that an executive will drop straight into the board deck.
The design goal is not “generate better SQL” but **fewer wrong answers, easier to detect, cheap to investigate**.

## A strong answer
```mermaid
flowchart TD
    A[Natural-language question] --> B[Semantic layer: certified metrics]
    B --> C[Generate SQL]
    C --> D[Static checks: read-only, schema validation, row limits]
    D --> E[EXPLAIN / dry run, detect fan-out]
    E --> F[Critique validation + sanity-bound validation]
    F -->|pass| G[Execute as the user, honoring ACLs]
    F -->|low confidence| H[Hand off to an analyst]
    G --> I[Result restatement + SQL source + data freshness]
```

### Shrink the problem with a semantic layer
Do not point the LLM straight at 800 raw tables.
The data team curates and maintains a certified view / metrics layer up front (defined the way dbt metrics, Looker, or Cube define theirs): `revenue`, `active_customer`, fiscal-year periods — these metrics are **defined once by the data team**, and the join logic is resolved in advance. The model only composes these governed building blocks instead of re-deriving business logic. This step alone eliminates the vast majority of “plausible but wrong” failures (fan-out, wrong filters, metric drift).
Put schema context in the prompt: table and column descriptions, enum values, plus 2-3 verified example query pairs per table; few-shot retrieval of similar past queries works well.

Here is a concrete “looks right but is wrong” case that shows the semantic layer's value. The executive asks: **What was Q3 revenue?**
Queried directly against the raw tables, the model writes perfectly grammatical SQL:
```sql
SELECT SUM(o.amount) FROM orders o
JOIN shipments s ON s.order_id = o.order_id -- fan-out: orders shipped in multiple packages get counted more than once
WHERE o.order_date BETWEEN '2026-07-01' AND '2026-09-30';
```
This SQL parses and runs, and returns a number 20% above the true value — because an order shipped in several packages gets counted once per package. Nothing in the output itself looks wrong.

But on top of the semantic layer, the model can only write a query like this:
```sql
SELECT revenue FROM certified_metrics WHERE fiscal_quarter = 'FY26-Q3'
```
The fan-out problem has already been solved once, by the data team, in the view definition; the fiscal calendar (the raw query above even gets the fiscal year wrong: this company's Q3 is not July-September) is built into the definition too.
Add the natural-language restatement to close the loop: **“Net revenue, certified definition, FY26 Q3 (May-July), refunds excluded”** — an executive can check in four seconds whether that sentence matches their intent, which the SQL itself cannot do.

### Constrain the execution environment
A read-only role, row limits, query timeouts, per-query cost caps, and pass-through of access-control lists (ACLs). The model executes queries **as the current user**; row-level security guarantees an executive only sees data they are entitled to, so the model cannot leak data from other regions.

### Layered validation before results are shown
Four layers of validation:
1. Static checks: confirm the SQL parses, touches only whitelisted tables, and contains no unkeyed Cartesian joins;
2. Dry run / EXPLAIN: measure query cost and fan-out risk (row explosion after multi-table joins);
3. Critique validation: a second model reviews the user's question, the SQL, and the returned rows for mismatches (for example the user asked for Q3 but the query filters on Q2);
4. Sanity-bound validation: flag results far outside historical ranges (for example revenue at 40x last month).

### A transparent UI (the key to protecting executives)
Every answer shows the generated SQL (collapsible), **a plain-English restatement of what was actually computed** (for example: “net revenue net_revenue from certified view X, FY26 Q3, refunds excluded”), a data-freshness timestamp, and a confidence level.
The restatement matters more than the SQL: executives do not read SQL, but they will notice “refunds excluded” at a glance — and if they meant to include refunds, the problem surfaces immediately.
For low-confidence or novel queries: do not answer directly; **route to an analyst for review**.

### Evaluation plan
Have the data team build a benchmark of 100+ real business questions with verified reference answers.
Score with **execution accuracy** (does the result match — not SQL string comparison, since many correct SQL queries can reach the same goal).
Split the evaluation by difficulty: single-table queries (target accuracy ≥95%), multi-table user-segmentation queries (about 70%, and at launch only the scenarios that meet the bar are enabled).
Every analyst-corrected query becomes a new eval case and a few-shot example, closing a positive iteration loop.

---

## Follow-up questions interviewers ask
1. **What accuracy do you need before launch?**
> Manage by scenario slice instead of one overall accuracy number; single-table queries can go live directly, complex user-segmentation analyses must pass analyst review.
2. **What if a user asks for a metric that does not exist?**
> Do not invent a metric definition; refuse and hand it to the data team.
3. **How is this different from BI tools?**
> It is a **front end on top of the governed BI layer** — positioned as a tool the data team endorses, not one it fights.

## Common mistakes
- Pointing the model straight at raw tables and only tuning the prompt;
- Comparing SQL string similarity instead of evaluating **execution accuracy**;
- No restatement UI, returning a bare number;
- Ignoring permissions, so the first real customer use after launch causes a data leak.

## Key takeaways
- The semantic layer is the highest-leverage design decision: defining metrics once eliminates the vast majority of “plausible but wrong” failures;
- Layer the validation before results reach the user (static checks, EXPLAIN, critique validation, sanity-bound validation);
- A plain natural-language restatement protects executives better than raw SQL;
- Roll out by scenario difficulty, and measure with execution accuracy, not string matching.

---

> Supplementary paragraph: the natural-language restatement idea is sound, but **the restatement must be generated from the SQL that actually ran — never from the user's question or the model's intent**.
> If the restatement describes what the model “meant to do” rather than what the query **actually did**, it adds a second layer of hallucination that corroborates the first error.
> Generate the restatement by parsing the final SQL: write “refunds excluded” only when the WHERE clause **actually** excludes refunds.
