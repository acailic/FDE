<!-- en-source: docs/09-面试题/2.RAG和Agent系统/7.设计混合检索.md sha256:f76deb1afe937c5b33e39ac6118394b2d83016da08f2fe739fc9b998bfc00cd2 -->
# Design a hybrid retrieval stack: BM25, vector retrieval, and a reranker. What does each stage fix or solve?
A retrieval design interview question with a precise scoring rubric: the candidate must explain clearly what each stage solves and what it costs in latency. The content includes reciprocal rank fusion (RRF) details, plus the latency budget the interviewer will ask about.

**In short:** run BM25 and dense retrieval in parallel to maximize recall, fuse the two ranked lists with RRF, then rerank the fused candidate shortlist with a cross-encoder to improve precision. Justify each stage's existence with an ablation table and an explicitly stated latency budget.

---
## How to approach it
Build the whole thing as a funnel where each stage has one job: the recall stage (BM25 + dense retrieval, running in parallel, casting a wide net for candidates), then the precision stage (the reranker, reordering what was fetched). For every stage, be ready to answer: what problem it solves, what it costs, and how you measure its contribution.

## Strong reference answer
**Stage 1a: BM25 on an inverted index**
What it solves: exact identifiers (SKU-88210), error codes, names, acronyms, and rare in-domain jargon the embedding model has never seen.
Cost: at enterprise scale on Elasticsearch/OpenSearch, effectively free (under 10 ms).
Failure mode: vocabulary mismatch — a paraphrased query misses the target entirely.

**Stage 1b: dense retrieval (embedding search over an ANN index, HNSW)**
What it solves: paraphrases, synonyms, conceptual queries, cross-language matching.
Cost: one embedding call plus an ANN lookup of roughly 10-50 ms.
Failure mode: “looks relevant, is wrong” — a semantically similar chunk where the critical detail is off (wrong year, wrong customer, wrong version).

---
## Fusion: take the top 50-100 results from each leg and merge them with RRF
Scoring formula: document score = $\sum 1/(60 + rank)$.
RRF needs no score calibration (BM25 scores and cosine similarity belong to two utterly incomparable scales), which is why in production it beats weighted-sum fusion, which has to be tuned per corpus.

![Hybrid retrieval](../../../../docs/09-面试题/2.RAG和Agent系统/huanhejiansuo.png)

> Diagram: hybrid retrieval, and what each stage solves
1. The query (one piece of text carrying several intents)
2. Two retrieval legs run in parallel: BM25, dense ANN retrieval
> Note: BM25 handles exact terms; dense retrieval handles paraphrases. Each one's failure mode is precisely the other's strength.
3. Take the top 50-100 from each leg — recall first, precision later
4. Fuse with RRF: rank-based, no calibration
> Score example: BM25-only rank 1: about 0.0164; dense-only rank 3: about 0.0313. A result hit by both legs scores almost double; chunks endorsed by both retrievers are almost never junk.
5. Cross-encoder rerank: reads the query and the document together

> Flow-diagram notes
Step 2 is drawn as one box because the two legs run simultaneously, not serially. Everything before step 4 optimizes recall; from step 4 on, precision.

### How RRF works in practice
Take the standard constant k=60 and see what RRF actually does:
A document ranked 1st by BM25 but absent from the dense results scores $1/(60+1)≈0.0164$.
A document ranked 3rd by BM25 and 5th by dense retrieval scores $1/(60+3)+1/(60+5)≈0.0313$ — nearly double.
That is exactly the behavior you want: a chunk endorsed by both retrieval algorithms is almost never junk, while a single leg's #1 may just be a coincidental BM25 keyword hit, or a near-neighbor embedding that doesn't actually match.
The 60 in the formula is a damping constant, not a magic number: it flattens the score gap between adjacent ranks (rank 1 scores 0.0164, rank 10 scores 0.0143 — only about 15% apart), so a single leg's confident-but-wrong head result cannot dominate the merged list. The whole computation depends only on ranks and never touches raw scores, so there is no calibration to go stale when the corpus changes.

```mermaid
flowchart LR
    Query["Query<br/>query"]

    subgraph Parallel["two legs, running in parallel"]
        BM25Leg["BM25 leg<br/>BM25 retrieval leg"]
        DenseLeg["Dense leg ANN<br/>dense ANN vector retrieval leg"]
    end

    OutBM25["top 50 to 100"]
    OutDense["top 50 to 100"]

    RRF["RRF merge<br/>RRF fusion merge"]
    Fused["fused shortlist<br/>fused candidate shortlist"]
    Rerank["Cross-encoder rerank<br/>cross-encoder reranking"]
    OutRerank["top 3 to 8"]
    Gen["Context to generator<br/>context handed to the generator"]

    Query --> BM25Leg
    Query --> DenseLeg

    BM25Leg --> OutBM25
    DenseLeg --> OutDense

    OutBM25 --> RRF
    OutDense --> RRF

    RRF --> Fused
    Fused --> Rerank
    Rerank --> OutRerank
    OutRerank --> Gen
```



**Stage 2: the cross-encoder reranker (Cohere Rerank, BGE-reranker, or similar)**


Instead of comparing precomputed vectors, it scores each (query, chunk) pair jointly with **full attention**.
What it solves: recovers the fine-grained relevance that bi-encoder models lose to their inherent bottleneck.
It can tell that “terminate for convenience” in the query and “terminate for cause” in the chunk do not match.
Cost: this stage is expensive — roughly 50-300 ms to process 50-100 candidate chunks. So it only ever sees the fused candidate shortlist, **never the full corpus**.
Typical payoff: 5-15 points of NDCG / top-5 recall over fusion alone; within the whole retrieval architecture it is usually the highest-return component per hour of engineering time.

The top 3-8 chunks after reranking then go to the generator.
Total retrieval latency budget: about 100-400 ms, most of it the reranker. That latency is acceptable for chat; under a stricter latency SLA, you scale down (fewer candidates into the reranker).

Measure each stage's contribution with ablations on the golden set: run recall@10 for BM25-only, dense-only, hybrid, and hybrid + rerank, and split the comparison by query type (identifier lookups vs natural-language queries). The ablation table also doubles as the customer-facing story for why each component exists.

The latencies and gains given here are typical ranges, not guarantees: metrics vary with corpus size, hardware, candidate counts and query mix, so you should show the customer your own measured ablation data.

An ablation table roughly looks like this:



> Sample ablation table
|Configuration|Recall@10|NDCG@5|Total latency|
| ---- | ---- | ---- | ---- |
|BM25 only|0.61|0.48|<10ms|
|Dense only|0.66|0.52|40ms|
|BM25 + dense + RRF|0.73|0.57|60ms|
|BM25 + dense + RRF + cross-encoder rerank|0.74|0.68|180ms|

> Key point: RRF pulls recall up; reranking barely improves recall further but greatly improves ranking quality. Total latency budget: for chat-style applications, keep end-to-end retrieval within 200-400 ms.

---
## Questions the interviewer will ask next
**“Where does the metadata filter go?”**
Filter at the index stage (filter inside the BM25/ANN retrieval at query time), not after retrieval by discarding results. If you fetch 100 first and filter afterwards, you can easily filter out the right answer and drain the candidate pool.

**“When can you drop one of the components?”**
- If your queries are almost all natural-language concept queries with few proper nouns or identifiers, you can drop BM25;
- If your latency budget is extremely tight and cannot absorb the reranker's overhead, you can drop the reranker, but NDCG will drop noticeably.

**“How do you choose the RRF constant 60?”**
It is a tunable parameter. A larger constant de-emphasizes the head ranks — you are saying you don't trust any single leg's ordering; a smaller constant makes a single leg's #1 more likely to dominate the final result. On datasets where identifier queries work extremely well, lower it. Sweeping the parameter over an eval set completes the tuning; most teams simply keep the default 60.

**“Why not fuse scores with a weighted sum?”**
BM25 score and cosine similarity distributions drift as the corpus and queries change. Weights tuned today break when the document set changes. RRF uses only ranks and is completely immune to score-distribution drift. It is cheaper to maintain in production.

>“Where should the metadata filter sit?”
Pre-filter inside the index on both retrieval legs (BM25, dense) — by date, source, access-control ACL. **Do not post-filter**, or your top-k candidate set will be heavily depleted.

>“When can you drop the reranker?”
When the latency budget is extremely tight, or the corpus is small — taking k=5 already gives high recall.

>“What about query rewriting then?”
That is stage 0: expand acronyms, decompose multi-part compound questions. It is cheap and works well as a supplementary enhancement.

>“Can a long-context LLM replace the entire retrieval stack?”
Stuffing 100 chunks into the context inflates token cost by 10-50x and brings back the **lost-in-the-middle** problem, so the precision that retrieval buys is still very much worth it.



## Common wrong answers
1. Running serially: run BM25 first, then feed its output into vector retrieval. ❌
> Correct: run both legs in parallel, then fuse. Serializing throws away the other leg's advantage outright.
2. Adding raw BM25 scores directly to cosine similarity. ❌
> The two score scales are incomparable and cannot be added directly.
3. Applying the reranker to the whole document library instead of the shortlist. ❌
> The reranker is computationally expensive and can only run on the small candidate set produced by recall.

## Key takeaways
- Every stage has a distinct job: BM25 for exact term matching; dense retrieval for paraphrases and concept matching; the reranker for fine-grained relevance ordering.
- RRF fuses two rankings built on completely different scales with no per-corpus tuning — that is why it beats weighted sums in production.
- **Retrieve wide, rerank narrow**; you must use ablations, broken down by query type, to justify your top-k values and latency budget.

---
### Editor's note
The reranker has the worst latency-to-benefit ratio of the stages, which is why the budget follow-up is the real test of the candidate. Running a cross-encoder over 100 candidates adds tens to hundreds of milliseconds of latency. What the interviewer expects to hear is “retrieve wide, rerank narrow”, plus a clear account of why top-k is set where it is. If you simply bolt on a reranker without ever mentioning its overhead, you have described a demo, not a production system.

> Comment from the discussion

> The article treats the RRF constant (the 60 in the formula $1/(60+rank)$) as a given, but it really is a tunable knob: a larger constant de-weights the head ranks, i.e. you trust any single leg's ordering less; a smaller constant lets any single leg's #1 dominate. On corpora where BM25 is extremely precise on identifier queries, a smaller constant pays off; sweeping the parameter on the golden set is cheap, though the vast majority of teams never touch it.
