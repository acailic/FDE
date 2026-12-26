<!-- en-source: docs/09-面试题/1.LLM和AI基础/6.什么是embedding语义搜索.md sha256:684287deee51ac3adb9cc219debfbe60c17d3df1fc324a1f7a34aea5af523e8b -->
# What are embeddings? How do they enable semantic search?


> **TL;DR**: Embeddings are fixed-length vectors, and texts with similar semantics map to nearby points in the vector space. So “find related text” becomes “find nearby vectors” (usually with cosine similarity, typically implemented through approximate nearest neighbor, ANN, such as HNSW). A limitation worth stating: embeddings measure topical similarity, not content correctness or exact identifier matching, which is why production retrieval is usually hybrid.

## How to approach it
Start with the intuition (meaning turned into geometry), then the mechanics (models, dimensions, similarity metrics), and finish with the deployment details a working engineer actually touches: which model to pick, cost, failure modes. Cohere interviewers especially want you to talk about embeddings like a practitioner, not from a textbook.

## Strong reference answer
An embedding is a fixed-length vector of numbers, usually 256 to 3072 dimensions, produced by a neural network trained so that semantically similar texts land close together in the vector space. “How do I reset my password?” and “I can't log into my account” share almost no words, yet their embedding vectors are neighbors. The core idea: semantic meaning becomes a position in geometric space, and “find related text” is equivalent to “find nearby vectors”.

A simplified example makes the geometry concrete. Suppose the model has only 3 dimensions, roughly corresponding to “account trouble”, “asking for help”, and “finance” (real models have thousands of unlabeled dimensions, but the math is identical). “How do I reset my password?” might embed as `[0.9, 0.3, 0.1]` and “I can't log into my account” as `[0.8, 0.5, 0.2]`: cosine similarity 0.97 — neighbors, despite sharing no keywords. “Q3 revenue by region” embeds as `[0.1, 0.2, 0.9]`, only 0.27 similar to the password query. These values are computed from the example vectors, not invented; the point of the example is that no string matching happens anywhere — similarity is decided entirely by vector position. What a vector database does is, at heart, this vector comparison at scale.

Semantic search runs in three steps. **Indexing**: split documents into chunks, generate an embedding for each chunk, and store them in a vector index (pgvector, Pinecone, Elasticsearch, FAISS). **Querying**: embed the user query with the same model, run a nearest-neighbor search (usually cosine similarity), and pull the top-K chunks. At scale you use approximate nearest neighbor (ANN — HNSW is the most common), because exact search over tens of millions of vectors is too slow; ANN trades a little recall for orders of magnitude in speed.

```mermaid
flowchart LR
    A[Documents] --> B[Chunk]
    B --> C[Embed: model v1]
    C --> D[Vector index + ANN]
    E[Query] --> F[Embed: same model v1]
    F -->|cosine top-k| D
    D --> G[Top-k chunks to LLM]
```

> Diagram caption: DIAGRAM

## Extra points that show hands-on fluency
Embedding models are independent of generative models and far cheaper (a few tenths of a cent per thousand chunks); **the query text and the document text must be vectorized by the same model, the same version** — mixing models produces similarity scores that are completely unusable. When you change embedding models, you must re-vectorize the entire corpus, a migration cost that is easy to overlook, which is why teams pin the model version.

Being able to size a vector index out loud also signals hands-on ability. Example: 10 million chunks at 1536 dimensions with 4 bytes per float gives raw vector size = 10M × 1536 × 4 ≈ 61 GB — before the extra overhead of the ANN graph structure itself. That one line of math explains several production trade-offs: why production deployments care about vector dimensions (a 3072-dimension model doubles storage cost, and you need evidence that the quality gain is worth it); why quantization exists (quantizing to int8 or binary cuts memory 4-32x, at the price of slightly lower recall); and why once you are in the one-million to one-hundred-million vector range, “just keep it in memory” stops being viable. Interviewers rarely test this math directly, but bringing it up when large-scale scenarios come up separates the practitioner from the person who only read the textbook.

The core limitation: embeddings capture **topical similarity**, not content correctness or exact matching. Search for “2024 pricing” and you may well get a passage about “2023 pricing” — topically related, wrong answer. Embeddings are weak on exact identifiers (part numbers, error codes, names), where classic keyword search wins. That is why production retrieval is usually hybrid: vector search + BM25 keyword search + a reranker, not embeddings alone.

## Follow-up questions the interviewer will ask
- “Why cosine similarity?” Cosine measures the angle between vectors and is unaffected by magnitude, so document length cannot dominate the similarity score; many embedding models normalize their vectors, in which case cosine similarity is equivalent to the dot product.
- “How do you evaluate retrieval quality?” With a labeled [query-relevant chunk] dataset; the common metrics are recall@k and MRR; do not blindly tune chunk size or k.
- “What else are embeddings used for?” Clustering, deduplication, classification, recommender systems, anomaly detection over logs/tickets — showing this breadth earns points.
- “Same word, different meaning — java the island vs. java the programming language?” Context inside the chunk does part of the work; metadata filtering and a reranker handle the rest.

## Common misconceptions
- Explaining the math (dot products, dimensions) but unable to name a vector database, an ANN algorithm, or a rough cost: the classic way to lose points in a working-engineer interview.
- Claiming embeddings can “understand” text. Overstating the capability walks you straight into the “related but wrong” trap, and interviewers know it well.
- Forgetting that queries and documents must use the same model: a trap that has bitten real production systems and that many candidates miss.
- Thinking pure vector search is enough. Never mentioning hybrid retrieval or a reranker suggests you have never debugged a retrieval system in production.

## Key takeaways
- Embeddings turn semantics into geometry; approximate nearest neighbor (ANN/HNSW) makes large-scale retrieval feasible.
- Queries and documents must be embedded by exactly the same model and version, or every similarity score is meaningless.
- Pure vector search cannot handle exact identifiers or freshness; production retrieval is hybrid: vector search + BM25 + a reranker.



Interviewers love asking: **“why did a 2024 query retrieve a 2023 document?”** The question tests whether you understand that embeddings compute **topical similarity** — they measure neither freshness nor content correctness.

The “queries and documents must use the same model” rule is a real production incident at companies like Glean: an embedding model version was silently upgraded, retrieval relevance dropped sharply, and the problem was only fixed when someone re-indexed the entire corpus.

---
### Interview key-point breakdown
1. What the question tests
> Embeddings only judge whether the topic is related; **they do not understand time and do not verify facts**.
Query “2024 pricing” and a 2023 pricing document is topically very close, the vectors sit near each other, and it gets recalled — an inherent limitation of vector retrieval, not a system bug.



### Chinese translation (complete, literal)
**The same-model rule has a subtler trap than version upgrades: asymmetric models.**
Quite a few embedding APIs ship separate query encoders and document encoders (or require task-type prefixes). If you run queries through the document encoder, relevance quietly degrades, and nothing throws an error. Before assuming the same embedding call can serve both queries and documents, check the model card.

---
### Brief interpretation (to make this stick for the interview)
1. **Asymmetric embedding models**
    These models are distinguished at training time:
    - document encoder: encodes document chunks
    - query encoder: encodes user queries
    Both belong to the same model family, but the encoder weights differ and must not be mixed.
2. The trap: no error is raised — retrieval quality just silently degrades, which is very hard to debug.
3. Some models use one set of encoders but require a fixed task prefix in front of the text (for example `query: xxx`, `passage: xxx`); omitting it also degrades quality.
4. **Model card**: the model's official documentation, which spells out the usage rules — always read it.

> Compared with the main text's point above: earlier only [the same model + version] was stressed; this addition covers an easily missed edge case — even with the version unchanged, **the query and document encoders are themselves not the same**, and mixing them still fails.
