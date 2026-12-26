<!-- en-source: docs/10-概念课程/09-编码与工程手艺/09-数值稳定性.md sha256:3e73db05d21163741b85bae08f3eb80ab83aa1280e29b451fc902c894d99d518 -->
# 09 · Numerical stability

One-sentence intuition: the same formula, evaluated in a different order, can come out NaN/Inf or with "all-zero gradients" in floating point — stability is what keeps probabilities, losses, and normalization trustworthy under finite precision.

## Intuition

Floating point (IEEE754) has a finite number of significant digits. A large positive number plus a small value swallows the small one; `exp` of a large number overflows; subtracting two nearby numbers cancels significant digits. In ML/LLM work the most common trap is the naive implementation of **softmax / log-sum-exp / cross-entropy**.

**Unstable softmax:**

```text
softmax(x)_i = exp(x_i) / sum_j exp(x_j)
```

When `x_i=1000`, `exp` goes straight to Inf.

**Stable form:** subtract the max first

```text
m = max(x)
softmax(x)_i = exp(x_i - m) / sum_j exp(x_j - m)
```

Mathematically equivalent, numerically viable. Likewise, `logsumexp(x) = m + log(sum exp(x-m))`.

```mermaid
flowchart LR
  Logits[logits] --> Center[Subtract max]
  Center --> Exp[exp]
  Exp --> Norm[Normalize]
  Norm --> Prob[Probabilities]
  Logits --> LSE[logsumexp]
  LSE --> NLL[Stable NLL/CE]
```

| Symptom | Likely cause |
|------|----------|
| Probabilities all NaN | exp overflow / 0/0 |
| One spiky, extremely peaked output | Temperature too low + no stabilization |
| loss=Inf | log(0) without a clamp |
| Training jitter | Learning rate × unnormalized features |

## Worked example (numbers/scenarios)

**Scenario A: hand-written softmax in an interview**

Input `[1000, 1001, 1002]`. Naive: all Inf; the stable version subtracts 1002 and computes fine, with the top item's probability near 1.  
Say out loud that "subtracting the max does not change the softmax".

**Scenario B: reranking score blow-ups**

A cross-encoder emits huge logits that blow up during downstream temperature scaling. Route everything through the `log_softmax` API; hand-written `log(softmax(x))` is off-limits (composing two steps compounds the error).

**Scenario C: retrieval score fusion**

BM25 and vector scores differ in scale by 1e3. Adding them directly → one swallows the other. Calibrate first (e.g. min-max / z-score / learned fusion) — this is a "numerical" issue and a "metric" issue at once.

**Scenario D: multiplying probabilities cumulatively**

Multiplying probabilities along a long sequence → underflow to 0. Sum in the log domain instead; compare paths by log probability. The same goes for scoring agent trajectories.

## Trade-offs interviewers ask about

1. **Is subtracting the max always safe?**  
   - For softmax/logsumexp it is the standard.  
   - Watch positions masked to all `-inf`: they must be excluded correctly in both the max subtraction and the normalization.

2. **float16 / bfloat16**  
   - They overflow more easily / are noisier. Inference commonly uses mixed precision: accumulate sensitive reductions in fp32.  
   - For "results drift after quantization", first check whether an unstable reduction ran in low precision.

3. **Adding epsilon**  
   - `log(p+1e-12)` is an engineering patch; better is to avoid paths that produce zero probability (masking).  
   - Too large an epsilon biases the probabilities.

4. **Interaction with temperature**  
   - `softmax(x/T)`: as T→0 the distribution sharpens and numerical problems get easier to hit; a stable implementation remains necessary.

## How FDEs use this in the field

- **Eval scripts**: assert no NaN, probabilities summing to 1 (within tolerance), masked positions equal to 0.  
- **Logging**: print the min/max/percentiles of the logits — you catch blow-ups earlier than by printing only the loss.  
- **Fused scores**: calibrate before fusing; record versions during A/B tests.  
- **Customer reports**: use integer basis points or Decimal for percentages and ratios — avoid the "0.1+0.2" money embarrassment.

## Related notes in this knowledge base

- Same track: [Big-O complexity that really matters](./10-big-o-complexity-that-really-matters.md), [Dirty data parsing](./01-dirty-data-parsing.md)  
- LLM: [Temperature, Top-p and sampling](../01-llm-and-genai-fundamentals/07-temperature-top-p-and-sampling.md)  
- Evaluation: [Information theory: entropy, cross-entropy, KL, perplexity](../03-evaluation-and-ml-fundamentals/01-entropy-cross-entropy-kl-perplexity.md), [Loss functions](../03-evaluation-and-ml-fundamentals/16-loss-functions.md)  
- Retrieval: [Hybrid search](../02-retrieval-and-agents/03-hybrid-search.md)

## Going deeper: common stability identities

### log-softmax

```text
log_softmax(x_i) = x_i - logsumexp(x)
```

Compute it once, correctly, and feed it to the NLL.

### Attention scores with masks

Fill invalid positions with `-inf` (or a very negative value), then run the stabilized softmax; check the fallback for when an entire row is masked (to prevent 0/0).

### Condition number intuition

Does the algorithm amplify error under small input perturbations? Normalization, centering, and avoiding catastrophic cancellation are all engineering tools for lowering the condition number.

### Quick checklist

- [ ] Are probabilities accumulated in the log domain?  
- [ ] Does softmax subtract the max / use the official API?  
- [ ] Are fp16 reductions promoted to fp32?  
- [ ] Are different scores on the same scale?  
- [ ] Unit tests cover extreme logits (±1e3, all equal, with -inf masks)  

## Recap

Numerical stability means "mathematically right and still computable on the machine". An FDE doesn't derive floating-point error bounds, but must be able to write a stable softmax and diagnose which layer a NaN bubbled up from. The next note closes the track: the complexity story in Big-O that actually affects delivery.

## References and sources

- Original synthesis: softmax/logsumexp, score fusion, and field NaN troubleshooting (this note)  
- Classic techniques for numerically stable softmax / log-sum-exp (textbook and framework consensus)  
- This knowledge base's notes on information theory and sampling
