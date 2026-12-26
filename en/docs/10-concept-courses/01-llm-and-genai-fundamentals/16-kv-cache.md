<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/16-KV-Cache.md sha256:533b2236fa85e94c6db5f676ddba11e26bf450e6275b2b930af7bf44efdc2f48 -->
# KV Cache

One-sentence intuition: at decode time the K/V values do not need to be recomputed from scratch each step — cache them and trade space for time; this is also the root of VRAM growth in long conversations and of the money prefix caching can save.

## Intuition

Autoregressive decoding runs Attention at every step. Recomputing the whole span each step for the **Key / Value** tensors of positions already generated (or already prefilled) would be a complexity disaster. The **KV Cache** stores the K and V of past positions; a new step computes K/V only for the new tokens and concatenates them with the cache to do attention.

Two phases:

1. **Prefill**: processes the input prompt in parallel, writes the full KV, produces the first token → affects **TTFT**.  
2. **Decode**: appends step by step and reads the cache → affects **tokens/s**; the cache grows as the output gets longer.

```mermaid
flowchart TB
  P[Prompt tokens] --> PF[Prefill: compute and write the KV]
  PF --> T1[First token]
  T1 --> D[Decode one step]
  D --> Append[Append new K/V to the Cache]
  Append --> D
  D --> Out[Subsequent tokens]
```

Rough VRAM intuition: it scales with the number of layers, heads, head dimension, sequence length, batch, and precision. Once sequences or concurrency get large, KV tends to become the bottleneck before the weights do — hence engineering like quantized KV, paged caches (the PagedAttention family), and prefix sharing.

**Prefix caching / Prompt Cache**: when many requests share the same system-prompt prefix, the KV is reused, cutting TTFT and cost (see the dedicated note).

## Worked example (numbers/scenarios)

**Scenario: concurrent support**  
Users in a batch have histories of different lengths. Naive contiguous storage wastes memory on padding; paged KV allocates in blocks and is more efficient — this is an inference-engine difference, not just "how big the model is".

**Scenario: an unchanging 3k-token system prompt**  
Without prefix caching: 3k is prefilled every time. With a cache: once it hits, TTFT drops markedly. Note: **any byte change** to the prompt usually invalidates the cache.

**Scenario: VRAM OOM**  
Not the weights failing to fit — it is 8k context × high concurrency blowing up the KV. Mitigations: lower concurrency, shorter context, KV quantization, sliding-window attention, a smaller model.

An illustrative comparison:

| Optimization | Main benefit | Cost |
|------|----------|------|
| KV reuse (vs. recomputing) | Makes decoding feasible | Takes VRAM |
| KV int8/fp8 | VRAM ↓ | May slightly hurt quality |
| Prefix caching | TTFT/cost ↓ | Engineering and invalidation rules |
| Truncating history | VRAM ↓ | Loses context |

## Trade-offs interviewers ask about

1. **Does the KV cache change the mathematical result?**  
   - Ideally it is equivalent to recomputing; implementation-level numeric differences are usually negligible. Quantized KV can show a visible difference.

2. **Is a bigger context only a compute problem?**  
   - It is also a memory problem; growing the sequence linearly grows KV memory nearly linearly.

3. **Stuff the full history into every multi-turn conversation?**  
   - It is a double kill on KV and billing; summarize or externalize state instead.

4. **Difference from quantizing model parameters?**  
   - Weight quantization saves weight memory; KV quantization saves the activation-side cache. They can coexist.

## How FDEs use this in the field

- For latency complaints, first split TTFT vs. decoding; they map to prefill/KV and to model width.  
- When choosing a hosted API, ask: does it do prompt caching, how are hits billed, what are the invalidation conditions.  
- When self-hosting, ask the engine about PagedAttention, continuous batching, and prefix sharing.  
- Architecturally, design stable long prefixes as cacheable blocks (tool tables can also be versioned prefixes).  
- Load tests should sweep the "context length × concurrency" surface, not just QPS.

### Multimodal and extra caching

The KV of image tokens is fatter: one image can be worth thousands of text tokens. In VLM sessions, "multi-turn with images" needs special care in memory estimation and caching strategy; some stacks cache the visual prefix separately.

### Security note

Multi-tenant systems with shared prefix caches must defend against cache side channels and wrong-prefix hits (prefix ownership). For enterprise on-prem deployments, ask clearly about the isolation granularity.

## Related notes in this knowledge base

- Concepts: [02. Context window](./02-context-window.md), [26. Autoregressive decoding](./26-autoregressive-decoding.md), [28. Prompt caching and semantic caching](./28-prompt-cache-and-semantic-cache.md), [04. Transformer intuition](./04-transformer-intuition.md)  
- Interview questions: [20. Ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [2. What happens when an LLM generates a reply](../../09-interview-questions/1-llm-and-ai-fundamentals/2-what-happens-when-an-llm-responds.md), [1. What is a context window](../../09-interview-questions/1-llm-and-ai-fundamentals/1-what-is-a-context-window.md)

## Going deeper: continuous batching and fairness

Continuous batching raises GPU utilization, but long requests can block short ones. An inference gateway needs:
- queues split by maximum length;
- timeouts and cancellation;
- tenant quotas.

Watch only the model and not the scheduling, and production will still be "strangely slow, sometimes".

## Recap

The KV cache is what makes decoding feasible — and it is also what makes VRAM grow with context and concurrency. Prefix caching, quantization, paging, and queue policy are the main body of any performance plan.

## Supplement: back-of-the-envelope capacity planning

Let: layers L, KV heads h, head dimension d, sequence length s, precision bytes b, batch n.  
Rough size ∝ L · h · d · s · b · n (then multiply by K and V).  
You do not need to memorize the formula's coefficients; what to remember is: **s and n are the levers**. Cutting concurrency or cutting history often stops the bleeding faster than switching GPU models.


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in one of your own projects.  
2. Write down the options and trade-offs as they stood at the time, and add a table or flowchart three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial/edge case).  
4. Mark the dependencies on the adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several translations (e.g. mixing "hallucination/hallucination generation" or "alignment/calibration"). Unifying translations is itself a matter of collaboration efficiency.

## References and sources

- Original synthesis: TTFT/decode breakdown and capacity planning.  
- The vLLM PagedAttention paper and documentation.  
- Cloud providers' "prompt caching" product documentation.  
- KV-related notes from inference engines (TensorRT-LLM, Hugging Face TGI, etc.).
