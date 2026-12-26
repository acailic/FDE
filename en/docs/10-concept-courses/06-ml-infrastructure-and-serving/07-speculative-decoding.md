<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/07-推测解码Speculative-Decoding.md sha256:b941bb28fed1a91cd8f609cdd9db03c6fa5cd4a65ab303e718423ce8d03fc68a -->
# Speculative decoding

One-sentence intuition: let a small, fast "draft model" guess the next stretch of tokens first, then the large model verifies them in a single pass — matched tokens come free, and on a mismatch you restart from the divergence point; this often speeds things up without changing the large model's output distribution (under ideal verification).

## Intuition

Autoregressive step-by-step decoding is limited by the large model's per-step latency. The basic playbook for **speculative decoding**:

1. **Draft**: a small model (or a heuristic) quickly generates γ candidate tokens;  
2. **Verify**: the large model scores / accepts or rejects these γ positions in parallel;  
3. **Accept the prefix**: accept the consistent prefix per the algorithm; after a rejection, the large model samples and continues from that point.

With a correct implementation, the final distribution can match "running only the large model" (lossless speedup); with approximate acceptance rules, speed may be bought at some loss.

```mermaid
flowchart LR
  D[Draft small model] -->|γ tokens| V[Target model verification]
  V -->|accept k≤γ| O[Output]
  V -->|reject| D
```

Variants: multi-layer drafts of the same model, retrieval-guided drafts, Medusa multi-head, and more — the field rule of thumb: **draft quality × verification cost** decides the net speedup.

## Worked example (numbers/scenarios)

**Scenario A: when it pays off**

| Condition | What to expect |
|------|------|
| High draft acceptance rate (templated output, code completion) | Clear speedup |
| High randomness, open-ended chat, high temperature | Low acceptance rate; possibly no speedup or even slower |
| Draft model too large | Drafting itself is too slow and eats the gains |
| Very large batches | Verification parallelism gains and scheduling get more complex |

Lesson: measure tokens/s and P95 on **your own traffic sample** first; don't quote multipliers from public blog posts.

**Scenario B: enterprise assistant**

A fixed system prompt and fairly structured answers → a decent acceptance rate. Turned on: TTFT barely changes (prefill still happens), decode-stage tokens/s go up; cost depends on whether you reserve an extra card for the small model.

**Scenario C: with the quality gate**

Lossless mode: golden-set results should be nearly identical; if the framework is approximate, you must run regressions. Record the `speculative=on/off` version.

## Trade-offs interviewers ask about

1. **Speculative decoding vs switching straight to a smaller model**  
   - Need large-model quality → speculate; quality can vary → routing/distillation may be simpler.

2. **Lossless vs lossy speculation**  
   - Lossless is stable; lossy is faster but needs evals. Compliance-sensitive scenarios lean lossless.

3. **Standalone draft model vs self-speculation heads**  
   - Standalone is flexible but takes extra resources; integrated heads deploy simply but cost training effort.

4. **Coexisting with continuous batching**  
   - The engine must schedule drafting and verification together; maturity varies by version, so upgrades need regression tests.

## How FDEs use this in the field

- **Pilot**: A/B test intents with high acceptance rates (SQL drafts, form filling) instead of switching it on globally.  
- **Capacity**: put the draft model's VRAM and scheduling into the capacity sheet.  
- **Observability**: acceptance rate, average accepted length per step, net speedup ratio, error rate.  
- **Kill switch**: automatically fall back to the pure large model when the acceptance rate drops below a threshold.  
- **Client messaging**: "faster decoding, without deliberately changing the answer distribution" — if it is lossy, say so honestly.

## Related notes in this knowledge base

- Same track: [04 Serving](./04-inference-serving-vllm-tgi.md), [05 continuous batching](./05-continuous-batching.md), [03 distillation](./03-knowledge-distillation.md)  
- LLM: [Autoregressive decoding](../01-llm-and-genai-fundamentals/26-autoregressive-decoding.md), [inference-time compute](../01-llm-and-genai-fundamentals/22-inference-time-compute.md), [Model routing and cascading](../01-llm-and-genai-fundamentals/27-model-routing-and-cascading.md)  
- Production: [Latency optimization](../04-production-system-design/07-latency-optimization.md)

## Recap

Speculative decoding trades a small draft and a large verifier for decoding throughput, and the dividend depends on the acceptance rate. FDEs pilot per intent, keep it observable, and keep a fallback. The next note turns to the training side: distributed training and FSDP.


## Going deeper: optimizing the acceptance rate

- Align the draft and target on the same tokenizer/vocabulary;  
- Templated output (JSON field order) usually shows higher acceptance rates;  
- Lowering the target temperature can improve agreement (but it changes product randomness and needs product sign-off);  
- γ (draft length) too large: constant rejections; too small: limited speedup — you need to sweep it.  

### Field checklist
- [ ] Toggle per intent rather than forcing it globally
- [ ] A dashboard for acceptance rate and net speedup
- [ ] Automatic fallback when the acceptance rate is low
- [ ] Lossless/lossy modes documented and evaluated
- [ ] Draft model versions in the registry

### Common misconceptions
Quoting a public "2× speedup" as if it were a contract; switching it on globally for high-temperature chat; ignoring the draft card's cost, so total cost actually rises.


## Commonly confused points

- The link to CPU speculative execution is only an analogy; the implementation is draft+verify at the token level.  
- Lossless means the distributions can be aligned, not that benchmark scores match bit for bit.  
- The speedup ratio depends heavily on the acceptance rate; you must measure with your own traffic.

## One-week pilot

| Day | Action |
|----|------|
| D1 | Pick a templated intent |
| D2 | Switch on speculation A/B |
| D3 | Watch acceptance rate and P95 |
| D4 | Tune γ / the draft model |
| D5 | Write the switch and the fallback |


## Risk register

If the draft model comes with a different license or another vendor's API, it needs its own compliance review; a speed feature must not introduce a shadow dependency.

## References and sources

- Original synthesis: the draft/verify loop, suitable traffic, and the lossy/lossless trade-offs.  
- Public speculative decoding papers such as Leviathan et al. (concept level).  
- Inference engine documentation for the speculative feature (version-dependent).  
- This knowledge base's notes on autoregressive decoding and latency optimization.
