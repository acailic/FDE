<!-- en-source: docs/09-面试题/1.LLM和AI基础/7.点积是注意力机制与嵌入向量中的相似度得分.md sha256:20ce11b75edcf04b1e89d7bbfe5d4e80704263c1dea0efb75ee46f84e280f01c -->
# Why is the dot product the similarity score in attention and embeddings? When do you need to normalize to get cosine similarity?
The same operation both computes attention scores and ranks RAG retrieval results. Only when you truly understand what the dot product measures — and when its magnitude term quietly wrecks your retrieval — can you tell apart a pipeline that works from one whose results are inexplicably bad.

> **In one sentence:** the dot product blends direction and magnitude ($a \cdot b = |a||b|\cos\theta$); cosine similarity keeps only direction. The metric must match how the embedding model was trained: with normalized vectors, dot product and cosine similarity are equivalent; raw dot product on un-normalized vectors lets magnitude (essentially vector length) distort the ranking.

![Dot product vs. cosine similarity](../../../../docs/09-面试题/1.LLM和AI基础/dianji.png)

---
$$\cos\theta = \frac{a \cdot b}{|a||b|}$$
Keeps only direction; unaffected by vector length

$$a \cdot b = |a||b|\cos\theta$$
The result grows as magnitude grows

> Attention uses the raw dot product; normalize first and what you get is cosine similarity.

## How to understand this question
Start from what the dot product actually computes, then connect its two applications: attention scores inside the model, and similarity ranking in a vector database. What the interviewer is probing: do you treat the similarity metric as a deliberate choice, or as a default copied straight from a tutorial? A strong answer ties the metric choice to the embedding model's training objective — whether to use dot product or cosine similarity is decided by how the model was trained, not by personal preference.

### Strong reference answer
The dot product of two vectors equals the product of their magnitudes times the cosine of the angle between them: $a \cdot b = |a||b|\cos\theta$. It therefore carries two kinds of information: **direction** (whether the vectors point the same way — whether the semantics align) and **magnitude** (each vector's own length). Cosine similarity divides by both vectors' norms, discarding magnitude and keeping direction only. That is the core difference between the two.

Inside the model, attention computes token scores with the **scaled dot product** of the query and key vectors: $QK^{T}/\sqrt{d_k}$. The scaling is crucial: without dividing by the square root of the head dimension, dot products of high-dimensional vectors grow large, pushing softmax toward a near one-hot state and killing gradients. Attention uses the dot product here because magnitude is meaningful: the model learns to make some signals “louder”.

For retrieval, which metric to use depends on your embedding model. Many modern embedding models (OpenAI's embeddings, most sentence-transformers, Cohere Embed) are trained to output normalized vectors — every vector has length 1. When all magnitudes are 1, **dot product is equivalent to cosine similarity**: the two produce identical rankings, and maximum inner product search (MIPS) is just a more efficient implementation of the dot product. That is why many vector indexes offer inner product as the fast path for normalized vectors; different products ship different defaults (Chroma, for example, defaults to squared L2 distance), so verify that the metric configured on your index matches your embedding model instead of assuming.

A 2D example makes the disagreement between the two metrics visible (real computed values here, not a sketch). Query $q = [1, 0]$. Document $d_1 = [0.9, 0.4]$, almost the same direction, norm 0.985. Document $d_2 = [2.0, 2.0]$, at a 45-degree angle but very long, norm 2.83 — the kind of vector verbose, generic chunks often produce. Raw dot products: $q \cdot d_1 = 0.9$ and $q \cdot d_2 = 2.0$, so the direction-mismatched document outscores the good one on length alone. Cosine similarity: 0.914 for d1 versus 0.707 for d2, and the direction-matched document ranks higher. The same three vectors, completely opposite rankings — the only variable is whether magnitude is allowed to participate in scoring. At 1536 dimensions across millions of chunks, this becomes a production bug.

The pitfall: raw dot product on un-normalized embeddings. Magnitude leaks into the score, and magnitude usually correlates with token count and word frequency — the longer and more generic the document, the higher it scores regardless of relevance. Symptom: your RAG system keeps returning the same few verbose chunks. Fix: normalize the embeddings (once normalized, dot product and cosine agree), or just use cosine similarity. The reverse also holds: if your model was trained on a raw inner-product objective, normalizing discards signal the model was meant to keep.

The one-line rule: **the metric must match the model's training objective**. Most mainstream models today are trained with a cosine objective — use cosine similarity (or normalized dot product); use raw inner product only when the model itself was trained on a raw inner-product objective.

---
### Follow-up questions the interviewer often asks
- **Why does attention divide by $\sqrt{d_k}$ to scale?**: to keep the variance of the dot product stable as dimensionality grows, preventing softmax saturation and dead gradients.
- **Cosine similarity and normalized dot product rank identically — why choose between them at all?**: on unit vectors the rankings match; inner product computes faster, and MIPS indexes like FAISS and ScaNN are optimized for it, so we store normalized vectors and score with dot product at retrieval time.
- **Why does retrieval keep returning long documents first?**: the embeddings are un-normalized and magnitude dominates the similarity score; fix by normalizing the vectors or switching to cosine similarity.
- **When should you use Euclidean distance instead of cosine?**: when the vectors' absolute positions matter, not just the angle; for normalized vectors, L2 distance and cosine similarity are monotonically related, so the ranking barely changes.

### Common mistakes
- “Always use cosine similarity”: cosine is the safe default; but when vectors are already normalized, cosine and dot product give the same result and cosine is slower to compute; and for models trained on an inner-product objective, using cosine can even be wrong.
- Mixing metrics between indexing and query time, or normalizing on only one side; this silently poisons every similarity score.
- Ignoring the attention scaling factor and hand-waving its effect on softmax; interviewers at major labs care about this.
- Treating magnitude as noise. In attention, magnitude is a valid learned signal; in retrieval it is usually noise. Telling the two contexts apart is the point.

## Key takeaways
- Dot product = direction × magnitude; cosine similarity removes magnitude and keeps direction only.
- On normalized vectors the two give identical rankings; so store normalized vectors and score retrieval with the cheaper dot product.
- In attention, magnitude is a valid learned signal; in retrieval it is generally noise — long chunks scoring high is the classic problem un-normalized vectors cause.

# Editor's note
Lead with the core point: **which similarity metric to use is decided by how the embedding model was trained, not by personal preference**. So “always use cosine similarity” is a copied default, not a carefully analyzed choice.

A very common pitfall: **retrieval keeps returning overly long chunks — why?**
The root cause is un-normalized vectors, where magnitude correlates with the text's token count. Some engineers never investigate normalization, the underlying problem, and reach for a reranker instead — which reveals they have never debugged this retrieval pipeline end to end.

A practical diagnostic to add: if you suspect un-normalized vectors are biasing retrieval toward long chunks, just plot the L2 norms of all stored embeddings.
- If the norms cluster tightly around 1.0: the model's outputs are already normalized, and the long-chunk bias comes from somewhere else (chunking strategy, BM25 fusion weights, and so on);
- If the norms swing wildly with chunk length: this is your problem.

Two lines of numpy settle it; otherwise everyone slides into the cargo-culting of rerankers.

---
### Key term notes
1. embedding model
2. un-normalized vectors
3. magnitude: the vector's norm (length)
4. token count
5. reranker
6. normalization bug
7. L2 norms
8. cargo cult: cargo-cult programming — doctrinaire development that blindly applies tools without understanding the underlying principles
9. chunk: text chunk / slice (the fragment a document is split into in RAG)
