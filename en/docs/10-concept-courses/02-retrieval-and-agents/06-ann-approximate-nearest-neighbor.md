<!-- en-source: docs/10-概念课程/02-检索与Agent/06-ANN近似最近邻.md sha256:2cafc8fac5de7defba197e006dcc2ef78f929e5a3790600ba9c836b4c5fabb08 -->
# 06 · ANN (Approximate Nearest Neighbor)

## Intuition in one sentence

**Not mathematically exact every time, but finding the "almost nearest" neighbors in milliseconds** — trading controlled error for orders-of-magnitude speedup.

---

## Intuition

Exact nearest neighbor (exact kNN) computes the distance between the query vector and every vector in the store; complexity grows linearly with the store's size. At millions to tens of millions of chunks, brute-force scanning cannot meet interactive latency. ANN uses an index structure to restrict the search to a "promising" subset, in exchange for approximate results.

Common families (at interview level, being able to name them is enough — no need to derive proofs by hand):

| Family | Representatives | Intuition | Tuning knobs |
|--------|-----------------|-----------|--------------|
| Graph methods | HNSW | Greedy hopping over a multi-layer neighbor graph | `M`, `efConstruction`, `efSearch` |
| Inverted + quantization | IVF-PQ / IVF-Flat | Find the cluster first, compare within it | `nlist`, `nprobe`, whether to use PQ |
| Trees / LSH etc. | Annoy, LSH | Space partitioning or hash buckets | Number of trees, bucket width |
| Disk/distributed | DiskANN etc. | When memory can't hold it all | Cache and I/O |

```mermaid
flowchart TB
  Q[Query vector] --> IDX[ANN index]
  IDX --> C[Candidate subset]
  C --> S[Exact rescoring]
  S --> K[top-k]
```

The metric must match embedding training: some models suit cosine/inner product, some suit L2. **Pick the wrong metric and even the best index skews.**  
ANN quality is characterized by recall: for example, Recall@10 = the overlap between the approximate top-10 and the exact top-10. Before go-live, build the curve with sampled exact scans: latency on the x-axis, Recall on the y-axis, and pick the operating point that satisfies the SLA.

Filtering (especially ACL) interacts with ANN in treacherous ways: some engines "search first, filter after," which can leave fewer than k items after filtering; others support "filter while searching." In permission scenarios you must verify that **top-k can still be filled after filtering**, and that unauthorized neighbors never leak.

---

## Worked example

**Scenario**: 800,000 policy chunks, 768 dimensions, target retrieval P95 < 40ms, Recall@10 ≥ 0.95.

| Configuration | efSearch / nprobe | P95 | Recall@10 | Notes |
|---------------|-------------------|-----|-----------|-------|
| HNSW conservative | ef=64 | 18ms | 0.97 | Common in POCs |
| HNSW aggressive | ef=16 | 9ms | 0.88 | Recall falls short |
| IVF nprobe=8 | 8 | 15ms | 0.91 | Clustering must be trained |
| IVF nprobe=32 | 32 | 35ms | 0.96 | Close to the budget |

**The permission-filtering trap**: a user can see only 5% of the corpus. If ANN fetches 20 first and filtering happens after, as few as 0–2 may remain. Countermeasures: raise the candidate multiplier, use constrained search, or partition the store by tenant so the "visible set" is itself smaller and purer.

**Rebuilds**: switching embeddings, changing dimensions, or re-chunking at scale all require rebuilding the ANN. PQ compression saves memory but costs precision; in compliance-audit settings, be wary of over-compression.

**Observability**: monitor "empty-result rate," "insufficient-candidates-after-filtering rate," "index memory," and "build time." When index building saturates the CPU, don't fight peak query traffic on the same node.

---

## Trade-offs interviewers ask about

**Q: Is ANN the same thing as a "vector database"?**  
A: ANN is a retrieval algorithm/index; a vector database is a product shape (storage, filtering, operations, multi-tenancy). Inside, the database usually implements some kind of ANN.

**Q: Can we just use exact search forever, for accuracy's sake?**  
A: For small stores (tens of thousands), yes. Once scale grows, exact search's P99 blows up first. Let the Recall-latency curve speak.

**Q: How do you talk about HNSW parameters?**  
A: Larger `efSearch` means more accurate and slower; build-time parameters affect graph quality and memory. Answering "sweep parameters on the validation set" in the field scores better than reciting defaults.

**Q: Is PQ worth it?**  
A: Turn it on when memory is tight and a small recall loss is acceptable. For high-compliance, high-accuracy Q&A, start with full-precision IVF-Flat/HNSW.

| Trade-off | Lean latency | Lean recall |
|-----------|--------------|-------------|
| ef/nprobe | Small | Large |
| Compression | PQ/scalar quantization | Full precision |
| Filtering | Post-filtering | Partitioning + constrained search |

---

## How FDEs use this in the field

Align with the customer's infrastructure team on three charts: (1) index type and memory estimate; (2) the Recall-latency curve; (3) filtering strategy and multi-tenant isolation. Keep the meeting from sinking into "let's build our own faster graph index."

In the POC, the default HNSW of a managed service or mature library is fine; spend the effort on chunking, permissions, and evaluation. Only when scale/cost proves the default index insufficient, open a dedicated tuning effort.

Before go-live, run one "exact-comparison sample": draw 1k queries, brute-force their top-10, estimate production Recall, and attach it to the acceptance package.

---

## Related notes in this knowledge base

- Same folder: `02-向量数据库`, `03-混合检索Hybrid-Search`, `05-重排与两阶段检索`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Interview: `6.什么是embedding语义搜索.md`, `7.点积是注意力机制与嵌入向量中的相似度得分.md`

---

## How to run a parameter sweep

1. Sample 1k–5k queries (or use the eval set)  
2. Compute exact top-10 on the subset (brute force, or a high-parameter ANN approximation as ground truth)  
3. Sweep efSearch/nprobe and plot the Recall–latency curve  
4. Pick the highest-Recall point that meets the P95 budget  
5. Freeze it into configuration; changes go through review  

## A reminder on rough memory estimates

Graph indexes are often larger than the raw vectors. At ten-million scale, full-precision high-dimensional vectors can approach hundreds of GB of memory. When the talk turns to "hundreds of millions of vectors," get the infrastructure team's memory bill first, and discuss algorithm buzzwords after.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. What components does a minimal viable implementation need?  
3. Which three go-live gate metrics?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to an FDE's daily work than merely bookmarking the article.

---

## References and sources

- Original synthesis: ANN's role in enterprise RAG, its metrics, and filtering traps (this note)  
- Malkov & Yashunin — HNSW  
- Jégou et al. — Product Quantization  
- FAISS / ScaNN / tuning manuals for the various vector databases (implementation-oriented)
