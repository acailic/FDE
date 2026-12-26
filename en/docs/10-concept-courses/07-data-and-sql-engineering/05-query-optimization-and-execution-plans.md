<!-- en-source: docs/10-概念课程/07-数据与SQL工程/05-查询优化与执行计划.md sha256:b26d41bf00c7569f3de422ae048870703b3da0ebea03065271b3749c9ebc479a -->
# Query optimization and execution plans

One-sentence intuition: a slow query is not "the SQL isn't fancy enough" — the optimizer picked an expensive path. Read the execution plan first, then decide whether to rewrite the query, add an index, or change the model.

## Intuition

**Execution plans** are the operator tree the engine compiles SQL into: scans, filters, joins, aggregations, sorts, exchanges (distributed). **Query optimization** means driving the plan's cost (I/O, CPU, network shuffle, slot time) down to acceptable.

What an FDE needs is not to memorize every optimizer heuristic, but to know which questions to ask:

1. How many bytes / partitions were read? Can they be pruned?  
2. Are the join order and join types reasonable (broadcast vs shuffle)?  
3. Any accidental full-table scans or explosive intermediate results?  
4. Is stale statistics causing misestimates?

```mermaid
flowchart TD
  Q[SQL] --> P[parse/bind]
  P --> O[optimizer]
  O --> E[execution plan]
  E --> S[scan and pruning]
  E --> J[join and aggregate]
  J --> R[results]
```

Warehouses differ a lot: Postgres uses `EXPLAIN ANALYZE`; Snowflake uses Query Profile; BigQuery shows bytes scanned and slots; Spark SQL shows the DAG and stages. The common language is **scan volume, skew, spill, and time distribution**.

Anti-patterns: piling on indexes without reading the plan; using `SELECT *` over a wide table for an existence check; issuing N+1 queries in a loop; treating "add more machines" as the only lever.

## Worked example (numbers/scenarios)

**Scenario A: an AI assistant's "recent orders" query scanned 10TB**

Root cause: the predicate sits outside the subquery, or filters on a non-partition key; `WHERE customer_name LIKE '%SMITH%'` makes pruning impossible.

Handling:

1. Filter on `customer_id` equality  
2. Make sure the table is partitioned by `dt` and the query carries a time window  
3. For fuzzy search, go to the search system — don't use the warehouse as Elasticsearch  

**Scenario B: two large tables JOIN, OOM or timeout**

The plan shows a sort-merge join with no pre-filtering on either table. Change it to:

- Aggregate each side to daily granularity first, then join  
- Or confirm the smaller table can be broadcast  
- Check for skewed keys (one gigantic store)  

**Scenario C: filtering after a window function**

Computing `ROW_NUMBER` across all history and then taking `rn=1` should instead first shrink the set with a time window, or materialize a "current snapshot" table for online queries.

| Signal | Likely cause | Action |
|------|----------|------|
| Huge bytes scanned | No pruning / SELECT * | Partition predicates, column pruning |
| One stage runs especially long | Skew | Salting, two-phase aggregation |
| High spill | Not enough memory or exploding cardinality | Add memory or reduce intermediate cardinality |
| Row estimates way off | Stale statistics | ANALYZE / refresh stats |

**Back-of-envelope math**: a 2TB on-demand query on BigQuery costs on the order of tens of dollars (pricing changes); if the same logic can be pruned to 2GB, both cost and latency drop three orders of magnitude — optimization starts with reading less.

## Trade-offs interviewers ask about

1. **Rewrite the SQL vs change the table design**  
   - For one-off reports, rewrite the SQL / materialize first.  
   - For hot paths, add partitioning, clustering, summary tables, and indexes (engine-dependent).

2. **Normalization vs wide tables**  
   - Wide tables mean fewer joins at scan time, but updates and consistency get expensive.  
   - Online point lookups and large analytics may need two models.

3. **Hinting the optimizer?**  
   - Last resort; fix statistics and the model first. Hints turn into hidden debt after version upgrades.

4. **Text-to-SQL scenarios**  
   - Model-generated SQL often lacks partition predicates; the gateway layer must enforce time windows and scan caps.

## How FDEs use this in the field

1. Build a "slow query postmortem" template: the SQL, a screenshot of the plan, bytes scanned, before and after.  
2. Set guardrails for AI/BI users: max scan, mandatory date filters, no unlimited exports.  
3. Align with the customer's platform team: who owns statistics refresh, who owns small-file compaction.  
4. At POC stage, already measure latency with production-scale samples; never declare performance qualified off a 1,000-row demo table.  
5. Talking point: "Look at how much was read first, then how much was computed, and only then talk about adding machines."

## Related notes in this knowledge base

- Same track: [01-SQL window functions](./01-sql-window-functions.md), [11-Spark internals and performance](./11-spark-internals-and-performance.md), [12-SQL vs NoSQL selection](./12-sql-vs-nosql-selection.md), [07-Lakehouse Delta and the medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md)  
- Text-to-SQL: [02-Retrieval and agents/30-Text-to-SQL](../02-retrieval-and-agents/30-text-to-sql.md)  
- Foundations: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Cost: [04-Production systems design/02-AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)

## Going deeper: field talk for reading plans

### The three-question diagnosis
1. **How much was read**: byte/partition/row estimates vs actual  
2. **How much was touched**: are the joins/aggregations/windows necessary  
3. **Where is it skewed**: skewed tasks, spill, broadcast failures  

### Materialization strategy
For frequent "latest orders" queries, a daily snapshot table beats a full-history window every time. Sometimes optimization means productizing an intermediate table, not fancier SQL.

### Text-to-SQL guardrails
- Mandatory date predicates  
- Max bytes scanned  
- No unlimited `SELECT *` exports  
- Expose only certified views  

### Linking back to modeling
A fact table at the wrong grain forces queries into massive joins. When the plan is terrible, go back and ask whether the dimensional model is wrong.

### Recap
The optimizer is not mysticism: let the numbers speak, and measure again after the change. Paste the before/after comparison into the change ticket.

## References and sources

- Original synthesis: using execution-plan reading to drive FDE field optimization conversations (this note).  
- Each engine's official EXPLAIN / Query Profile documentation (defer to the customer's stack).  
- The partitioning and tuning exercise suggestions in this knowledge base's data engineering foundations course.  
- Reminder: optimization needs before/after numbers, to avoid "it feels faster".
