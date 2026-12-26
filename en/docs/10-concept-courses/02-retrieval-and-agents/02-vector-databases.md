<!-- en-source: docs/10-概念课程/02-检索与Agent/02-向量数据库.md sha256:ee03b7345088ad5735d5e52abfeea063ae2274ebf28a893f957add3aad96bf18 -->
# 02 · Vector database

## Intuition in one sentence

**Turn "similar in meaning" into "close in distance,"** then use a specialized index to quickly find neighbors among millions of chunks.

---

## Intuition

Text passes through an embedding model and becomes a real-valued vector of fixed dimension (e.g. 768/1536 dims). Sentences with similar semantics tend to sit closer together in vector space (higher cosine similarity, or smaller Euclidean distance). A vector database (or a search engine with vector capability) is responsible for:

- **Storage**: vectors + source text chunks + metadata  
- **Indexing**: ANN (approximate nearest neighbor) structures, to avoid brute-force scanning the whole store every time  
- **Querying**: given a query vector, return the top-k neighbors, with metadata filtering supported  
- **Operations**: inserts/updates/deletes, rebuilds, multi-tenancy, backup and monitoring

```mermaid
flowchart TB
  D[Document chunks] --> E[Embedding model]
  E --> V[(Vectors + metadata)]
  Q[User question] --> EQ[Same embedding]
  EQ --> ANN[ANN search + filter]
  V --> ANN
  ANN --> K[top-k chunks]
```

"Do we need a dedicated vector database" depends on scale and constraints:

| Option | Fits | Watch out |
|--------|------|-----------|
| In-memory/FAISS on one machine | POCs, ~100k scale | You build HA and replicas yourself |
| pgvector / ES knn | Already on a PG/ES stack | Load-test at very large scale |
| Managed vector DBs (Pinecone, Milvus cloud, etc.) | When you want to skip ops work | Cost, compliance, cross-border transfer |
| Hybrid search engines | The usual enterprise default | Vector + BM25 in one |

A vector database does **not** equal RAG success: with bad chunking, an embedding that doesn't match the domain, or no permission filtering, the fastest database still answers wrong.

---

## Worked example

**Scenario**: 100,000 policy and FAQ chunks, 1,536 dimensions, 20,000 queries per day.

| Item | Example choice | Why |
|------|----------------|-----|
| Distance metric | Cosine / inner product (consistent with model training) | A metric that mismatches the model loses points |
| Index | HNSW or IVF-PQ | A trade-off between recall and memory/latency |
| Filtering | `acl_tags CONTAINS user_roles` — **pre-filter** | Trim candidates before searching, or filter while searching |
| Throughput | P95 < 80ms retrieval | Rerank is budgeted separately |
| Versioning | `embed_model=text-emb-3, ver=2026-01` | Switching models forces a rebuild |

**Rough capacity math**: 100,000 × 1536 × 4 bytes ≈ 0.6 GB of raw vectors; add the index and source text and a few GB is typical. At million scale, plan sharding and memory seriously.

**Write path**: document update → re-chunk → delete old chunk ids → write new vectors. Avoid "append only, never invalidate," which leaves old policies still retrievable.

---

## Trade-offs interviewers ask about

**Q: Vector database vs. traditional search engine?**  
A: Traditional search leans on keywords and inverted indexes; vectors lean on semantic similarity. Enterprises usually want **both** (see the hybrid search note).

**Q: Exact kNN or ANN?**  
A: Full exact search is usually too slow at million scale; production uses ANN, with parameters (ef, nprobe, etc.) chosen from the recall@k and latency curves.

**Q: Metadata filtering before or after?**  
A: Permission-type filtering must be enforced in the retrieval path (pre-filtering or supported hybrid filtering). "Don't look at anything you lack permission for" in the prompt afterwards is not reliable.

**Q: Should we build our own vector database?**  
A: In the field, FDEs should almost always say no. Pick something operable, auditable, and friendly to the customer's stack, and spend the time on corpus and evaluation.

| Dimension | Go light | Go heavy |
|-----------|----------|----------|
| Scale | <500k chunks, single region | Multi-region, billion-scale |
| Compliance | Public-cloud managed | Self-hosted / dedicated cloud |
| Queries | Vector only | Vector + keyword + complex ACL |

---

## How FDEs use this in the field

Align with the infrastructure/data team on five things:

1. **Who owns the embedding model decision and how versions are frozen**  
2. **Index rebuild windows** (when switching models or re-chunking at scale)  
3. **Multi-tenant isolation** (collections or partitions per customer/department)  
4. **Observability**: QPS, P95, empty-result rate, share of queries with zero candidates after filtering  
5. **Backup and rollback**: a bad release can go back to the previous index version  

In the POC stage, use a managed service or pgvector to validate results quickly; save production topology for the deep-dive stage, and avoid sinking week one into the "self-hosted Milvus cluster" swamp.

---

## Related notes in this knowledge base

- `01-RAG检索增强生成`, `06-ANN近似最近邻`, `24-Embedding版本与漂移`, `25-索引新鲜度与陈旧窗口`  
- Delivery: [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Interview: `6.什么是embedding语义搜索.md`

---

## Selection decision checklist

Use this table in the on-site meeting to force decisions instead of arguing over brands:

| Question | Option A | Option B |
|----------|----------|----------|
| Existing search stack? | Already on ES/OS → extend it first | Greenfield → managed or PG |
| Data leaving the country? | No → self-hosted | Yes → managed, for speed |
| Scale? | <1 million chunks → keep it simple | Bigger → sharding and load testing |
| Filtering complexity? | Simple tags → anything works | Row-level dynamic ACL → verify the engine's capability |
| Team ops muscle? | Weak → managed | Strong → self-hosting is viable |

## Minimum ops set

- Backup and restore drills (quarterly)  
- Index versions joined against embedding versions  
- Separation or rate-limiting of queries vs. writes  
- Slow-query logging and empty-result alerts  
- Capacity watermarks: memory, disk, QPS  

POC success is not production readiness: list "HA topology" as its own milestone so the demo cluster never ends up taking production traffic.

---

## References and sources

- Original synthesis: the boundary of vector storage's responsibilities in enterprise RAG (this note)  
- Classic ANN literature on HNSW / IVF (see the dedicated ANN note)  
- Official documentation for PostgreSQL pgvector, Elasticsearch/OpenSearch knn, Milvus, etc. (for selection comparison)
