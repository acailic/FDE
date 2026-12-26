<!-- en-source: docs/09-面试题/2.RAG和Agent系统/3.向量搜索vs关键词搜索.md sha256:fb09d338e48e9501a32fe538b060ed85a489fbed1a5b9eb7e49e32deb42d2010 -->
# Keyword search vs vector search: what do the two actually deliver in a RAG system?
Pure vector search fails on exactly the queries enterprise users ask most often: IDs, error codes, product names. What follows reframes this concept-comparison question through failure modes, turning it into an engineering design answer.



## 03 Keyword search vs vector search: what do the two actually deliver in a RAG system?


> **TL;DR**: the two fail on different types of queries, which is why production runs both: **BM25 handles exact identifiers (IDs, error codes, names), vectors handle paraphrased questions; merge the results with reciprocal rank fusion, and put a cross-encoder reranker on top**.

### How to approach it
This looks like a concept question, but answer it through **failure modes**. The interviewer wants to confirm you have seen the failures real queries produce. Open with: “the two fail on complementary query types — that is why production systems run both retrievers.”

---

## Strong reference answer
**Keyword search (BM25 / lexical retrieval)**: scores by term overlap combined with IDF weighting. It excels at exact matching: it precisely hits queries containing identifiers (`INV‑20419`, error code `0x80070057`), product and person names, rare technical terms, and quoted phrases.
Its weakness is vocabulary mismatch: for the query “how do I get a refund”, if the document title says “refund policy”, the match fails because no terms overlap; it has no understanding of meaning at all.

**Vector search**: maps the query and the chunks into the same vector space and ranks by cosine similarity. It is strong on paraphrase, synonyms and cross-language matching, delivering semantic recall.
Its failure mode is subtler and more damaging: it returns results that are “topically related but wrong”. You query 2024 pricing and get a chunk with 2023 pricing, or a topically related passage from another customer's contract. That is because embeddings compress away exactly the details that distinguish things: numbers, version numbers, entity names — precisely what lexical retrieval preserves. And on rare terms the embedding model never saw in training, vector retrieval degrades sharply.

Both failure modes follow from how each method works. They are not fixable bugs — they are inherent properties of the mechanisms themselves. That is also the argument for why running both retrievers is not “hedging your bets” but an architectural necessity.

So the engineering answer is hybrid retrieval: run BM25 and dense vector retrieval in parallel, merge the two result sets with **reciprocal rank fusion (RRF)** or weighted score merging; ideally, send the merged top-k results into a cross-encoder for reranking. Each covers the other's weakness: BM25 nails the exact-match queries that vectors blur, and vectors handle the natural-language paraphrase queries BM25 cannot cope with.

> Flow logic:
> Query → two parallel legs: the BM25 leg and the vector leg → RRF merge → cross-encoder rerank → output top-k context


```mermaid
flowchart TD
    Query["Query<br/>query"]
    BM25["BM25 leg<br/>BM25 retrieval leg"]
    Vector["Vector leg<br/>vector retrieval leg"]
    RRF["RRF merge<br/>reciprocal rank fusion merge"]
    Rerank["Cross encoder rerank<br/>cross-encoder reranking"]
    Output["Top k context<br/>top-k context results"]

    Query --> BM25
    Query --> Vector
    BM25 --> RRF
    Vector --> RRF
    RRF --> Rerank
    Rerank --> Output
```


Engines such as Elasticsearch, OpenSearch, Vespa and Qdrant support both retrieval modes natively, so the cost of landing hybrid retrieval is low. A reference point from real enterprise deployments: with either method alone, `recall@10` on mixed query logs is only about 60-75%; with hybrid retrieval plus a reranker, recall typically reaches 85-90%.

If the enterprise corpus allows only one retrieval method, say so explicitly: leading with lexical retrieval and adding vectors second is the safer bet. Enterprise queries are full of person names, IDs and error codes. This is also Glean's publicly stated position on enterprise search.

### How the two methods perform across query types

| Query type | BM25 (keyword search) | Vector search (semantic search) |
|---|---|---|
| Exact ID / error code | Hits precisely on exact term overlap | Blurs away the distinguishing numbers and version numbers |
| Paraphrased queries | Misses on vocabulary mismatch | Supports synonyms and cross-language matching |
| Rare technical terms | Achieves exact matching | Degrades on terms the model has never seen |
| Out-of-distribution terms | Preserves the source text verbatim | Degrades on terms outside the model's training data |

### Follow-up questions interviewers ask
1. **“How do you merge the scores of the two retrievers?”**
RRF needs no score calibration and is the default; weighted fusion needs a labeled dataset to train the weights.
2. **“When is pure vector search enough?”**
A FAQ knowledge base with homogeneous content, where most queries are synonymous paraphrases.
3. **“What about filter conditions, then?”**
Metadata filters (time, source, access-control ACL) apply to both retrievers at once and are often the real key to solving the problem.
4. **“How do you prove hybrid retrieval benefits the business?”**
Split the eval set by query type and look at recall per type; do not report one blended metric.

### Common misconceptions
Explaining only how the two retrievers work and never mentioning failure modes: that is the difference between book knowledge and someone who has actually built retrieval systems.
Claiming vector search is strictly better than keyword search (preaching “embeddings understand semantics”); an interviewer from a search background will immediately test you with an ID query.
Skipping the reranker: reranking is the highest-leverage quality improvement in the entire retrieval pipeline.

### Key takeaways
- BM25 excels at exact term matching; vector search excels at paraphrases. Their failure scenarios are complementary, so deploy both.
- Merge with RRF (no score calibration needed), then add a cross-encoder reranker — the biggest quality gain for the least cost.
- When validating the benefit, break the metrics down by query type instead of reporting one blended recall number.

---

### Editor's note
Strong answers almost always land on “use both”; what really separates candidates is the follow-up: how do you merge two ranked lists built on completely different scoring systems? Prefer reciprocal rank fusion over forcing cosine similarity and BM25 scores through a normalization. That choice proves you have actually shipped hybrid retrieval, not just read about it.


> The strong answer is hybrid retrieval, with both running together. Vector search catches semantics; keyword search catches the exact terms embeddings blur away: person names, error codes, product SKUs. Understanding how each covers the other's blind spots is the core of the question.
