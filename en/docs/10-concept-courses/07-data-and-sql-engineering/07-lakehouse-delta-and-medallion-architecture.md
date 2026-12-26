<!-- en-source: docs/10-概念课程/07-数据与SQL工程/07-湖仓Delta与勋章架构.md sha256:340d07633997b142b2637286e0e72faea3a468842e736a570a75bc5b71a167df -->
# Lakehouse, Delta, and the medallion architecture

One-line intuition: the lakehouse combines the "cheap raw lake" with a "governable table abstraction"; the medallion (bronze-silver-gold) layers quality so AI doesn't gnaw directly on the garbage dump.

## Intuition

**Data lakes** are good at storing a hundred raw formats, but over time they easily turn into a swamp: no schema contracts, no transactions, small files running rampant. **Data warehouses** are good at governance and SQL, but unfriendly to semi-structured data and low-cost raw archiving. **The lakehouse** provides a table format (transactions, schema, time travel) on top of object storage, so the same data can be stored cheaply and used as tables.

**Delta Lake** (and its peers Iceberg / Hudi) provide near-equivalent capabilities:

| Capability | Field value |
|------|----------|
| ACID transactions | Concurrent writes don't corrupt the table |
| Schema evolution / enforcement | Keeps dirty columns from sneaking in silently |
| Time travel | Roll back bad writes, audit |
| Upsert / MERGE | CDC and dimension-table updates |
| Optimization (compaction, Z-Order, etc.) | Tames small files and enables pruning |

**Medallion architecture (Bronze / Silver / Gold)**:

| Layer | Meaning | Can AI connect directly? |
|----|------|-------------|
| Bronze | Raw landing zone, immutable as much as possible | Usually no |
| Silver | Cleaned, deduplicated, keyed truth | Yes, under control |
| Gold | Business metrics and subject wide tables | Common for dashboards/Agents |

```mermaid
flowchart LR
  Src[Source] --> Br[Bronze raw]
  Br --> Si[Silver truth]
  Si --> Go[Gold consumption]
  Go --> AI[RAG / metrics Agent]
```

FDE checkpoints: can Bronze be traced back to source files/batches; does Silver have primary keys and quality rules; do Gold metrics have an owner for the metric definition.

## Worked example (numbers/scenarios)

**Scenario A: a policy-document lakehouse**

- Bronze: raw PDFs + parsed JSON, partitioned by `ingest_date`  
- Silver: clause entity table (`doc_id, clause_id, text, acl, version`), deduplicated  
- Gold: retrieval-oriented chunk table + permissioned views  
- Agents read only Gold/authorized views; when something breaks, time travel back to last night's Silver

**Scenario B: a bad MERGE floods a dimension table**

A test job is mistakenly pointed at production, writing dirty customer names. Rely on Delta's version history to restore the pre-change state, then fix the pipeline. Without a table format, you may be stuck painfully re-importing from backups.

**Scenario C: small files drag down queries**

Streaming lands hundreds of tiny files per minute; listing metadata costs queries more than reading the data. Compact periodically; control trigger frequency and target file size.

| Layer | Example table | Quality gate |
|----|--------|--------|
| Bronze | `bronze.orders_raw` | Volume, parseable ratio |
| Silver | `silver.orders` | PK uniqueness, freshness |
| Gold | `gold.daily_gmv` | Reconciliation threshold with finance |

## Trade-offs interviewers ask about

1. **Delta vs Iceberg vs Hudi?**  
   - Capabilities overlap heavily; follow the customer's existing platform and skills, and fight as few format wars as possible during a POC.  
   - Watch: unified batch-stream processing, compatibility with external engines, governance toolchains.

2. **Bronze+Gold without Silver?**  
   - Fine for a short POC; with many consumers and AI it will hurt long term — the truth logic gets copy-pasted and forks.

3. **Does the lakehouse replace dbt/the data warehouse?**  
   - They usually coexist: the table format handles storage transactions, while transformation and testing still need engineering.

4. **Can AI scan Bronze?**  
   - Fine for a demo, not by default in production: permissions, PII, duplicates, and hallucination risk are all high.

## How FDEs use this in the field

1. Draw bronze-silver-gold in the customer's language; don't open with a pile of vendor jargon.  
2. Write the "layers and views AI is allowed to bind to" explicitly into the SOW.  
3. Check that time travel retention and storage cost are understood by finance.  
4. Treat small files, schema drift, and unowned MERGEs as pre-go-live health-check items.  
5. Tie in with the quality note: each layer has a different gate — don't paper over it with one shared rule set.

Pitch line: "A lakehouse isn't done once you've bought the storage — it's table format + layered contracts + consumption governance."

## Related notes in this knowledge base

- Same track: [04-ETL-vs-ELT](./04-etl-vs-elt.md), [02-data quality and validation](./02-data-quality-and-validation.md), [06-CDC change data capture](./06-cdc-change-data-capture.md), [11-Spark internals and performance](./11-spark-internals-and-performance.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Capabilities: [Snowflake and Databricks in the field](../../05-skill-building/snowflake-and-databricks-in-the-field.md) (if it exists)  
- Production: [04-production system design/19-enterprise AI reference architecture](../04-production-system-design/19-enterprise-ai-reference-architecture.md)

## Going deeper: table-format operations and consumption contracts

### Product uses of time travel
- Rolling back bad writes  
- Reproducing the data version behind last night's AI answers  
- Auditing "what the truth was at the time"  

Retention and the storage bill must be shown to the customer up front.

### Optimization jobs are not optional decoration
Compaction, expiring old versions, and Z-Order/clustering (where applicable) belong in orchestration; otherwise, weeks after streaming ingestion starts, queries slow down across the board.

### Gold-layer metric certification
Gold is not "yet another wide table"; it is a consumption contract with an owner and a certification status. Agents bind only to certified views.

### Coexisting with the warehouse
A lakehouse doesn't force out the classic warehouse; migration usually proceeds domain by domain. During the migration, dual writes must be reconciled.

### Recap
Bronze-silver-gold is the quality narrative; the table format is the tool for transactions and evolution. Lose either one and the lake can still degenerate into a swamp.

## Quick checklist and a one-week rollout

### 60-second intake self-check
-  Are the success criteria measurable and alertable?
- When something fails, can it block downstream or degrade instead of failing silently?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls delivered in the same iteration as features, rather than slapped on at go-live?

### Suggested weekly rhythm
| Day | Action |
|----|------|
| D1 | Sketch the current state and the blast radius; name authoritative sources/identities/boundaries |
| D2 | Set minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Ship the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer communication points, and residual risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls and observable evidence, and finally the rollback/gates. FDE credit comes from being operable, not from stacking buzzwords.

### Common anti-patterns (repeated)
- A happy-path-only demo with no negative tests  
- Retries/automation amplifying incidents (missing idempotency or a kill switch)  
- Treating the prompt/documentation as the only enforcement point  
- Metrics that cannot be computed, or that nobody watches  
- Cost, quality, and security speaking as three mutually contradicting mouths  

### Handoff line for upstream and downstream
"The exit of this concept page is gates that can be written into an SOW and operating instructions someone can go on call with; the next note keeps filling in adjacent capabilities."

## References and sources

- Original synthesis: how lakehouse table formats and medallion layering are used in FDE/AI preparation (this note).  
- This knowledge base: the Medallion section of [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md).  
- Public documentation for Delta / Iceberg / Hudi (implementation details follow the current versions).  
- Reminder: layering is a governance tool, not a folder-renaming game.
