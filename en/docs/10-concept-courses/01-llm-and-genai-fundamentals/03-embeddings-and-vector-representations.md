<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/03-Embedding与向量表示.md sha256:0e6f169a80089f9bee03499656c0895ee2951adc3b2934b15451d9f7a242683a -->
# Embeddings and vector representations

One-sentence intuition: an embedding turns text (or images, audio) into vectors you can measure distance over, turning "close in meaning" into "close in space" — it is the foundation of semantic retrieval and clustering, not the generator of the answer itself.

## Intuition

**Embedding** is a map \(f(x) \rightarrow \mathbb{R}^d\): it compresses discrete objects into fixed-dimensional real-valued vectors. The training objective usually makes semantically similar samples closer under some similarity measure (cosine, dot product, L2).

Common roles in GenAI systems:

| Use | Approach | Watch out |
|-----|----------|-----------|
| Semantic retrieval | nearest neighbors of query and doc in one space | asymmetric dual-encoder vs symmetric |
| RAG | recall candidates, then hand them to the LLM | if recall is poor, no amount of generation saves you |
| Clustering/dedup | vector distance thresholds | thresholds are domain-dependent |
| Routing/guardrails | intent classification with vectors | less explainable than rules |
| Cache keys | hits on semantic similarity | see the "semantic caching" note |

**Dot product / cosine** shows up in retrieval scoring and is also a cousin of Q·K in attention — both are geometric stories about "degree of alignment", but with different training objectives and scales; don't conflate the two.

```mermaid
flowchart LR
  Q[user question] --> E1[Query Encoder]
  D[document chunk] --> E2[Doc Encoder]
  E1 --> VQ[query vector]
  E2 --> VD[doc vector store]
  VQ --> ANN[ANN neighbor search]
  VD --> ANN
  ANN --> TOP[top-k chunks]
  TOP --> LLM[generation model]
```

The dimension \(d\) (e.g. 384/768/1024/3072) affects storage and speed; higher dimensions are not automatically better — it depends on the model and the fine-tuning data.

## Worked example (numbers/scenarios)

**Scenario: an enterprise wiki RAG**

- Corpus of 500,000 chunks, 500 tokens per chunk on average, embedding model outputs 768-dim float32.  
- Rough storage estimate: \(5\times10^5 \times 768 \times 4\) ≈ 1.5 GB (index structures not included).  
- Switching to int8 quantization cuts the footprint to about 1/4; recall needs regression testing.

**Asymmetric retrieval**: when questions are short and documents long, a dual-encoder trained on "question–passage" pairs usually beats forcing the same sentence-embedding model onto the job. If you only have a generic symmetric model, embed document title + summary instead.

**Numeric intuition for failure modes**: when Recall@5 = 60%, no matter how "smart" the downstream LLM is, end-to-end accuracy can hardly stably exceed that ceiling (unless the model fills gaps from parametric memory — which brings in hallucination and staleness risks).

## Trade-offs interviewers ask about

1. **Generic embeddings vs domain fine-tuning**  
   - Generic: faster to ship.  
   - Fine-tuned/domain models: steadier on proper nouns and internal codenames, but they need maintenance and version alignment.

2. **Sparse retrieval (BM25) vs dense vectors vs hybrid**  
   - BM25: strong on exact keywords, SKUs, error codes.  
   - Vectors: strong on paraphrases.  
   - Hybrid + reranking: the default answer for most production systems.

3. **Chunk size**  
   - Too short: missing context; too long: noisy, and the vector "averages away" the topic.  
   - Common practice: grid-search from 200–800 tokens, evaluated on a business query set.

4. **Similarity thresholds for caching/dedup**  
   - Too high: hits you should get don't; too low: wrong answers get reused. Thresholds must be tiered by intent.

## How FDEs use this in the field

- Ship the **eval set** first (50–200 real question phrasings), then talk about model brands.  
- Bind the index to the embedding model version; switching models = re-embedding everything — write it into the runbook.  
- Force hybrid retrieval for "ID/error-code/exact proper noun" queries, so pure vectors don't crash the result.  
- Monitor: empty-recall rate, manual thumbs-down, top-1 document click-through rate.  
- Explain to customers: embeddings handle "finding it", the LLM handles "saying it clearly" — read the two stages' metrics separately.

## Related notes in this knowledge base

- Concepts: [05 attention and self-attention](./05-attention-and-self-attention.md), [12 fine-tuning vs RAG vs prompt](./12-fine-tuning-vs-rag-vs-prompt.md), [28 prompt caching and semantic caching](./28-prompt-cache-and-semantic-cache.md)  
- Interview questions: [6. what are embeddings and semantic search](../../09-interview-questions/1-llm-and-ai-fundamentals/6-embeddings-and-semantic-search.md), [7. the dot product as the similarity score in attention and embedding vectors](../../09-interview-questions/1-llm-and-ai-fundamentals/7-dot-product-as-similarity-score.md), [13. RAG search accuracy](../../09-interview-questions/1-llm-and-ai-fundamentals/13-rag-search-accuracy.md)


## Going deeper: indexing, reranking, and evaluation

### Dual encoders and interactive reranking
The recall stage chases recall and speed (ANN); the rerank stage can score candidates with a cross-encoder or a small LLM to raise precision. Typical funnel:
1. BM25 + vectors, 50 each;
2. fuse down to 30;
3. rerank down to 5;
4. hand over to the generation model.

Reranking is expensive, so run it only over the candidate set — that is the key to cost control.

### Versioning and drift
Once documents are updated, old vectors become a "lying index". You need:
- a `content_hash` per document;
- incremental re-embedding on change;
- query-side monitoring of "clicked-then-negative" feedback.

### Multimodal vectors
A unified image-text space enables image-to-text search. But in enterprise document scenarios, OCR text vectors are often steadier than "whole-image vectors". Decide the task first, then pick the modality.

### Negatives and hard samples
When fine-tuning embeddings, random negatives are too easy, and the model never learns to tell near-synonym policies apart. Mine hard negatives instead (different clauses of the same product).

### Go-live gate metrics
- Recall@k, nDCG
- empty-result rate
- latency P95 (including ANN)
- correlation with business accuracy (end-to-end)

Without gates, "swapping in a trendier embedding model" is often busywork.

## Going deeper: when to fine-tune the embedding model

When internal codenames, SKUs, and fault codes interfere with each other in a generic space, or paraphrased questions fail to recall, consider in-domain contrastive fine-tuning. Before fine-tuning, make sure you have:
- query–good document–bad document triples;
- isolation from generation-model evaluation;
- acceptance of the full re-embedding cost.

If the problem is only "poor exact keyword matching", adding BM25 first is usually cheaper than fine-tuning.

## Recap

Embeddings are responsible for finding, not for writing it correctly. Hybrid retrieval, reranking, versioned indexes, and evaluation gates are the minimal loop with which an FDE turns "semantic search" into an operable system.

## References and sources

- Original synthesis: the retrieval–generation division of labor and production trade-offs.  
- Reimers & Gurevych, *Sentence-BERT*, 2019.  
- Karpukhin et al., *Dense Passage Retrieval (DPR)*, 2020.  
- Facebook AI / community Faiss, and the public documentation of cloud vector databases.
