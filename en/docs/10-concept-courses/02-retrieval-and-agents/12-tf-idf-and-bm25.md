<!-- en-source: docs/10-概念课程/02-检索与Agent/12-TF-IDF与BM25.md sha256:0b64db6b5562cec6ceee197e8d544116aa0be7136a1d6a75c442ca07774e6e45 -->
# 12 · TF-IDF and BM25

## One-line intuition

**Check whether words appear and how often, and penalize the filler words that show up in every document** — classic sparse retrieval, still half of hybrid retrieval today.

---

## Intuition

Before deep-learning vectors went mainstream, sparse retrieval dominated search engines. TF-IDF and BM25 are still worth an FDE understanding because: (1) a large share of enterprise exact-string questions rely on them; (2) they are explainable; (3) they complement vectors.

**TF-IDF intuition**:

- TF (term frequency): the more often a word appears in a document, the more likely it is relevant  
- IDF (inverse document frequency): the more documents a word appears in, the less it discriminates (a stopword like `的` is worthless, `ERR-5042` is powerful)  

**BM25**: saturates TF (a word appearing 20 times isn't much stronger than 5 times) and normalizes by document length; in practice it is usually more robust than raw TF-IDF. The parameters `k1` and `b` control term-frequency saturation and the length penalty.

```mermaid
flowchart LR
  Q[Query terms] --> T[Tokenization / analyzer]
  T --> I[Inverted index]
  I --> S[BM25 scoring]
  S --> Rank[Ranked list]
```

Compared with vectors:

| Dimension | BM25 | Dense vectors |
|------|------|----------|
| Matching | Lexical / term-based | Semantic |
| Cold start | No embedding training needed | Needs a model |
| Proper nouns | Strong | Depends on tokenization and training |
| Paraphrases | Weak | Strong |
| Explainability | High | Lower |

Chinese tokenization, synonym dictionaries, pinyin handling, and case normalization massively affect BM25 quality — "engine configuration" is often the thing to check first, before "swapping the embedding model".

---

## Worked example

**Example**: the query "returns 7 days".

- Document A: mentions "returns" many times, but describes the logistics process of shipping goods back to the warehouse  
- Document B: mentions "7-day no-questions-asked returns" once  

Raw TF may favor A; BM25 plus better synonym analysis (7 / seven days) is what could lift B. Fuse with vectors on top, and even the colloquial "can I return it within a week?" gets rescued.

**The inverted index**: term → document list. That's why BM25 is fast. When an enterprise knowledge base updates, update the inverted index incrementally and align with the freshness policy of the vector index (see note 25).

**Analyzer experiments**: on the same eval set, compare MRR across "standard tokenization / fine-grained tokenization / adding business synonyms", and write the results into the POC.

---

## Trade-offs interviewers ask about

**Q: With embeddings, do you still need BM25?**  
A: In enterprise settings, mostly yes. Especially for IDs, model numbers, legal clauses, and proper names of people.

**Q: Do BM25 parameters need tuning?**  
A: Defaults usually work; tune `b` only when document length variance is extreme. Fix the analyzer and synonyms first instead of mystical parameter tuning.

**Q: What about sparse vectors (such as SPLADE)?**  
A: Between classic BM25 and dense vectors; treat it as an advanced step — get the classic two-path hybrid working before considering it.

| Trade-off | BM25 only | Vectors only | Hybrid |
|------|---------|--------|------|
| Exact strings | Good | Unreliable | Good |
| Semantics | Poor | Good | Good |
| Operations | Familiar | New | Middle |

---

## How FDEs use this in the field

Explain to customers with a two-way demo: "searching an error code vs. searching a colloquial symptom". Align with the search platform team on who maintains the index analyzer, synonyms, and stopwords.

Label the eval-set questions that need `needs_exact_match=true` and specifically regression-test whether the BM25 path got switched off.

---

## Related notes in this knowledge base

- Same directory: `03-混合检索Hybrid-Search`, `01-RAG检索增强生成`, `22-查询改写扩展与HyDE`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)

---

## Analyzers and the business dictionary

BM25's ceiling is often set by the analyzer:

- **keyword** sub-fields for domain names, model numbers, and error codes  
- Synonyms: `退货,退换,return`  
- Over-aggressive stopword lists hurt recall (think twice before removing `不` and `无`)  
- Case and full-width/half-width normalization for mixed Chinese-English queries  

Bring dictionary maintenance into the operations mechanism — manage synonyms the way you manage the knowledge base, not as one-time configuration.

---

## Practice and self-check

After reading this note, try answering with your own project:

1. If you don't build this capability, what are the failure modes?  
2. What components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency interact?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking articles.

---

## References and sources

- Original synthesis: where TF-IDF/BM25 stand in modern RAG (this note)  
- Robertson / Zaragoza — the classic BM25 literature  
- Elasticsearch documentation for the BM25 similarity module
