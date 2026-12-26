<!-- en-source: docs/10-概念课程/02-检索与Agent/25-索引新鲜度与陈旧窗口.md sha256:802b631e145f1dd398b3ec0e33a3e79c2bf765ac29d2bbd3cf35019ffacb13b0 -->
# 25 · Index freshness and the staleness window

## One-sentence intuition

**Retrieval only sees the world as of the last successful ingestion** — when a policy has changed but the index hasn't, the assistant will earnestly cite the outdated rule.

---

## Intuition

Freshness describes how far the index lags behind the source systems. The staleness window is the 'worst-case visibility delay' you promise the business: for example 'an assistant can cite a new policy within 15 minutes of its publication', or 'T+1'. Freshness without a commitment is the same as having no SLA.

Where the delay comes from:

```mermaid
flowchart LR
  Src[Source system change] --> Cap[Capture CDC/Webhook/crawl]
  Cap --> Parse[Parse and chunk]
  Parse --> Emb[Embed]
  Emb --> Upsert[Write to index]
  Upsert --> Vis[Searchable]
```

| Strategy | Freshness | Cost | Fits |
|------|--------|------|------|
| Scheduled full rebuild | Poor (hours to days) | Simple | Low-frequency corpora |
| Scheduled incremental | Medium | Medium | Most enterprise wikis |
| Event-driven | Good (seconds to minutes) | High | Policies/prices with tight freshness needs |
| Query-time passthrough | Best | Complex/slow | Tiny high-value corpora |

Deletion and revocation must be handled too: residue left in the index after a source document is deleted creates 'ghost clauses'. You need tombstones / a deletion log, not upserts only.

---

## Worked example

**Scenario**: an e-commerce after-sales policy changes 'returns 7 → 3 days' at 12:00 noon.  

| Indexing strategy | User asks at 12:10 | Risk |
|----------|-----------------|------|
| Nightly full rebuild | Still answers 7 days | High |
| 15-minute incremental | Possibly already updated | Medium, depends on the queue |
| Webhook near-real-time | Mostly correct | Engineering-heavy |

**Communicating the staleness window**: sign an SLA with the customer support business, e.g. 'P95 update visibility ≤ 15 min; deletion visibility ≤ 30 min'. Alert when the window is exceeded.

**Version metadata**: put `updated_at` and `doc_version` on chunks; at generation time you can state 'based on v3.2 @ 2026-03-01', which makes it easy for a human to judge whether the answer is stale.

**Overlap periods**: while the new policy and the old policy coexist, filter retrieval on `effective_from/effective_to`, so that both copies don't land in the top-k with no conflict flagged.

---

## Trade-offs interviewers ask about

**Q: Do vector stores support real time?**  
A: Write latency and segment merge strategies affect 'time to searchable'. Measure read-after-write in practice; never assume it.

**Q: How do you accept-test freshness?**  
A: Inject a marked document → change its content → poll retrieval to see whether the new sentence is hit; also test that deletions disappear.

**Q: How does this relate to caching?**  
A: CDN/semantic caches amplify staleness. The cache TTL must be ≤ the staleness window you promised, or you invalidate on events.

| Trade-off | Daily full rebuild | Near-real-time |
|------|----------|--------|
| Engineering | Low | High |
| Correctness | Poor freshness | Good |
| Cost | Low | More frequent embedding |

---

## How FDEs use this in the field

Ask at project kickoff: 'Which kinds of documents can be wrong for a day? Which cannot be wrong even for five minutes?' Split the pipelines accordingly, instead of one ETL trying to cover everything.

Ops dashboard: a histogram of ingestion lag, the depth of the failed-retry queue, and the number of deletions still pending.

---

## Related notes in this knowledge base

- Same directory: `01-RAG检索增强生成`, `04-切块策略Chunking`, `24-Embedding版本与漂移`, `31-文档解析与抽取`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md), [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

---

## Deletion semantics

- **Soft delete**: the source marks the document revoked → the index filters on `deleted=true`  
- **Hard delete**: physically remove the vectors and the text  
- **Legal hold**: invisible to retrieval but archived separately — needs legal to define  

Ghost documents mostly come from incremental jobs that only ever add and never delete.

## Priority-tiered pipelines

| Corpus | Target staleness window |
|------|----------------|
| Price/inventory policies | Minutes |
| Policy wiki | 15–60 minutes |
| Historical tickets | Hours to days |
| Static product manuals | T+1 acceptable |

---

## Exercises and self-check

After finishing this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to an FDE's daily work than just bookmarking the article.

---

## References and sources

- Original synthesis: index freshness SLAs and deletion consistency (this note)  
- General engineering practice for CDC and near-real-time segments in search engines  
- This knowledge base's productionization checklist
