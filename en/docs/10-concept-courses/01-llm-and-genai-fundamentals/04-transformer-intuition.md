<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/04-Transformer直觉.md sha256:3adf0f469a51d04f9d84ebca3073763125d67ca529742a2ac1f3222bbbc33d25 -->
# Transformer intuition

One-sentence intuition: the Transformer uses "parallelizable attention" so that every position in a sequence can align directly with every other position; stacked in layers it forms a trainable contextual representation, which is then attached to a prediction head.

## Intuition

The **Transformer** (Vaswani et al., 2017) stacks **self-attention + feed-forward networks (FFN)**, replacing the step-by-step pass-through main path of earlier RNNs. For LLMs, the common form is **decoder-only**: a causal mask guarantees that position \(t\) can only see tokens \(\le t\), which enables next-token prediction.

The backbone intuition inside one layer:

1. Each token first becomes a vector (embedding + position information).  
2. **Attention** mixes in "whom should I listen to" information.  
3. The **FFN** applies a nonlinear transformation at every position (think of a token-level MLP).  
4. Residuals and LayerNorm make deep stacks trainable.  
5. The top layer outputs logits → a distribution over the vocabulary.

```mermaid
flowchart TB
  X[token embedding + position] --> L1[Block: Attn + FFN]
  L1 --> L2[Block × N]
  L2 --> H[hidden states]
  H --> LM[LM Head → logits]
  LM --> S[sampling / argmax]
```

Comparison with RNNs (an interview staple):

| Dimension | RNN/LSTM | Transformer |
|-----------|----------|-------------|
| Parallel training | hard (temporal dependencies) | parallelizable at training time (with the mask) |
| Long-range dependency | decays easily | direct connection to any position (complexity is a separate story) |
| Inference decoding | step by step | still generates step by step, but prefill can run in parallel |
| Implementation ecosystem | classic | the current LLM mainstream |

"Direct connections" come at a price: standard attention is \(O(n^2)\) in memory/compute for sequence length \(n\) — the root cause of expensive long contexts and of the engineering needed for KV cache / sparse attention and the like.

## Worked example (numbers/scenarios)

**Depth and width**: 7B-class models commonly have a few dozen layers, hidden dimensions in the thousands, and multi-head attention. Parameters roughly come from: attention projections, the FFN (usually the largest share), and the vocabulary matrix.

**Prefill vs decode** (strongly tied to field latency):

- Prefill: takes in the existing prompt in one pass, computes the full attention, produces the first token — this decides **TTFT**.  
- Decode: appends one token per step, reusing the KV — this decides **tokens/s**.

**Scenario: why "a long prompt is slow"**  
It is not a bad network — prefill grows heavier with input tokens; and if every request recomputes a shared prefix with no prefix cache, you pay and wait all over again.

## Trade-offs interviewers ask about

1. **Encoder-only / Decoder-only / Encoder-Decoder**  
   - Encoder-only (BERT-style): bidirectional context, suited to understanding and classification.  
   - Decoder-only: the mainstream for generation.  
   - Seq2Seq: translation and the old T5 route; today many tasks are covered by decoder-only + instruction tuning.

2. **Deeper vs wider vs more data**  
   - See scaling laws; in the field you are more often asked "why not just go to a bigger model" — you also have to weigh latency, cost, and deployment constraints.

3. **Full attention vs efficient variants**  
   - Full attention: simple to implement, the quality baseline.  
   - Sliding window / sparse / linear attention: traded for length and speed, may hurt quality; evaluate it.

## How FDEs use this in the field

- For non-ML customers, sketching the "prefill / decode" two stages beats piling up jargon.  
- In model selection, ask clearly about: weight format, context length, prefix-caching support, and the throughput curve.  
- Classify performance incidents first: prefill (input too long / not cached) or decode (model too big / output too long).  
- You don't need to derive matrix formulas in a customer meeting; you do need to point at which class of operator the bottleneck falls in.

## Related notes in this knowledge base

- Concepts: [05 attention and self-attention](./05-attention-and-self-attention.md), [06 RoPE and positional encoding](./06-rope-and-positional-encoding.md), [16 KV cache](./16-kv-cache.md), [26 autoregressive decoding](./26-autoregressive-decoding.md)  
- Interview questions: [3. walking through the transformer from start to finish](../../09-interview-questions/1-llm-and-ai-fundamentals/3-transformer-end-to-end.md), [2. what happens when an LLM generates a reply](../../09-interview-questions/1-llm-and-ai-fundamentals/2-what-happens-when-an-llm-responds.md)


## Going deeper: module roles and their engineering mapping

### Why the FFN holds so many parameters
In many LLMs the FFN dimension is several times the hidden size, and its share of parameters often exceeds attention's. What MoE mainly swaps is also the FFN experts. Understanding this helps you follow the "active parameters" narrative.

### The product meaning of residuals
Residual connections make deep stacks trainable, and they also mean information can "take a shortcut" and survive. Explicit fields in a prompt, if drowned in noise, may still be ignored at the surface — a clearly structured input is sometimes more effective than a deeper model.

### Training objective vs inference behavior
A causal LM is trained to "guess the next word" and has no built-in "retrieve first, then answer"; that is added by systems engineering. Don't mythologize the pretraining objective into a product-behavior guarantee.

### Mapping modules to failures
| Symptom | Suspect first |
|---------|---------------|
| Extremely slow first token | Prefill / long input / no prefix cache |
| Slow subsequent tokens | model width, memory bandwidth, concurrency |
| Suddenly forgets earlier text | truncation, window, positional extrapolation |
| Unstable formatting | decoding parameters, missing constraints |

### Explainer script template (for business)
"The model is like a writer who only sees this one page of draft: only the material you put on the page is available to it; the page has a length limit; and it writes one word at a time, so the longer it writes, the slower it gets."

## Going deeper: is Encoder-Decoder still relevant

Machine translation and some speech/vision systems still use Encoder-Decoder. But for text-only assistants, decoder-only + instruction fine-tuning has become the default. Don't be dogmatic in selection; look at the task: embedding models that need strong bidirectional encoding can be deployed separately from generation models.

### Back-of-the-envelope parameter-count script
"Vocabulary matrix + L layers (attention projections + FFN)" — enough to explain to a business audience "why 70B is more expensive and slower than 7B", without unfolding formulas on the spot.

## Recap

The Transformer provides a parallelizable skeleton for fusing context; production pain points mostly land in prefill, decoding, and memory — not in whether the word "attention" is in play. If you can map symptoms to stages, you already have the FDE troubleshooting vocabulary.

## Extra scenario: from the paper figure to the serving pipeline

When drawing the Transformer on a customer architect's whiteboard, use three layers:
1. **Training**: massive text → next-token objective → general-purpose weights;
2. **Alignment**: SFT/RLHF etc. → a conversational checkpoint;
3. **Serving**: Tokenizer → Prefill → Decode → streamed response.

The customer's actual payments and complaints happen at layer 3. So an FDE explanation should move quickly through the layer 1–2 terminology and save the time for: batching, caching, rate limiting, timeouts, and degradation.

### A small exercise
Pick any slow production request and record: input tokens, output tokens, TTFT, decode duration. If you cannot extract these four from the logs, fix observability first before talking about switching models.

| Observation field | Purpose |
|-------------------|---------|
| model_id | version pinning |
| input_tokens | prefill and cost |
| output_tokens | decode and cost |
| ttft_ms | perceived latency and caching |
| cache_hit | whether the prefix hit |

## References and sources

- Original synthesis: systems intuition and latency decomposition for serving FDEs.  
- Vaswani et al., *Attention Is All You Need*, 2017.  
- Radford et al., the GPT series of papers; Touvron et al., the LLaMA series of technical reports.  
- Transformer implementation notes in public courses and framework documentation (PyTorch / inference engines).
