<!-- en-source: docs/09-面试题/2.RAG和Agent系统/19.摄取多个数据源支持批量增删.md sha256:5ad3465644a759b2677b9dec76213c809b5ca1df0dd0ffc7c245e67e62348894 -->
# Ingest 40 enterprise data sources (SharePoint, Confluence, Jira, Drive) with incremental sync and deletion handling
This is Glean's signature design question, and **deletions, not ingestion, are the trap**. It covers the connector framework, change detection per source class, tombstones, and the freshness SLO customers actually sign up for.



## 18 Ingest 40 enterprise data sources (SharePoint, Confluence, Jira, Drive) with incremental sync and deletion handling


**TL;DR:** Build one connector framework (a standardized document envelope + per-source adapters), not 40 bespoke pipelines. Deletion is the trap: many APIs never explicitly tell you content was removed. So combine explicit delete events, tombstone detection via full enumeration, and TTL quarantine; and from day one, every document carries ACL permission metadata.

### How to approach the design
Do not design 40 bespoke pipelines. The architecture the interviewer wants is a **connector framework**: one standardized document model and sync contract plus per-source adapters. And flag two fatal hazards up front:
1. **Deletion**: a revoked/deleted document that is still being served is a security incident, not just a stale-data bug;
2. **Permission metadata**: it must ride along with every document from day one.

#### A strong answer
```mermaid
flowchart LR
    A[40 data sources] --> B[Per-source adapters]
    B --> C[Standardized envelope + ACL]
    C --> D[Incremental sync: cursors / webhooks / hashes]
    D --> E[Tombstoning + ACL change handling<br/>sync ledger]
    E --> F[Parse, chunk, embed, index]
```

**Standardized document model**: every adapter emits the same envelope:
`{source, doc_id, version/etag, content, mime, acl[], parent_path, updated_at, deleted?}`
The downstream stages (parsing, chunking, embedding, indexing) are source-agnostic; every piece of weird source-specific logic stays inside the adapters.
Rank connectors by query value: five sources usually carry 90% of query traffic; ship those first instead of trying to land all 40 at once.

**Change detection, three classes of sources**
1. **Webhook / event-driven sources** (Drive, SharePoint via Graph subscriptions): near-real-time push is possible; but webhooks get lost and expire, so pair them with periodic verification crawls.
2. **Cursor / incremental-API sources** (Jira `updated > t`, Confluence CQL): poll incrementally, each connector keeping a watermark.
3. **Naive sources** (file shares, some wikis): periodically list everything, then diff by content hash.

Each connector's state lives in a **sync ledger**: last cursor, last full crawl time, error counts; after a sync crash you resume instead of resyncing from scratch.

**Deletion handling, the real trap**
Many APIs never tell you an object is gone; the incremental feed simply stops returning it. You need three mechanisms:
1. When the source provides explicit delete events, use them;
2. Tombstone detection via periodic full enumeration: compare the source's item list against the index and mark entries present in the index but absent from the source list as tombstones;
3. For sources where full enumeration is too expensive, TTL quarantine: a document that has not appeared for more than N days is flagged for cleanup and deleted later.

Deletions must fully propagate through the entire chain within the agreed SLO: index, vector store, caches, derived chunks.
Example: a document with revoked permissions must be inaccessible within 15 minutes; ordinary deletion completes within 24 hours.
The same machinery handles ACL changes: for some users an ACL change is equivalent to deleting the document.

> Before accepting “enumeration is too expensive”, run the numbers — tombstone crawls usually cost less than assumed (here is the arithmetic).
> Enumeration just **lists IDs, it does not refetch content**: a 5-million-document source returning 1000 IDs per page is 5000 API calls; even throttled to 10 requests per second that takes about 8 minutes — perfectly feasible overnight.
> What is truly expensive is refetching and reprocessing document content; a tombstone check never does that — it only diffs sets of IDs.

That arithmetic rests on assumptions you must verify per source: the API's actual page size, the quota you actually get, round-trip latency, the permissions enumeration requires, and whether the enumeration result is complete.
If a source returns only 100 IDs per page and allows 2 requests per second, that is a completely different design.

So the sane design:
- Run nightly full enumeration wherever a source's enumeration cost is manageable (deletions detected within 24 hours);
- TTL quarantine for the sources where it is not;
- The strict 15-minute SLO for permission revocations rides on an ACL refresh loop, not on enumeration crawls.
**Separating “the cost of listing IDs” from “the cost of fetching content” is what turns the deletion story from a policy into a budget you can engineer against.**

**Operations layer**
- A rate-limit budget per source (SharePoint throttles, and you must honor Retry-After or admins will ban your service account).
- A health dashboard per connector: documents synced, lag behind the source, error rate, last successful full crawl.
- Connector rot is the norm; silent rot quietly degrades the index and burns user trust.
- A reindex path for chunking/embedding model upgrades: blue-green the index swap; replay from the stored raw-document layer instead of recrawling 40 sources.

**Measure freshness as a product metric**
Track per connector: the p95 time from an edit landing in the source to the content becoming searchable, shown to the customer. It turns “is the data fresh?” from a verbal argument into a chart.

#### Questions interviewers ask next
> “A connector's API has no incremental endpoint and 5 million documents?”
> (Hash-diff the listings and crawl in partitions; negotiate webhooks or database-level CDC with the source system team)

> “How do permissions stay in sync?”
> (Ingest ACLs with the documents and refresh them on a shorter cycle; resolve user group membership at query time — permission-aware RAG)

> “What about a partially failed sync?”
> (Idempotent upserts keyed on doc_id+version, so partial failures can be retried safely)

#### Common mistakes
1. Treating ingestion as a one-time load refreshed by cron;
2. Not thinking about deletion at all until the interviewer asks, then improvising on the spot;
3. Forgetting ACL metadata: if it was not ingested up front, backfilling means re-ingesting everything;
4. Trying to design all 40 connectors at once instead of phasing the launch by business value.

#### Key takeaways
- One standardized envelope + per-source adapters beats 40 bespoke pipelines.
- Deletion is the real trap: combine delete events, full-enumeration tombstone detection, and TTL quarantine, all executed under the agreed SLOs.
- ACL metadata must ride with every document from day one — it cannot be patched in afterwards.
- Order the connector launch by query value, and monitor each connector's freshness as a product metric.

---

### Additional risk paragraph (the hazard of tombstoning via full enumeration)
Tombstoning via full enumeration has one fatal risk: if the source API is flaky and returns an incomplete item list, your diff logic marks large numbers of still-live documents as “missing” (tombstones) — a self-inflicted availability incident.
**Act on deletions only once the enumeration result is verified complete** (document counts within tolerance, no pagination errors); also rate-limit how many documents a single verification pass may tombstone.

---

### Term notes (for clarity)
1. **tombstone**: marks a document as logically deleted without physically removing it, for later cleanup
2. **SLO**: service level objective
3. **ACL**: access control list (permission metadata)
4. **watermark**: incremental sync marker recording the time/cursor of the last sync
5. **idempotent upsert**: repeating it produces no side effects
6. **CDC**: change data capture
7. **delta API**: an API for incremental changes
8. **enumeration**: listing every object ID without reading content
