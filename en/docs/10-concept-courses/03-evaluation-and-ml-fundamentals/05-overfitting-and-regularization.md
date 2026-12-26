<!-- en-source: docs/10-概念课程/03-评测与ML基础/05-过拟合与正则化.md sha256:fbe344517dcdf2a3d2fd79bf2f81af5058d8f70ba3230744e33bbd9787b9145a -->
# Overfitting and regularization

## Intuition

Overfitting = memorizing the training details (noise included) and collapsing when the distribution shifts. **Regularization** is any means of “restricting the hypothesis space or the training process”: L2, dropout, early stopping, data augmentation, weight decay, fewer hard-coded special cases in the prompt, keeping only top-k in retrieval, and so on.

For LLM applications: overfitting often happens on the **eval set and the prompt**, not only in the gradient updates.

## Explanation

### Classic regularizers

| Method | Mechanism | Notes |
|--------|-----------|-------|
| L2/weight decay | penalizes large weights | a correct AdamW implementation is the key |
| Dropout | randomly drops neurons during training | off at inference |
| Early stopping | stop at the validation optimum | simple and strong |
| Data augmentation | widens the distribution | NLP augmentation needs semantic care |
| Label smoothing | softens one-hot | often improves calibration |

### “Implicit regularization” in LLM/RAG settings

- Shorten the prompt and trim the special-case list
- Don't drop the temperature to 0 to game the eval, then turn it back up in production
- Keep the golden set separate from the dev set; tuning against the held-out set is forbidden
- Use diversity constraints at the retrieval stage to avoid fitting only high-frequency documents

## Worked example

Case: classification fine-tuning.

- No regularization: epoch=10, train F1=0.99, val F1=0.71
- +early stopping (epoch=3) +weight decay: train 0.90, val 0.81
- +oversampling the rare class: rare-class val +0.09, overall dips 0.01 — accepted by the business

A prompt-overfitting experiment:

1. Iterating on the prompt over 40 dev items up to 95%
2. Freezing the prompt and running 40 items it had never seen → 68%
3. Conclusion: you need a larger stratified golden set, not more stacked special cases

## Interview trade-offs

| Means | Benefit | Cost |
|-------|---------|------|
| Early stopping | cheap | needs a reliable validation set |
| More, cleaner data | often the strongest | expensive, slow |
| Strong regularization | stable | may underfit |
| Tuning against the test set | “a high score” | fails both the interview and the delivery |

Saying “we locked the test set away, tuning uses only the dev set” is a strong signal.

## How FDEs use this in the field

1. Establish train/dev/test discipline (or golden-dev/held-out).
2. Treat prompt changes as “training” too: cap the number of tuning rounds and of peeks at the held-out set.
3. Monitor distribution drift in production; overfitting often shows up as “new intents collapse”.

## Related notes in this knowledge base

- [Evaluation (evals) and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- Same track: [04-Bias-variance trade-off](./04-bias-variance-trade-off.md), [06-Golden sets and eval sets](./06-golden-set-and-eval-set.md)

## References and sources

- Goodfellow, Deep Learning (the regularization chapter)
- Loshchilov & Hutter, Decoupled Weight Decay Regularization (AdamW)

## Quick checklist

A quick self-check before a delivery or an interview:

- Can you explain in business language what problem “overfitting and regularization” solves?
- Are success metrics, the definition of failure, and unacceptable side effects written down clearly?
- Do you distinguish reproducible offline signals from real online behavior?
- Have you prepared at least one counterexample showing when it does not apply?
- Are cost, latency, risk and operability written into the trade-off table?
- Have you agreed on a regression cadence and explicit owners?
- Do you avoid reporting a single total score, keeping slices and an error log?
- Have you spot-checked and calibrated labeling/judges?
- Are decisions recorded for later review (ADR/weekly report)?
- Is a rollback or degradation path prepared?
- Have this week's failure cases challenged the relevant assumptions?
- Does the customer understand the metric definitions and confidence intervals?

---

> Original concept note: overfitting and regularization.

## Commonly confused points

Around “overfitting and regularization”, the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, cycle time or risk has improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning several knobs at once**: nothing can be attributed, and the postmortem is all narrative.
4. **Ignoring labeling/rubric versions**: the metrics are not comparable, yet it gets spun as “the model got stronger”.
5. **No rollback story**: you can state the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring “overfitting and regularization” to an operable state, keep at minimum:

| Field/signal | Purpose |
|--------------|---------|
| request_id / trace_id | aligning offline, shadow and online runs |
| policy/model/prompt version | attribution and rollback |
| automatic score + manual spot-check flag | calibration and audit |
| latency percentiles and cost | keeping quality optimization from blowing the budget |
| error-class labels | driving the error log and golden-set feedback |

The logs must be able to answer: which change, for which kind of user, broke at which link in the chain.

## Anti-patterns

- Substituting public benchmarks for a customer-domain golden set, and writing leaderboard rank into acceptance criteria.
- Tuning repeatedly against the held-out set, then claiming good generalization.
- Only a happy-path demo, with no refusal, permission or tool-failure injection.
- Hiding confidence intervals and sample sizes when reporting.
- Letting the business side move the pass line “by feel” without touching the rubric text.

## One-week rollout cadence (example)

| Day | Action |
|-----|--------|
| D1 | write down the problem, the costs and the success definition; find the data owner |
| D2 | build a minimal reproducible script and a baseline score |
| D3 | strengthen with stratified sampling; annotate the contested items |
| D4 | make one single-variable improvement and compare |
| D5 | review the failure classes; update the error log and the gates |

If the baseline cannot be reproduced within five days, fix the data and the engineering first instead of switching to a bigger model.
