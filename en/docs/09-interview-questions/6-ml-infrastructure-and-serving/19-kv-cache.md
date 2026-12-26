<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/19.kvcache.md sha256:f068ce9b21b6060c917adcfdb01c6f4d1c71099f7883cfe6a7a068cc2061ad3f -->
# What is the KV cache? Why does it eat most of the GPU memory in inference serving? How do you estimate its size? Work the numbers for a 70B model.


> Quick summary: KV bytes per token = 2 × layers × number of KV heads × head dimension × bytes per element of the dtype.
> For a Llama-70B-class model (80 layers, 8 GQA KV heads, head dim 128, FP16), each token needs about 320 KB; a single 8k-context sequence already needs roughly 2.6 GB of cache. At deployment scale, **the KV cache — not the model weights — is what fills GPU memory**. KV cache optimization is really throughput optimization: decoding is memory-bandwidth-bound, and every byte of memory saved supports one more batch slot.

## How to approach it
Explain the principle in one sentence (avoid recomputing attention over the whole prefix for every new token), then go straight to the formula plus a complete worked calculation. This question is really an arithmetic problem wearing a concept costume — the interviewer wants rigorous, verifiable numbers on the spot. Finish by listing the optimization techniques from highest payoff to lowest.

![kvcache](../../../../docs/09-面试题/06-ML基础设施与Serving/kvcache.jpeg)

```mermaid
flowchart LR
    A[Model weights<br/>fixed, e.g. 140GB] --> C[GPU HBM]
    B[KV cache<br/>grows with layers × KV heads × head dim × sequence length × batch size] --> C
    C --> D[KV memory available = total HBM − weights − activations]
    D --> E[concurrent tokens = KV memory available ÷ KV bytes per token]
    E --> F[max batch size = throughput ceiling]
```

---

## Strong complete answer
Every step of autoregressive decoding runs attention over all previously generated tokens. Without a cache, every new token would force recomputing the Keys and Values of the entire prefix at every layer — compute grows close to quadratically, an enormous waste.
So we keep Keys and Values **per token, per layer**; each new token reads this cache and appends one new K/V entry. It trades GPU memory for compute: KV cache memory grows **linearly with sequence length and batch size**, while the model weights are a fixed size. That is why at deployment scale it is usually the KV cache, not the model itself, that fills GPU memory.

The formula you must write down in the interview:
```
KV bytes per token = 2 (K and V, two copies) × layers × number of KV heads × head dim × bytes per element of the dtype
```

Worked example with a Llama2-70B-class model: 80 layers, grouped-query attention (GQA) with only 8 KV heads, head dim 128, FP16 (2 bytes per value)
$2 × 80 × 8 × 128 × 2 = 327680$ bytes ≈ **320 KB / token**

A single 8k-context sequence then needs about 2.6 GB of KV cache. With 32 such sequences in one batch, the KV cache alone needs 84 GB — already beyond a single H100's memory.
This is also where you can see GQA's payoff directly: with classic multi-head attention there would be 64 KV heads, pushing usage to 2.6 MB/token — an 8x increase in cost; meanwhile a 7B model without GQA (32 layers, 32 KV heads) needs about 512 KB per token, **more per token than the 70B model**. Architecture choices have an enormous impact on memory cost.
The capacity planning logic follows from here: take 4x H100 (320 GB total memory) serving a 70B model in FP16: weights take 140 GB, leaving about 140 GB; after reserving activations and other overhead, roughly 150 GB can go to the KV cache.
$150\mathrm{GB} ÷ 320\mathrm{KB/token} ≈ 450000$ cacheable tokens — equivalent to roughly 55 concurrent 8k-context sequences.
That number is your max batch size; and in the bandwidth-bound decode phase, max batch size directly sets the throughput ceiling.
This chain — **KV memory per token → concurrent tokens → batch size → throughput** — is the through-line of every inference capacity planning question.

```mermaid
flowchart LR
    subgraph 4x H100 total memory = 320GB
        W[Model weights 140GB<br/>fixed]
        KV[KV cache ~150GB<br/>grows with batch size × sequence length]
        F[Remaining free ~30GB]
    end
```

### Optimization techniques (ranked from highest payoff to lowest)
- **Model architecture**: GQA/MQA grouped/multi-query attention (4–8x fewer KV heads) and MLA (DeepSeek-style latent compression) — enormous payoff, fixed at training time, zero extra cost at deployment.
- **PagedAttention (the core of vLLM)**: allocates cache in small blocks on demand instead of pre-allocating contiguously for the maximum sequence length, eliminating the 60%–80% memory fragmentation waste of naive allocators.
- **KV quantization**: FP8 halves memory outright; INT4 cuts it to a quarter; some quality loss, acceptable in most cases.
- **Prefix sharing / prefix caching**: store shared prefixes (system prompts, few-shot examples, fixed agent templates) once with copy-on-write; extremely high payoff for chat and agent workloads.
- **Eviction policies**: sliding-window attention and StreamingLLM's sink-token anchors support near-unlimited conversation length, with a quality trade-off — for very long context scenarios.

---

## Follow-up questions interviewers often ask
- Q: Why does a bigger KV cache translate into higher throughput rather than just more memory used?
> Decoding is memory-bandwidth-bound; throughput rises with batch size until memory runs out. Every byte of KV memory saved adds one more batch slot. KV cache utilization is throughput, directly.

- Q: What does supporting 128k context do to the cluster?
> For a 70B model, one 128k-context sequence: $128k × 320KB ≈ 41\mathrm{GB/sequence}$.
> Against the earlier 150 GB KV budget: 8k context supports roughly 55 concurrent sequences; at 128k context, only 3. Context 16x longer means concurrency drops 16x.
> One 128k request consumes about as much as 16 ordinary 8k requests. Long-context traffic cannot share a pool with ordinary traffic: it needs its own resource pool, higher per-token pricing, and admission control. Enabling 128k is not a one-line config change — it is a cluster capacity planning decision.

- Q: In a prefill/decode disaggregated deployment, where does the KV cache live?
> KV is generated on the prefill cards and transferred to the decode inference cards via shared-memory transports like RDMA/NVLink/NIXL; KV cache transfer bandwidth becomes a core design constraint.

- Q: How do you measure how wasteful your KV cache is?
> Compare allocated cache blocks with actually used blocks. Before paged caches like vLLM became widespread, most memory waste in older architectures came from “pre-allocating for the maximum sequence length while actual generations fall far short of that limit”.

### Common misconceptions and pitfalls
1. Not remembering the formula and vaguely saying “it takes a few GB”. The interviewer expects you to derive the per-token byte count on the spot, then do the multiplication.
2. Ignoring GQA and substituting total attention heads for KV heads — the result inflates 8x and shows your knowledge stops at 2022-era material.
3. Treating the KV cache as a fixed cost like the weights, missing that it grows linearly with batch size and sequence length — which is exactly the heart of capacity planning.
4. Listing optimizations without their costs: KV quantization and sliding windows all trade output quality; your answer should say “you would need to evaluate quality on the actual workload”.

## Key takeaways
1. Memorize the formula: $2 × \text{layers} × \text{KV heads} × \text{head dim} × \text{bytes per element}$; compute the per-token cost first, then multiply by sequence length and batch size.
2. Always use `n_kv_heads`, not total attention heads; GQA already cuts the cost several-fold, and getting this parameter wrong exposes outdated knowledge.
3. The whole chain — **KV memory per token → concurrent token cap → max batch → throughput ceiling** — is the through-line of every serving capacity question; GQA/MLA, paged caches, KV quantization, and prefix caching are all optimizations along this chain.

One mitigation deserves more credit than the list gives it: **multi-head latent attention (MLA) is not just another big memory saving — it changes what gets cached**. DeepSeek-style latent attention stores one compressed latent vector per token instead of per-head K and V, so the per-token footprint scales roughly with the number of attention heads rather than by a fixed multiplier.


That is also why it is an architecture decision made at training time, not a serving-time toggle — you cannot retrofit it onto a GQA model after the fact.
