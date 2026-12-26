<!-- en-source: docs/10-概念课程/07-数据与SQL工程/11-Spark内部与性能.md sha256:1d8eecbf93c5711625849af3ecb8de3212cfa6c0f154219ac9dac7825e9937b3 -->
# Spark internals and performance

One-line intuition: Spark slices big data into partitions and computes them in parallel; slowness and OOMs mostly come from shuffles, skew, small files, and "treating the cluster like single-machine pandas".

## Intuition

**Apache Spark** is a distributed compute engine: the Driver plans jobs, Executors run tasks. For an FDE, what matters is performance intuition, not memorizing the internals.

Key concepts:

| Concept | Intuition |
|------|------|
| Partition | The basic unit of parallelism; too few wastes the cluster, too many adds scheduling overhead |
| Stage / Task | Wide dependencies (shuffles) split stages |
| Shuffle | Repartitioning by key across nodes; expensive and easy to blow up |
| Catalyst / Tungsten | SQL/DataFrame optimization and execution |
| AQE | Merging partitions at runtime, handling skew, and more |

```mermaid
flowchart LR
  D[Driver] --> S1[Stage scan]
  S1 -->|shuffle| S2[Stage aggregate]
  S2 --> O[Write out]
```

Common blast radii:

1. **Data skew**: one key carries 80% of the traffic and a single task melts down  
2. **Too many wide dependencies**: shuffle after shuffle  
3. **Collecting to the Driver**: `collect()` on large results  
4. **Small files**: reading millions of small objects; metadata exhaustion hits first  
5. **Skewed joins**: big tables and hot keys  

DataFrame/SQL usually beats hand-written RDDs: it can feed the optimizer. In PySpark, keep row-by-row Python UDFs off hot paths; use vectorization/Spark built-in functions when necessary.

## Worked example (numbers/scenarios)

**Scenario A: log aggregation OOM**

The job does a groupBy count on `user_id`. One crawler id turns out to hold 30% of the rows. Moves: filter bots, salt the hot key, two-stage aggregation.

**Scenario B: AI feature batch job times out**

A full join of the user dimension against 90 days of events. Optimizations:

1. Read only the needed columns  
2. Prune events by day partition first  
3. Broadcast the small dimension table (confirm memory)  
4. Write results to a partitioned table, avoiding a single directory full of tiny files  

**Scenario C: laptop vs cluster**

The customer's 100,000-row sample runs in seconds on a laptop; production is 1 billion rows. The FDE must reject "it ran on my laptop = production plan" and switch to a sampling plan plus in-warehouse/cluster capacity sizing.

| Symptom | Look first | Action |
|------|------|------|
| One task extremely slow | Skew | Salt / filter the hot key |
| Huge shuffle read | Wide dependencies | Pre-aggregate, reduce inflation |
| Driver OOM | collect/broadcast too large | Rewrite, raise limits |
| Slow startup | Small files/listing | Merge files |

**Number sense**: the same logic going from 200 partitions to 2000 isn't necessarily faster — scheduling and file counts can get worse. Let measurements speak.

## Trade-offs interviewers ask about

1. **Spark vs in-warehouse SQL**  
   - Heavy Python/ML, complex graphs, multi-source unstructured data → Spark or peers.  
   - Tidy SQL transformations → the warehouse is often less hassle.

2. **RDD vs DataFrame**  
   - New code defaults to DataFrame/SQL; keep RDDs for special control.

3. **Exact vs approximate deduplication**  
   - `countDistinct` is expensive; HyperLogLog-style approximations depend on the scenario.  
   - Pairs with [13-deduplication and LSH](./13-deduplication-and-lsh.md).

4. **Dynamic partition overwrite pitfalls**  
   - The wrong overwrite mode can wipe out partitions you didn't intend to touch — you need permissions and unit tests.

## How FDEs use this in the field

1. Know how to read the Spark UI: stage times, shuffle sizes, skewed tasks.  
2. Align with the platform team on default resources, AQE, and file formats (Parquet/Delta).  
3. AI pipelines: embedding batch jobs must respect external API rate limits — don't turn your Executors into a DDoS.  
4. Cost: put the cluster-hour fees of failed retries into the estimate.  
5. Pitch line: "Cut shuffles and scans first; add Executors only after that."

## Related notes in this knowledge base

- Same track: [05-query optimization and execution plans](./05-query-optimization-and-execution-plans.md), [07-lakehouse Delta and medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md), [08-batch vs stream processing](./08-batch-vs-stream-processing.md), [13-deduplication and LSH](./13-deduplication-and-lsh.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Production: [04-production system design/05-rate limiting (Rate Limiting)](../04-production-system-design/05-rate-limiting.md)

## Going deeper: reading the UI and file formats

### The minimal Spark UI path
Jobs → slowest Stage → task-duration histogram (look for skew) → Shuffle Read/Write → check whether there is spill.

### Storage formats
Columnar Parquet/ORC + compression; avoid giant text CSVs as production's primary store. On Delta/Iceberg, watch commit frequency and small files.

### The UDF tax
Python UDFs break optimization and add serialization. Prefer built-in functions; when a UDF is unavoidable, measure throughput and consider vectorization/Scala.

### Working with the warehouse
Push down to the warehouse whatever the warehouse can handle; keep Spark for the heavy processing and multi-source integration the warehouse isn't good at.

### Recap
Performance work is measurement-driven subtraction: less data, fewer shuffles, less skew — only then add machines.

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

- Original synthesis: Spark performance intuition for FDE troubleshooting (this note).  
- The official Apache Spark programming and tuning guides (version follows the customer's cluster).  
- The query optimization and lakehouse notes in this knowledge base.  
- Reminder: "pretty colors" in the UI matter less than business SLAs and unit cost.
