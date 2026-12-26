<!-- en-source: docs/10-概念课程/03-评测与ML基础/01-信息论Entropy-CrossEntropy-KL-Perplexity.md sha256:a5172d4b4677be6fbf78125cd4c8867303f588ad01743bc316315e1058fa3f06 -->
# Information theory: Entropy / Cross-Entropy / KL / Perplexity

## Intuition

Think of the model's output as “a bet on the next event”. **Entropy** describes how uncertain the true distribution is; **Cross-Entropy** describes how much “code length” you pay when you use the model distribution to encode real events; **KL divergence** is cross-entropy minus entropy, measuring “how much the model wastes relative to the truth”; **Perplexity** exponentiates the cross-entropy and reads like “how many options the model hesitates between on average”.

The intuition in one line: entropy is how hard the truth is; cross-entropy is what answering costs you; KL is the excess cost; perplexity is the “equivalent branching factor”.

## Explanation

### Symbols and relations

For discrete distributions \(p\) (the truth) and \(q\) (the model):

- \(H(p) = -\sum_i p_i \log p_i\)
- \(H(p,q) = -\sum_i p_i \log q_i\) (cross-entropy)
- \(D_{KL}(p\|q) = H(p,q) - H(p) \ge 0\)
- \(\mathrm{PPL}(q) = \exp(H_{\text{avg}})\); in language models it is usually the exponential of the per-token average negative log-likelihood

When training a classifier the labels are often approximately one-hot, so minimizing cross-entropy ≈ pushing up the log-probability of the correct class. Generative models work the same way: minimize the negative log-likelihood on the corpus.

### Why practitioners talk almost exclusively about cross-entropy

The true distribution \(p\) is unknown or very noisy on small samples, and \(H(p)\) is a constant that does not affect the gradient direction; what the optimizer actually minimizes is the cross-entropy estimate. KL is better suited for comparing “two known distributions”, for distillation, and as a regularization term in variational inference.

### The readability of perplexity and its pitfalls

A falling perplexity usually means the model is better at “guessing” the next token, but that is not business correctness. Different tokenizers, different text domains, different case/whitespace normalization all make PPL incomparable across settings. The quality of open-ended generation depends far more on task metrics and human/judge rubrics.

| Quantity | Question it asks | Common misuse |
|----------|------------------|---------------|
| Entropy | how messy the labels themselves are | treated as a verdict on model quality |
| CE | how hard the model is penalized on the true labels | assumed to map one-to-one to accuracy |
| KL | how far apart two distributions are | ignoring directionality \(p\|q\) vs \(q\|p\) |
| PPL | the equivalent width of hesitation | compared across models/domains |

## Worked example

Scenario: customer-support intent classification, with three intents whose priors are close to uniform, \(H(p)\approx \log 3\). The baseline model reaches an average cross-entropy of 0.55 nat on the validation set, perplexity about \(e^{0.55}\approx 1.73\) — read it as “hesitating between fewer than 2 options on average”.

After go-live the business adds a rare intent, “complaint escalation”: few samples for that class, but each one costly. The overall CE barely moves, yet the conditional CE for that class is very high. The right move is to report by slice — overall CE/PPL + per-intent CE + business-cost-weighted errors — instead of staring at a single perplexity.

Pseudocode (conceptual):

```python
# y: one-hot or class index; log_probs: model log q(y|x)
ce = -log_probs[range(n), y].mean()
ppl = ce.exp()  # if ce is in nats
```

For distillation: use \(D_{KL}(p_{\text{teacher}}\|q_{\text{student}})\) to pull the student toward the teacher's soft labels; the temperature \(T\) amplifies the dark knowledge.

## Interview trade-offs

| Choice | When to prefer it | Cost |
|--------|-------------------|------|
| Report CE/PPL | health checks in pretraining/continued training | does not directly equal a business score |
| Report task metrics | delivery acceptance | needs a golden set and a rubric |
| Use KL as a constraint | distillation, preventing distribution collapse | sensitive to implementation and temperature |

In an interview, make clear that **PPL is a training-side gauge, not a customer KPI**; be able to derive the relation between CE and KL by hand, and avoid conflating “entropy” with “cross-entropy”.

## How FDEs use this in the field

1. Record CE/PPL before and after fine-tuning on the **same tokenizer and the same validation slice**, as a smoke test of whether “the model still remembers the language”.
2. Put it side by side with business metrics on the dashboard: PPL falling while the refusal rate rises may mean the model has become overly conservative.
3. When explaining to the customer, use the “width of hesitation” analogy, then land on precision/recall or adoption rate.
4. In RAG/agent projects, do not replace end-to-end evals with corpus PPL.

## Related notes in this knowledge base

- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- [Two-loop LLM evaluation](../../03-ai-in-production/llm-eval-double-loop.md)
- Same track: [16-Loss functions](./16-loss-functions.md), [07-Calibration and uncertainty](./07-calibration-and-uncertainty.md)

## References and sources

- Cover & Thomas, Elements of Information Theory (the conceptual origin)
- Modern LM training practice: negative log-likelihood / cross-entropy as the main loss
- Distillation: Hinton et al., Distilling the Knowledge in a Neural Network
- Note: this is a teaching-oriented synthesis; the formulas follow the common nat/bit conventions, and in the field task metrics are what count

## Quick checklist

A quick run-through before a delivery or an interview:

- Can you explain in one sentence to a non-technical stakeholder what problem “information theory: Entropy / Cross-Entropy / KL / Perplexity” solves?
- Are success metrics, the definition of failure, and unacceptable side effects written down clearly?
- Do you distinguish “reproducible offline signals” from “real online behavior”?
- Have you prepared at least one counterexample showing when the technique does not apply?
- Are cost, latency, risk and operability written into the same trade-off table?
- Has a regression cadence been agreed (every change / daily / per release)?
- Are owners assigned: who watches the numbers, who signs off the go-live, who owns the rollback?
- Do you avoid reporting a single total score, keeping sliced breakdowns and an error log instead?
- Have you spot-checked labeling quality and judge calibration?
- Is this decision recorded in an ADR or a weekly report for later review?

---

> This is an original concept-track note: it builds transferable engineering judgment around “information theory: Entropy / Cross-Entropy / KL / Perplexity”, not formulas to memorize.

## Common follow-up questions (brief answers)

**Q: Why does an FDE need to understand information theory: Entropy / Cross-Entropy / KL / Perplexity?**  
A: Because customers buy operable outcomes, not a one-off demo; the concept determines how you set gates and communicate risk.

**Q: What is the minimal viable implementation?**  
A: A fixed handful of golden examples + one reproducible script + one trade-off table + an explicit pass line.

**Q: The easiest pitfall?**  
A: Substituting public leaderboards or gut feeling for customer-domain evaluation; or changing ten variables at once, so nothing can be attributed.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “information theory: Entropy / Cross-Entropy / KL / Perplexity” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “information theory: Entropy / Cross-Entropy / KL / Perplexity” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “information theory: Entropy / Cross-Entropy / KL / Perplexity” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “information theory: Entropy / Cross-Entropy / KL / Perplexity” still hold.

## Commonly confused points

Around “information theory: Entropy / Cross-Entropy / KL / Perplexity”, the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, cycle time or risk has improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning several knobs at once**: nothing can be attributed, and the postmortem is all narrative.
4. **Ignoring labeling/rubric versions**: the metrics are not comparable, yet it gets spun as “the model got stronger”.
5. **No rollback story**: you can state the upside, but not how you would stop the bleeding.
