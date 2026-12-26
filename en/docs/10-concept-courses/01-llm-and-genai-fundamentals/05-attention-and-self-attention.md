<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/05-Attention与Self-Attention.md sha256:a1a00a55bf058e2b31892f2ccb7193a7ea2b16e5d7a990b2d10c560e7ddc2fd5 -->
# Attention and self-attention

One-sentence intuition: attention aligns queries with keys, then weights the values, deciding whom each position should listen to; in self-attention, Q/K/V all come from the same sequence.

## Intuition

The computational skeleton of **attention**:

\[
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
\]

- **Query (Q)**: what am I looking for.  
- **Key (K)**: what labels I have available to align against.  
- **Value (V)**: the content actually mixed in after alignment.  
- \(\sqrt{d_k}\): the scaling, preventing oversized dot products from saturating the softmax.

**Self-attention**: \(Q,K,V\) are obtained by linearly transforming the same layer input.  
**Cross-attention**: \(Q\) comes from one side (e.g. the decoder), while \(K,V\) come from the other (e.g. the encoder / image features) — common in multimodal models and classic Seq2Seq.

**Multi-head attention**: attention is run over several subspaces in parallel and then concatenated back, letting the model capture different relation types at once (syntax, coreference, nearest entities, etc. — an explanatory story, not a strict decomposition).

Causal decoding adds a **mask**: attention weights for future positions are set to \(-\infty\) and become 0 after the softmax, which keeps autoregression valid.

```mermaid
flowchart LR
  X[hidden states] --> Q[Q projection]
  X --> K[K projection]
  X --> V[V projection]
  Q --> S[scaled dot product]
  K --> S
  S --> M[Mask + Softmax]
  M --> W[weights]
  W --> O[weighted sum of V]
  V --> O
```

The analogy with embedding retrieval: both are similarity weighting; the difference is that attention is computed dynamically in every layer, within each sample, while retrieval is a static nearest-neighbor search outside the model.

## Worked example (numbers/scenarios)

**Complexity intuition**: with sequence length \(n=4k\) and a fixed number of heads and dimensions, the attention score matrix is on the order of \(n\times n\); as \(n\) goes from 4k to 128k, this one term alone can differ by orders of magnitude — one of the mathematical reasons long context is expensive.

**Coreference scenario**: the sentence "ship *it* to the billing address". Attention in the upper layers usually aligns "it" with the earlier "package/order". If the key antecedent is truncated out of the window, the model can only guess — it shows up as hallucination or a wrong entity.

**Multi-tool calls**: the model must align schema field names with the user's colloquial phrasing; attention handles this cross-segment alignment, but if the schema is huge and full of noisy fields, the alignment drifts more easily — so prune the tool set.

## Trade-offs interviewers ask about

1. **Dot-product attention vs additive attention**  
   - Dot product: heavily optimized, hardware-friendly, the mainstream.  
   - Additive: common in the early days, now rarely the LLM default.

2. **Are more heads always better?**  
   - Not necessarily; head count interacts with head dimension and total width — scale it as a whole rather than just adding heads.

3. **Can attention visualizations serve as explanations?**  
   - Fine as intuition, not as legally defensible attribution; production explanations lean on cited documents, logs, and intermediate constraints.

4. **Softmax attention vs linear-attention approximations**  
   - Exact softmax has stable quality; approximations trade for length and speed and are task-sensitive.

## How FDEs use this in the field

- When the customer asks "how does the model know where to look": one sentence about QKV plus an example of truncation making content invisible.  
- Optimizing context: put key fields in structured positions that are easier to reference (lists, XML/JSON fields) and cut prose noise.  
- Evaluating long-context options: besides accuracy, look at prefill latency and \$/request.  
- Debugging jointly with retrieval: attention cannot rescue facts that never made it into the retrieved context.

## Related notes in this knowledge base

- Concepts: [03 embeddings and vector representations](./03-embeddings-and-vector-representations.md), [04 Transformer intuition](./04-transformer-intuition.md), [06 RoPE and positional encoding](./06-rope-and-positional-encoding.md)  
- Interview questions: [7. the dot product as the similarity score in attention and embedding vectors](../../09-interview-questions/1-llm-and-ai-fundamentals/7-dot-product-as-similarity-score.md), [3. walking through the transformer from start to finish](../../09-interview-questions/1-llm-and-ai-fundamentals/3-transformer-end-to-end.md)


## Going deeper: heads, masks, and system consequences

### Head specialization is an explanation, not a guarantee
Visualizations often show "some head aligning quotes/brackets" — valuable for teaching, but you cannot write it down as the basis of a compliance audit. Explanations in deliverables should rely on cited passages and tool logs.

### Causal masks and bidirectional models
Decoder-only uses a causal mask; if you use a bidirectional encoder for retrieval, it sees the whole sentence — that is a different class of model. When mixing them, remember: the embedding model and the generation model have different "fields of view".

### Soft attention's spreading problem
When evidence is plentiful and similar, softmax can spread the weights thin, and the key sentence never gets enough mass. Mitigations: retrieve less but better, rerank, or restate the key sentence up in the instruction area.

### Relation to security
Prompt injection often tries to write "high-weight" instructions into the user area. Attention itself does not distinguish trust levels — **trust boundaries must come from the system architecture** (tool authorization, instruction layering); you cannot count on the model to "sort it out itself".

### A map of compute optimizations (conceptual)
- FlashAttention-style: fewer memory reads and writes
- KV quantization: smaller cache
- sparse/window attention: less n²
- linear-attention approximations: traded for quality risk

Choose based on what your inference engine can do; don't hand-roll kernels.

## Going deeper: cross-attention in enterprise scenarios

Beyond the classic picture-book explanations, the cross-attn more often seen in enterprises is:
- multimodal: a text Query aligned against image Key/Value;
- old-school RAG research architectures: the decoder cross-attending to a retrieval encoder.

Modern RAG is mostly "concatenate into the context + self-attention", which is simple to implement. If a customer mentions cross-attn RAG, ask whether they actually have a custom architecture; don't assume everything is the concatenation approach.

## Recap

Attention is a geometric mechanism for dynamically selecting information sources; its system-level consequences are quadratic complexity, blindness under truncation, and the fact that it cannot serve as a security boundary on its own. Best read side by side with the three notes on retrieval, the context window, and KV cache.

## Extra scenario: attention dilution with a long tool list

As the tool count grows from 5 to 40, the schema text bloats and the model more easily picks the wrong tool or invents parameter names. Governance:
- dynamically mount tool subsets by intent;
- keep tool names and descriptions short and distinguishable;
- re-authorize server-side with allowlists.

This shows that attention "being able to see the whole" is not the same as "choosing correctly within a noisy whole".

### Comparison table with dot-product retrieval

| Aspect | Self-Attention | Vector retrieval |
|--------|----------------|------------------|
| Scope | within a single sequence | an external corpus |
| Dynamic? | every layer, every step | once at query time |
| Failure mode | dilution/truncation | missed recall |
| Governance | reduce noise, structure the input | hybrid retrieval/reranking |

## References and sources

- Original synthesis: geometric intuition + engineering consequences.  
- Vaswani et al., *Attention Is All You Need*, 2017.  
- Bahdanau et al., the classic additive-attention work (NMT).  
- Critical papers and blog posts on attention interpretability (a reminder not to over-interpret).
