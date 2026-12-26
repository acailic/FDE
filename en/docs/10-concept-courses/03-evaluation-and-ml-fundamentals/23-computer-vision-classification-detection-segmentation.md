<!-- en-source: docs/10-概念课程/03-评测与ML基础/23-计算机视觉分类检测分割.md sha256:1b4d5e675f66ea0f81a4c75d394e722808f9b27441ba8475c8fe5f3c88870cba -->
# Computer vision: classification, detection, segmentation

## Intuition

The three problem types differ in granularity: **classification** labels the whole image; **detection** boxes the individual instances and their classes; **segmentation** produces pixel-level masks (semantic / instance). Evaluation and annotation costs climb steeply with granularity.

## Explanation

### Comparison

| Task | Output | Common metrics |
|------|------|----------|
| Classification | class | Acc/F1 |
| Detection | box + class | mAP |
| Semantic segmentation | pixel class | mIoU |
| Instance segmentation | mask + instance | mask AP |

On the industrial floor: lighting/power and domain shift (lab → production line) are often larger than the differences between model architectures. Multimodal LLMs answering questions about images still need task-specific evaluation; a demo alone won't do.

## Worked example

Production-line defects: first classify "defective or not", then run detection and localization on the hard cases; segmentation is reserved for cases where area must be measured. Phasing the work cuts annotation cost.

## Interview trade-offs

The trade-off: the finer the granularity, the more it costs. An FDE should ask back what minimum visual granularity the decision actually requires.

## FDE usage

1. During site surveys, look for domain shift in lighting / lenses / machine models.
2. Golden data includes slices across shifts and across production lines.

## Related notes in this knowledge base

- [POC to production](../../02-delivery-methodology/poc-to-production.md)
- Same track: [02 Precision, recall, F1](./02-precision-recall-f1.md), [19 Imbalanced data](./19-imbalanced-data.md)

## References and sources

- COCO/mAP definitions; IoU basics
- Field practice on domain shift in industrial vision

## Common confusions

The most common conceptual confusions around "computer vision: classification, detection, segmentation" in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, shorter cycle times, or lower risk.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on storytelling.
4. **Ignoring annotation/rubric versions**: the metrics are not comparable, yet the change is presented as "the model got stronger".
5. **No rollback story**: you can explain the gains clearly, but not how you would cut your losses.

## Metrics and logging recommendations

To bring "computer vision: classification, detection, segmentation" to a state you can operate on, keep at minimum:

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

For "computer vision: classification, detection, segmentation" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on the business cost, then pick metrics and quality gates, use offline regression to cover the known failure modes, use canary/shadow deployments to control the blast radius, and write versioning, cost, and rollback into the same table.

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

- Additional self-check 1: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 2: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 3: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 4: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 5: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 6: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 7: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 8: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 9: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 10: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 11: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 12: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 13: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?

- Additional self-check 14: do this week's failure cases still support the hypotheses about "computer vision: classification, detection, segmentation"?
