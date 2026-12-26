<!-- en-source: docs/10-概念课程/07-数据与SQL工程/12-SQL-vs-NoSQL选型.md sha256:42d4bf063e94ccda39d309e20f353a992f7bf7ac2ef38fc6e3c797d69eabf907 -->
# SQL vs NoSQL selection

One-line intuition: SQL/relational databases excel at structured transactions and joins; each NoSQL family trades away part of its generality for latency, elasticity, or flexible schema — choose by access pattern, not by fashion.

## Intuition

"NoSQL" is not one database; it is a basket of different models:

| Type | Representative need | Typical fit |
|------|----------|----------|
| Document | Flexible JSON documents | Content, configuration, event payloads |
| KV | Minimal key-based access that shards well | Sessions, caches, online feature serving |
| Wide column | Massive writes and primary-key range scans | Time-series-style large tables, Inboxes |
| Graph | Multi-hop relationships | Fraud connections, permission graphs |
| Search | Inverted/vector indexes | Search, RAG |

Relational (SQL) strengths: ACID transactions, rich declarative queries, mature governance, and available talent. Weaknesses: engineering cost rises with horizontal scale-out and extremely flexible document schemas (sharding is possible, but it is complexity).

```mermaid
flowchart TD
  Q[Access pattern?] --> A{Multi-table transactions + complex joins?}
  A -->|Yes| R[Relational DB / warehouse]
  A -->|No| B{Massive point lookups by key?}
  B -->|Yes| KV[KV / wide column]
  B -->|No| C{Search / vector?}
  C -->|Yes| S[Search system]
  C -->|No| D[Re-evaluate document / graph]
```

Enterprise reality is **polyglot persistence**: OLTP relational DB + warehouse/lakehouse analytics + search/vector + cache. The FDE's job is to draw the boundaries, preventing both "one Mongo to rule them all" and "everything into Postgres until it can't cope, and then pretend nothing is wrong".

## Worked example (numbers/scenarios)

**Scenario A: a ticketing system**

Ticket state transitions, assignment, and audit need transactions → relational DB. Full-text search over descriptions → sync to OpenSearch. Don't hand-write transactional compensation in a document store unless the team is truly strong.

**Scenario B: RAG**

- Chunks and metadata ACLs: relational or document works  
- Approximate vector retrieval: vector store / search engine  
- Analyzing "which document types hit most": the lakehouse  

The three have different jobs; forcing everything into one hurts.

**Scenario C: online feature serving**

The model needs user features within 5ms: KV/feature store. Offline, Spark computes features into the lakehouse, then syncs them online. A relational DB can do point lookups, but validate QPS and tail latency.

| Need | Better fit | Don't default to |
|------|--------|--------|
| Money and inventory transactions | SQL | Eventually consistent KV |
| Flexible semi-structured logs | Document/lake | Forcing 3NF |
| Multi-hop fraud | Graph or precomputation | Giant recursive SQL holding up online traffic |
| Semantic retrieval | Vector/hybrid search | `LIKE %` |

## Trade-offs interviewers ask about

1. **What about NewSQL / distributed SQL?**  
   - An option when you want SQL and scale together; check maturity, transaction model, and operating cost.

2. **Is schema-less more agile?**  
   - Agile at write time, chaos at governance time. Document stores also need contracts and versioning.

3. **How do you answer the CAP question?**  
   - Speak in terms of the consistency and latency the business can accept; reciting the triangle isn't enough. See the consistency note on the production track.

4. **Can you migrate later?**  
   - Dual writes, shadow reads, replay validation; migration cost is often higher than the selection debate itself — getting it right the first time matters more.

## How FDEs use this in the field

1. List the top access patterns: QPS, latency, transactions, query shapes, data lifetime.  
2. For AI systems, draw clearly the roles of the transactional source, the analytical warehouse, and the retrieval index.  
3. Refuse "the client only knows one database, so put everything in it" unless the risks are written down.  
4. Cost: compare licences, staffing, cloud hosting, and scan fees together.  
5. Pitch line: "Write the queries clearly first; write the storage name second."

## Related notes in this knowledge base

- Same track: [05-query optimization and execution plans](./05-query-optimization-and-execution-plans.md), [07-lakehouse Delta and medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md), [09-dimensional modeling and SCD](./09-dimensional-modeling-and-scd.md)  
- Retrieval: [02-retrieval and Agents/02-vector databases](../02-retrieval-and-agents/02-vector-databases.md)  
- Production: [04-production system design/14-consistency, CAP, and workflow requirements](../04-production-system-design/14-cap-consistency-and-workflow-requirements.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)

## Going deeper: polyglot-persistence consistency and evolution

### Dual writes and truth
When OLTP and search/vector are dual-written, define the authoritative source and a sync-lag SLA. Which side does AI read? Who wins when they disagree?

### Migration strategy
Strangler: new access goes to the new store, old data moves in batches, dual-read validation, then cut over. Never do "one big weekend-outage migration" without a rollback.

### Is a vector store NoSQL?
Classify it as a specialized retrieval store. Selection dimensions: filtering, hybrid retrieval, multi-tenancy, backup, latency — see the retrieval track.

### Decision record (ADR) template
Problem / options / decision / consequences / review date. Avoid a scene three years later where nobody remembers why a certain store was adopted.

### Recap
Storage selection is a function of access patterns; the tax on polyglot persistence is synchronization, and it must be budgeted explicitly.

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

- Original synthesis: choosing SQL/NoSQL/polyglot persistence by access pattern (this note).  
- The vector-store and consistency concept notes in this knowledge base.  
- Each storage vendor's official fit-for-purpose guidance (don't let a marketing page be the only evidence).  
- Reminder: polyglot persistence's biggest cost is synchronization and the consistency story — design for it explicitly.
