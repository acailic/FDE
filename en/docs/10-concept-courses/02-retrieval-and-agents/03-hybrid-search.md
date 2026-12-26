<!-- en-source: docs/10-概念课程/02-检索与Agent/03-混合检索Hybrid-Search.md sha256:a201106015b01a6e16f438c09edd21e1291f88b2949d90b62e94b85ffaff5d75 -->
# 03 · Hybrid search

## Intuition in one sentence

**Keywords get IDs exactly right; vectors understand meaning** — enterprise retrieval defaults to using both together, then fusing the two result lists into one candidate set.

---

## Intuition

Vector search is good at "finding it even when phrased differently": the user says "how do I send something back," the document says "7-day no-questions-asked returns," and the vectors may still sit close together. BM25/keywords are good at strings that **must match literally**: order numbers, SKUs, statute article numbers, error codes, contract numbers. Vector-only, proper nouns get shredded by tokenization or drowned in synonym noise and are easily missed; keyword-only, colloquial phrasing and synonym paraphrases never line up with formal document language.

Common production shapes of hybrid search:

1. **Parallel dual-path**: under the same filters, fetch vector top-N and BM25 top-N simultaneously  
2. **Score fusion**: RRF (Reciprocal Rank Fusion) or a weighted sum after normalization  
3. **Metadata pre-filtering**: trim the corpus by permission, tenant, product line, and time window first, then search both paths  
4. **Optional rerank**: the fused candidates get fine-ranked by a cross-encoder, producing the top-k that goes into the LLM  

```mermaid
flowchart TB
  Q[Query] --> F[Permission and scope filtering]
  F --> V[Vector search]
  F --> B[BM25 / keywords]
  V --> M[Fusion: RRF / weighted]
  B --> M
  M --> R[Optional rerank]
  R --> C[Context assembly]
```

| Fusion method | Intuition | Fits | Watch out |
|---------------|-----------|------|-----------|
| RRF | Looks mainly at each path's rank | The robust default starting point | `k` is often set to 60 |
| Weighted score | `α·vec+(1-α)·bm25` | When the business clearly favors one side | Score scales must be normalized first |
| Cascade | Narrow with keywords first, then vectors | Strong exact constraints | An empty keyword result breaks the chain |
| Learned fusion | Train weights on clicks/annotations | Mature systems with logs | Hard cold start |

"Hybrid" is not a silver bullet: when both paths recall poorly, fusion just stirs the bad results together; `α` and each path's `N` must be tuned on a **properly split eval set**, not by gut feel. Also deduplicate: when the same `chunk_id` appears in both paths, keep only one copy, so duplicated context doesn't eat the window.

Relation to "multi-query rewriting": rewriting generates multiple queries and retrieves for each — a separate axis for improving recall. It can stack on top of hybrid, but latency and cost rise, and you need a degradation path per your SLA.

---

## Worked example

**Scenario**: an internal IT knowledge assistant whose corpus holds troubleshooting manuals, error-code tables, and colloquial FAQs.

| Query type | Vector-only, typical behavior | BM25-only, typical behavior | After hybrid |
|------------|-------------------------------|-----------------------------|--------------|
| `how to handle ERR-5042` | Generalizes to other "timeout-class" errors | Hits the code-table entry exactly | BM25 contributes the key hit |
| "My network keeps cutting in and out" | Hits "troubleshooting intermittent packet loss" | Keywords sparse, ranking unstable | Vector contributes the main hit |
| "Check the liquidated damages in contract CT-2026-088" | May drift to other liquidated-damages clauses | Anchors the contract-number paragraph | The two paths complement each other |
| "Make my computer faster" | Hits the performance-optimization FAQ | "Computer" and "faster" are too generic | After fusion, rerank cleans it up |

**RRF computation intuition**: for each document, `score = Σ_i 1/(k + rank_i)`. A document ranked 1 on the vector path and 5 on the BM25 path can still outrank a document that ranks 2 on only one path. This explains why hybrid rescues genuinely relevant items that are "strong on one path, middling on the other."

**How to split the evaluation**: don't report a single average hit@5. Cut it at least two ways —

- **Exact-string subset** (numbers, SKUs, statute article numbers)  
- **Semantic-paraphrase subset** (synonyms, colloquial phrasing, missing subjects)  

Then add a third cut: "still correct after permission filtering." In the POC stage, no fewer than 20 questions per category, or you cannot decide on α or whether to adopt RRF.

**Rough latency math**: with both paths running in parallel, end-to-end retrieval ≈ max(vector, BM25) + fusion (usually <5ms) + optional rerank. The real budget killers are usually the embedding and the rerank, not the fusion function itself.

---

## Trade-offs interviewers ask about

**Q: If you have reranking, why still go hybrid?**  
A: Reranking only works on the candidate set; if a document was never retrieved, no cross-encoder is strong enough to see it. Hybrid improves **recall coverage**; reranking improves **the order in which items enter the context**.

**Q: How do you set α? RRF or weighted?**  
A: Without annotations, prefer RRF — fewer parameters to tune. With a validation set, sweep α∈[0.2,0.8]; catalog-style, code-heavy businesses skew α low (toward keywords), consultative colloquial businesses skew α high.

**Q: How large should each path's top-N be?**  
A: Commonly 30–50 per path, truncated to 50–100 after fusion for reranking. N too small hurts recall; too large wastes rerank and window.

**Q: Does hybrid replace GraphRAG?**  
A: No. Hybrid solves "literal vs. semantic"; the graph solves "multi-hop entity relations." Go hybrid first, then let bad cases decide whether you need the graph.

| Dimension | Lean simple | Lean performance |
|-----------|-------------|------------------|
| Paths | Vector only | Vector+BM25+multi-query |
| Fusion | RRF | Business rules+learned ranking |
| Filtering | Post-filtering | Pre-filtering+audit |
| Fallback | One path fails, everything fails | A degraded single path still returns |

---

## How FDEs use this in the field

When demoing a retrieval comparison to a customer, prepare **two sets of queries**: one of error codes/contract numbers, one fully colloquial. Switch between "vector only / keywords only / hybrid" live and project the top-5 lists. Customers usually reach the "we want hybrid" conclusion themselves within 3 minutes — far more effective than explaining the cosine formula.

Delivery checklist:

1. Does the search stack support hybrid natively (OpenSearch, some vector DBs, a self-built fusion layer)  
2. Unified `chunk_id` / `doc_id`, so fusion can deduplicate and trace  
3. Logs record each path's hits and the final fused score, so bad cases can be attributed  
4. The eval set carries explicit question-type labels (exact / semantic / acl)  
5. Confirm with the permission team: filtering happens before fusion and treats both paths identically  

State it in the scope document: the POC defaults to hybrid + RRF; whether to add reranking is a separate milestone with its own latency budget.

---

## Related notes in this knowledge base

- Same folder: `01-RAG检索增强生成`, `02-向量数据库`, `12-TF-IDF与BM25`, `05-重排与两阶段检索`, `22-查询改写扩展与HyDE`  
- Delivery practice: [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Interview cross-reference: `docs/09-面试题/1.LLM和AI基础/13.rag搜索准确性.md`

---

## Fusion implementation details

**RRF pseudocode intuition**: for each path's ranked list, accumulate `1/(k+rank)`, sort by total score, then truncate.  
**Weighted fusion**: first min-max or z-score normalize each path's scores, then multiply by α. Raw scores from different engines are not comparable — the main cause of weighted-fusion failures.

**Deduplication**: after fusion, deduplicate by `chunk_id`; for near-duplicates, use a title + first-64-characters fingerprint.  
**Explainability**: keep `from_vector_rank` and `from_bm25_rank` in the logs, or bad cases cannot be attributed.

## When not to go hybrid

- Corpus is pure numeric tables and queries are almost all codes → strengthen the keyword analyzer first  
- Latency is extremely sensitive and a single path already meets the target → don't add paths for architectural elegance  
- Both paths share bad chunking → fix the chunking first; fusion cannot rescue structural errors  

---

## References and sources

- Original synthesis: why hybrid search is the default in enterprise RAG, fusion methods, and how to split the evaluation (this note)  
- Cormack, Clarke, Buettcher — work on Reciprocal Rank Fusion  
- Elasticsearch / OpenSearch Hybrid Search official documentation  
- For this knowledge base's productionization thinking, see [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
