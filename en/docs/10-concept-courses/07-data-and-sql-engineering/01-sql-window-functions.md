<!-- en-source: docs/10-概念课程/07-数据与SQL工程/01-SQL窗口函数.md sha256:d10d1a4e1b962d683d5b8fabe32e30496fffa94528be3c1cab448b18b038ad4f -->
# SQL window functions

One-sentence intuition: window functions let you see rankings, running totals, previous and next rows, and sliding statistics within a partition while keeping every row — without first collapsing the rows away with a GROUP BY.

## Intuition

**Window functions** compute over a specified "window" for every row of the result set, then attach the result back to that row. A window is defined by three parts:

| Clause | What it does | Typical use |
|------|------|----------|
| `PARTITION BY` | Grouping boundary | By customer, by store, by session |
| `ORDER BY` | Order within the window | Time, amount, priority |
| `ROWS` / `RANGE` frame | Sliding range | Current row plus the 6 preceding rows; unbounded running total |

Common families:

1. **Ranking**: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`  
2. **Value lookup**: `LAG` / `LEAD`, `FIRST_VALUE` / `LAST_VALUE`  
3. **Aggregate over a window**: `SUM() OVER`, `AVG() OVER`, `COUNT() OVER`  
4. **Distribution**: `PERCENT_RANK`, `CUME_DIST` (analytic scenarios)

The core difference from `GROUP BY`: aggregates **collapse rows**; windows **don't**. So "the latest order per user" is filtered with `ROW_NUMBER() ... = 1`, which is clearer than a correlated subquery and easier for the optimizer to digest.

```mermaid
flowchart LR
  A[detail rows] --> B[PARTITION BY customer]
  B --> C[ORDER BY order time DESC]
  C --> D[ROW_NUMBER]
  D --> E[rn=1 is the latest]
```

**Gaps and Islands** (contiguous-interval detection) leans heavily on windows: use `LAG` to find break points, or build island keys by "value minus row number". This knowledge base has a dedicated note, [14-Gaps-and-Islands](./14-gaps-and-islands.md); this note first solidifies window syntax and field patterns.

Execution note: large partitions plus complex frames can trigger sorting and memory pressure; in warehouses (Snowflake/BigQuery/Databricks SQL), pair windowing with partition pruning and clustering keys, and avoid windowing a whole table.

## Worked example (numbers/scenarios)

**Scenario A: latest order per customer (a week-one FDE staple)**

```sql
WITH ranked AS (
  SELECT
    customer_id,
    order_id,
    amount,
    ordered_at,
    ROW_NUMBER() OVER (
      PARTITION BY customer_id
      ORDER BY ordered_at DESC, order_id DESC
    ) AS rn
  FROM orders
)
SELECT * FROM ranked WHERE rn = 1;
```

| Pitfall | Handling |
|----|------|
| Several orders in the same second | Add a stable tiebreaker key (`order_id`) |
| Mixed time zones | Normalize to UTC before sorting |
| Soft deletes | Filter `deleted_at IS NULL` before windowing |

**Scenario B: 7-day rolling GMV (dashboard)**

```sql
SELECT
  dt,
  gmv,
  SUM(gmv) OVER (
    ORDER BY dt
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ) AS gmv_7d
FROM daily_gmv;
```

Note the difference between `ROWS` (by rows) and `RANGE` (by values): when dates have gaps, `ROWS`'s "6 preceding rows" ≠ "6 preceding calendar days". Fill missing days from a calendar table first.

**Scenario C: event sequence number within a session (agent traces)**

Partition by `session_id`, order by `event_ts`, assign `ROW_NUMBER`, then pair it with `LAG(event_type)` to see "whether the previous step was a failed tool call". This is a common bridge from window functions to AI eval pipelines.

**Back-of-envelope math**: 10 million order rows and 1 million customers; if you partition by customer and order counts are extremely uneven (a big customer with 100,000 orders), sorting a single partition can become the bottleneck — sample first to confirm the skewed key, then consider pre-aggregation or bucketing.

## Trade-offs interviewers ask about

1. **`ROW_NUMBER` vs `RANK` vs `DENSE_RANK`**  
   - For "strictly one unique row", use `ROW_NUMBER`.  
   - For "ties share a rank and the next rank skips", use `RANK`; for "ties share a rank without skipping", use `DENSE_RANK`.  
   - In an interview, stating the business semantics clearly matters more than reciting syntax.

2. **Windows vs self-joins / correlated subqueries**  
   - Windows are usually more readable and compute several metrics in one scan.  
   - For the minimal "row holding the max value" case, a subquery can also be good on some engines — go by `EXPLAIN`, not dogma.

3. **Computing in the app layer vs in SQL**  
   - Push row-level rankings and running totals down into SQL/the warehouse whenever possible.  
   - Highly interactive, small result sets can be computed in the app layer; but don't pull tens of millions of rows back into Python and `groupby` them.

4. **Frame: `ROWS` or `RANGE`**  
   - For time series once gaps are filled, `ROWS` is more intuitive; for amount ranges use `RANGE`.  
   - Default frames differ by engine; **writing the frame explicitly** cuts down on "the results changed when we switched warehouses".

| Trade-off | Lean simple | Lean safe |
|------|--------|--------|
| Deduplicate to the latest | `DISTINCT ON` (Postgres) | Portable `ROW_NUMBER` |
| Sliding window | Approximate engine functions | Calendar fill + explicit frame |
| Large partitions | Window directly | Pre-filter + skew treatment |

## How FDEs use this in the field

- **Week one of a data audit**: use windows to find duplicate primary keys (`COUNT(*) OVER (PARTITION BY pk)`), the latest snapshot, and illegal state-machine transitions (`LAG(status)`).  
- **Data prep for RAG/metrics**: the Gold layer's "currently valid dimension" typically uses `ROW_NUMBER` to pick the latest SCD version.  
- **Debugging**: a dashboard where "today doesn't reconcile with yesterday" — check whether `RANGE` ran into gaps, or whether NULLs in the partition key caused odd groupings.  
- **Aligning definitions with the customer**: write the definition of "latest" as "`ordered_at` descending, ties broken by `order_id`", and put it in the metric dictionary.  
- **Engineering checklist**: when a complex window goes into a PR, attach a small sample table (5–10 rows) and the expected output to make review easier.

Field talking point: "I first use windows to pull out each entity's latest truth, then we discuss which table the AI should read."

## Related notes in this knowledge base

- Same track: [14-Gaps-and-Islands](./14-gaps-and-islands.md), [05-Query optimization and execution plans](./05-query-optimization-and-execution-plans.md), [09-Dimensional modeling and SCD](./09-dimensional-modeling-and-scd.md), [13-Deduplication and LSH](./13-deduplication-and-lsh.md)  
- Skill reinforcement: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Concept crossover: [04-Production systems design/04-Idempotency](../04-production-system-design/04-idempotency.md) (business dedup keys vs SQL dedup)  
- Text-to-SQL scenario: [02-Retrieval and agents/30-Text-to-SQL](../02-retrieval-and-agents/30-text-to-sql.md)

## Going deeper: portability and performance limits

### Dialect differences
`QUALIFY` (BigQuery/Snowflake and others) lets you skip the outer `rn=1` filter; Postgres usually uses a subquery. `IGNORE NULLS` support varies across `LAG`/`LAST_VALUE`. For cross-warehouse projects, run dialect regressions against "a small sample table + expected results".

### The default-frame trap
When you write only `ORDER BY` without a frame, some engines use a default "up to the current row" range for running aggregates, and the result varies by engine. **An explicit `ROWS BETWEEN ...`** is portability insurance.

### And Gaps/Islands
Contiguous runs, sessionization, and freshness gaps are advanced window exercises; see [14-Gaps-and-Islands](./14-gaps-and-islands.md). Master "latest" and sliding windows first, then tackle islands.

### Recap
Window functions are the Swiss army knife of the FDE data audit: pick the latest, find duplicates, compute sliding statistics, and hook up SCD. Define the business ordering key first, then write `OVER`.

## References and sources

- Original synthesis: window function usage for FDE data audits and data prep scenarios (this note).  
- SQL:2003 window function standard concepts (for warehouse dialects, defer to each implementation's documentation).  
- This knowledge base: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md).  
- Practical reminder: verify sorting and spilling with the target engine's `EXPLAIN` / Query Profile; don't rely on mnemonics.
