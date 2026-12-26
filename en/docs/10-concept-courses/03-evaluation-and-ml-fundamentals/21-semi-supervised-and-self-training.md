<!-- en-source: docs/10-概念课程/03-评测与ML基础/21-半监督与自训练.md sha256:8eed73c82b8bec14486f0207c79c64c4edee48da604202d86d2cc35a67b751d1 -->
# Semi-supervised learning and self-training

## Intuition

When labels are scarce and unlabeled data is abundant, **semi-supervised** learning exploits the structure of the unlabeled data; **self-training** uses the model's own pseudo-labels to retrain itself. Like synthetic data, its strength is scaling and its danger is self-confirmation bias.

## Explanation

### Method intuition

| Method | Intuition |
|------|------|
| Pseudo-labeling | high-confidence predictions used as labels |
| Teacher-Student | the teacher produces pseudo-labels, the student learns |
| Consistency | predictions should agree under augmentation |
| Active learning | pick the most valuable samples for humans to label |

Key points: a confidence threshold, periodic manual calibration, and held-out true labels that never take part in pseudo-labeling.

## Worked example

Document type classification with only 300 labels. After self-training expanded the set to 3k, the validation score rose, but one rare class was swallowed entirely — add a per-class minimum-recall constraint and manual re-annotation.

## Interview trade-offs

The trade-off: active learning is often cheaper than blind pseudo-labeling. In interviews, talk about confirmation bias.

## FDE usage

1. Tag provenance in the pseudo-label pipeline.
2. Combine with a semi-automatic annotation platform; experts fix the boundary cases.

## Related notes in this knowledge base

- Same track: [13 Synthetic data generation](./13-synthetic-data-generation.md), [07 Calibration and uncertainty](./07-calibration-and-uncertainty.md)

## References and sources

- Classic semi-supervised learning surveys; modern methods such as FixMatch (as needed)

## Common confusions

The most common conceptual confusions around "semi-supervised learning and self-training" in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, shorter cycle times, or lower risk.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on storytelling.
4. **Ignoring annotation/rubric versions**: the metrics are not comparable, yet the change is presented as "the model got stronger".
5. **No rollback story**: you can explain the gains clearly, but not how you would cut your losses.

## Metrics and logging recommendations

To bring "semi-supervised learning and self-training" to a state you can operate on, keep at minimum:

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

For "semi-supervised learning and self-training" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on the business cost, then pick metrics and quality gates, use offline regression to cover the known failure modes, use canary/shadow deployments to control the blast radius, and write versioning, cost, and rollback into the same table.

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

- Additional self-check 1: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 2: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 3: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 4: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 5: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 6: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 7: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 8: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 9: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 10: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 11: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 12: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 13: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 14: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?

- Additional self-check 15: do this week's failure cases still support the hypotheses about "semi-supervised learning and self-training"?
