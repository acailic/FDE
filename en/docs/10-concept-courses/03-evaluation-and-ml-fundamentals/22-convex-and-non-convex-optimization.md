<!-- en-source: docs/10-概念课程/03-评测与ML基础/22-凸与非凸优化.md sha256:1e94e8f846860e35d4f4702af90e8d2cad62a51b7d1146500c3b52191da69552 -->
# Convex and non-convex optimization

## Intuition

**Convex** problems: a local optimum is the global one, and the shape is a bowl. **Non-convex**: many peaks and saddles — deep networks belong to this class, yet they can often be trained to a usable solution. What engineering cares about: whether initialization, step size, and the landscape are "friendly enough".

## Explanation

### Meaning

- Convex: logistic regression, the dual of some SVMs — strong guarantees possible
- Non-convex: deep networks, matrix factorization — relies on heuristics and extensive practice

The modern view that saddle points matter more than bad local minima explains why SGD noise helps. But **trainable ≠ already optimal**; you still need a validation set and multiple seeds.

## Worked example

The same MLP across three seeds differs by 3 F1 points — report the mean ± variance, not a single peak run.

## Interview trade-offs

In interviews: you don't have to prove theorems, but you must explain "how evaluation and reproducibility constrain risk when there is no global guarantee".

## FDE usage

1. Back important conclusions with multiple seeds / multiple data folds.
2. Write the hyperparameter search budget into the plan.

## Related notes in this knowledge base

- Same track: [03 Gradient descent and learning rate](./03-gradient-descent-and-learning-rate.md), [04 Bias-variance trade-off](./04-bias-variance-trade-off.md)

## References and sources

- Boyd, Convex Optimization (convexity basics)
- Surveys of deep learning optimization (saddle points and generalization)

## Common confusions

The most common conceptual confusions around "convex and non-convex optimization" in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, shorter cycle times, or lower risk.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on storytelling.
4. **Ignoring annotation/rubric versions**: the metrics are not comparable, yet the change is presented as "the model got stronger".
5. **No rollback story**: you can explain the gains clearly, but not how you would cut your losses.

## Metrics and logging recommendations

To bring "convex and non-convex optimization" to a state you can operate on, keep at minimum:

| Field / signal | Purpose |
|-----------|------|
| request_id / trace_id | aligning offline, shadow, and online |
| policy/model/prompt version | attribution and rollback |
| automatic scores + manual spot-check labels | calibration and auditing |
| latency percentiles and cost | keeping quality optimization from blowing the budget |
| error class labels | driving the error log and golden-label backfill |

Logs must be able to answer: which change, for which type of user, and at which step it broke.

## Anti-patterns

- Using a public benchmark in place of customer-domain golden data, and writing the ranking into acceptance.
- Tuning hyperparameters repeatedly on the held-out set, then claiming good generalization.
- Only a happy-path demo, with no refusals, permissions, or tool-failure injection.
- Hiding confidence intervals and sample sizes in reports.
- Letting the business side move the passing threshold "by feel" without changing the rubric text.

## One-week implementation cadence (example)

| Day | Action |
|----|------|
| D1 | write down the problem, the cost, and the definition of success; find the data owner |
| D2 | build a minimal reproducible script and a baseline score |
| D3 | strengthen with stratified sampling; annotate the contested items |
| D4 | make one single-variable improvement and compare |
| D5 | review the failing classes; update the error log and quality gates |

If the baseline cannot be reproduced within five days, fix the data and engineering first instead of switching to a bigger model.

## 60-second interview version

For "convex and non-convex optimization" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on the business cost, then pick metrics and quality gates, use offline regression to cover the known failure modes, use canary/shadow deployments to control the blast radius, and write versioning, cost, and rollback into the same table.

## Quick-reference checklist

- Can you explain in business language what problem this topic solves?
- Are the success metrics, the definition of failure, and the unacceptable side effects written down clearly?
- Do you distinguish offline reproducible signals from real online behavior?
- Do you have at least one counterexample showing when this does not apply?
- Are cost, latency, risk, and operability written into the trade-off table?
- Have you agreed on a regression cadence and a clear owner?
- Do you avoid reporting only a single overall score, keeping slices and the error log?
- Have you spot-checked the calibration of annotations and judges?
- Are decisions recorded so they can be reviewed afterwards?
- Is there a rollback or degradation path?

- Additional self-check 1: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 2: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 3: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 4: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 5: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 6: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 7: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 8: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 9: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 10: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 11: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 12: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 13: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 14: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 15: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?

- Additional self-check 16: do this week's failure cases still support the hypotheses about "convex and non-convex optimization"?
