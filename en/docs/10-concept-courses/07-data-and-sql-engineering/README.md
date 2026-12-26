<!-- en-source: docs/10-概念课程/07-数据与SQL工程/README.md sha256:a0b63a4a1ad15170a58ff405b992d00881082df944800ca60b91cb07b5cb480b -->
# Data and SQL Engineering (concept course)

This directory holds **original concept notes, written in Chinese**, aimed at data audits, data preparation, pipelines, and in-warehouse analysis in FDE field work. It complements the [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md): the foundations course leans toward a capability map and first-week actions, while this course leans toward depth and trade-offs on individual concepts.

Coverage map: Data Quality, Idempotent Pipelines, ETL vs ELT, Query Optimization, CDC, Lakehouse/Delta/Medallion, Batch vs Streaming, Dimensional Modeling/SCD, Orchestration, Spark, SQL vs NoSQL, Deduplication/LSH, SQL Window Functions, Gaps and Islands (14 notes in total).

| # | Title | File |
|------|------|------|
| 01 | SQL window functions | [SQL window functions](./01-sql-window-functions.md) |
| 02 | Data quality and validation | [Data quality and validation](./02-data-quality-and-validation.md) |
| 03 | Idempotent data pipelines | [Idempotent data pipelines](./03-idempotent-data-pipeline.md) |
| 04 | ETL vs ELT | [ETL vs ELT](./04-etl-vs-elt.md) |
| 05 | Query optimization and execution plans | [Query optimization and execution plans](./05-query-optimization-and-execution-plans.md) |
| 06 | CDC (change data capture) | [CDC (change data capture)](../../../../docs/10-概念课程/07-数据与SQL工程/06-CDC变更数据捕获.md) |
| 07 | Lakehouse, Delta, and the medallion architecture | [Lakehouse, Delta, and the medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md) |
| 08 | Batch vs streaming | [Batch vs streaming](./08-batch-vs-stream-processing.md) |
| 09 | Dimensional modeling and SCD | [Dimensional modeling and SCD](./09-dimensional-modeling-and-scd.md) |
| 10 | Orchestration: DAGs, retries, and backfills | [Orchestration: DAGs, retries, and backfills](./10-orchestration-dag-retry-backfill.md) |
| 11 | Spark internals and performance | [Spark internals and performance](./11-spark-internals-and-performance.md) |
| 12 | SQL vs NoSQL selection | [SQL vs NoSQL selection](./12-sql-vs-nosql-selection.md) |
| 13 | Deduplication and LSH | [Deduplication and LSH](./13-deduplication-and-lsh.md) |
| 14 | Gaps and Islands | [Gaps and Islands](./14-gaps-and-islands.md) |

## Suggested reading order

1. **SQL knife work**: 01 → 14 → 05  
2. **Pipeline semantics**: 03 → 04 → 06 → 08 → 10  
3. **Modeling and quality**: 09 → 02 → 07 → 13  
4. **Engines and selection**: 11 → 12  

## Structure

Every note follows the same seven sections: one-line intuition → Intuition → Worked example → Trade-offs interviewers ask about → How FDEs use this in the field → Related notes in this knowledge base → References and sources.
