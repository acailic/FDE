<!-- en-source: docs/10-概念课程/03-评测与ML基础/04-偏差方差权衡.md sha256:59186053244e37aae49fdbfa3669734049fdd16172329c183a27038fc51171d7 -->
# The bias-variance trade-off

## Intuition

Model errors break down into two flavors: **bias** — a systematic lean onto wrong assumptions that stays wrong even with fresh data; **variance** — being allergic to the training samples, so a different batch changes the answers. Total error ≈ bias² + variance + noise.

Underfitting is like tracing a curve with a straightedge (high bias); overfitting is like threading a polyline through every noisy point (high variance). In the FDE field you more often see “a prompt overfit to a 20-item golden set” or “hard-coded rules that kill the entire long tail”.

## Explanation

### One unified view

| Symptom | Training performance | Validation performance | Common prescription |
|---------|----------------------|------------------------|---------------------|
| High bias | poor | poor | stronger model / better features / loosen assumptions |
| High variance | very good | poor | more data / regularization / simplification / early stopping |
| Data-noise ceiling | stuck on both | stuck on both | clean the labels, redefine the task |

In deep learning, phenomena like “double descent” show that the curve need not be unimodal, but **diagnosis still starts from the train/val gap and the error types** — no need to reach for mysticism first.

### Mapping to LLM systems

- Piling 30 special cases into the prompt → low variance on the golden set, high variance on the real distribution
- Model too small / too few tools → high bias; no amount of prompt tuning is enough
- Labels inconsistent with each other → a noise ceiling; swapping models will not lift it

## Worked example

Project: internal knowledge Q&A.

1. Baseline: small model + short prompt, 62% golden-set accuracy, errors mostly “not enough knowledge” → leaning bias
2. With RAG it reaches 78%; the remaining errors are mostly retrieving the wrong chunk and answering anyway → add the guardrail “refuse when there is no evidence”
3. To game the golden set, 15 shortcut rules are added: the golden-set score climbs to 91%, but pilot users drop to 70% → classic high variance / eval overfitting

Response: pull back the shortcuts; expand and stratify the golden set; use the online adoption rate as the outer loop.

Logging template:

| Change | train/golden | Held-out set | Online proxy metric | Verdict |
|--------|--------------|--------------|---------------------|---------|
| +rule pack | +12% | -4% | adoption -8% | high variance, roll back |

## Interview trade-offs

Interviewers love asking: how do you decide between adding complexity and adding data? Answer: **check whether training has already fit; if training is still bad, reduce bias first; if training is great but validation is bad, reduce variance.** Do not just talk vaguely about “more layers”.

The trade-off table: a bigger model reduces bias but adds cost and variance risk; more rules reduce local bias but add maintenance variance.

## How FDEs use this in the field

1. For every prompt/retrieval change, keep the three columns “golden / held-out / online”.
2. When you see train≫val, expand data and simplify first; only then talk about a bigger model.
3. Align with the customer on “irreducible noise”: when historical tickets contradict each other, the metrics have a ceiling.

## Related notes in this knowledge base

- [Two-loop LLM evaluation](../../03-ai-in-production/llm-eval-double-loop.md)
- [Evaluation (evals) and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- Same track: [05-Overfitting and regularization](./05-overfitting-and-regularization.md), [06-Golden sets and eval sets](./06-golden-set-and-eval-set.md)

## References and sources

- Hastie et al., Elements of Statistical Learning (bias-variance)
- Modern supplement: surveys on double descent (good to know; the classic diagnostics still rule in the field)

## Quick checklist

A quick self-check before a delivery or an interview:

- Can you explain in business language what problem “the bias-variance trade-off” solves?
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

> Original concept note: the bias-variance trade-off.

## Commonly confused points

Around “the bias-variance trade-off”, the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, cycle time or risk has improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning several knobs at once**: nothing can be attributed, and the postmortem is all narrative.
4. **Ignoring labeling/rubric versions**: the metrics are not comparable, yet it gets spun as “the model got stronger”.
5. **No rollback story**: you can state the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring “the bias-variance trade-off” to an operable state, keep at minimum:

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
