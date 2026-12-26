<!-- en-source: docs/10-概念课程/03-评测与ML基础/19-不平衡数据.md sha256:0b97746a9b66e5808924a47ad0c97baf3fce28ecbc4fe98f131d1426c9dfd5b8 -->
# Imbalanced data

## Intuition

When the positive class is only 1%, always predicting the negative class still gets 99% accuracy. Imbalance is not just a statistical problem; it is a **cost-asymmetry** problem: rare events tend to be more expensive.

## Explanation

### Toolbox

| Strategy | Notes |
|------|------|
| Change metrics | P/R/F1, PR-AUC, cost-sensitive |
| Resampling | oversample/undersample/SMOTE, etc. |
| Class weights | weighted loss |
| Threshold moving | chosen by validation cost |
| Two-stage | high-recall retriever + reranking |

LLM data: when an intent is extremely rare, synthesize with care; evaluation must be sliced.

## Worked example

Quality inspection with a 0.8% defect class. The 99.2%-accurate baseline is useless. Report recall at a fixed precision, and use a manual review queue to absorb the false positives.

## Interview trade-offs

Don't just throw around the term SMOTE; first cover metrics and the business process (human-in-the-loop).

## FDE usage

1. A single Accuracy number is banned in acceptance.
2. Give rare-class golden labels their own quota.
3. Monitor online class-prior drift.

## Related notes in this knowledge base

- Same track: [02 Precision, recall, F1](./02-precision-recall-f1.md), [16 Loss functions](./16-loss-functions.md)
- [Eval and guardrails](../../03-ai-in-production/eval-and-guardrails.md)

## References and sources

- He & Garcia, Learning from Imbalanced Data
- Discussions of why PR curves beat ROC curves (extreme imbalance)

## Common confusions

The most common conceptual confusions around "imbalanced data" in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, shorter cycle times, or lower risk.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on storytelling.
4. **Ignoring annotation/rubric versions**: the metrics are not comparable, yet the change is presented as "the model got stronger".
5. **No rollback story**: you can explain the gains clearly, but not how you would cut your losses.

## Metrics and logging recommendations

To bring "imbalanced data" to a state you can operate on, keep at minimum:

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

For "imbalanced data" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on the business cost, then pick metrics and quality gates, use offline regression to cover the known failure modes, use canary/shadow deployments to control the blast radius, and write versioning, cost, and rollback into the same table.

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

- Additional self-check 1: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 2: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 3: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 4: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 5: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 6: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 7: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 8: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 9: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 10: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 11: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 12: do this week's failure cases still support the hypotheses about "imbalanced data"?

- Additional self-check 13: do this week's failure cases still support the hypotheses about "imbalanced data"?
