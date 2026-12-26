<!-- en-source: docs/10-概念课程/03-评测与ML基础/16-损失函数.md sha256:b85acd6882a33603a2381da21c3c19e99795f7a8eeaf9362515d5c1e3eedcca2 -->
# Loss functions

## Intuition

The loss = what you allow the optimizer to "care about". Pick the wrong loss, and even beautiful metrics may mean you optimized toward the wrong behavior. Classification usually uses cross-entropy; regression uses MSE/MAE; retrieval uses contrastive losses; ranking uses pairwise hinge and the like.

## Explanation

### Selection map

| Task | Common losses | Notes |
|------|----------|------|
| Multi-class classification | CE | Can be weighted when imbalanced |
| Multi-label | BCE | Threshold set separately |
| Regression | MSE/MAE/Huber | Sensitivity to outliers |
| Metric learning | contrastive/InfoNCE | Temperature is critical |
| Generation | NLL/CE | Ties to PPL |

When business costs are asymmetric: weighted CE, focal loss, or a two-stage setup (recall loss + precision constraint).

The alignment stage also has "preference losses" such as RLHF/DPO, which optimize comparisons rather than single-point ground truth.

## Worked example

Fraud detection: overall CE is low, but missed detections are expensive. Switch to weighted CE with `weight_pos=5`, and report recall. Offline F1 dips slightly while simulated business losses fall.

## Interview trade-offs

Interview: be able to explain "why accuracy is not used as the loss"; be able to discuss how the loss and the evaluation metric can differ.

## How FDEs use this in the field

1. Treat a loss change as a major change: rerun the golden set and slices.
2. Document how the loss maps to business cost.

## Related notes in this knowledge base

- Same track: [01-Information theory: entropy, cross-entropy, KL, perplexity](./01-entropy-cross-entropy-kl-perplexity.md), [19-Imbalanced data](./19-imbalanced-data.md)
- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)

## References and sources

- The loss chapters of standard deep learning textbooks
- The original Focal Loss and InfoNCE papers (read in depth as needed)

## Common points of confusion

The conceptual mix-ups seen most often in the field around "loss functions":

1. **Treating proxy metrics as business outcomes**: a higher technical score does not mean adoption, cycle time, or risk actually improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on narrative.
4. **Ignoring annotation/rubric versions**: metrics are not comparable, yet the change gets sold as "the model got stronger".
5. **No rollback story**: you can state the upside clearly but cannot explain how to cut your losses.

## Metrics and logging recommendations

To put "loss functions" into an operable state, keep at minimum:

| Field/signal | Purpose |
|-----------|------|
| request_id / trace_id | Align offline, shadow, and online results |
| Policy/model/prompt version | Attribution and rollback |
| Automatic score + manual spot-check flag | Calibration and audit |
| Latency percentiles and cost | Keep quality optimization from blowing the budget |
| Error-class labels | Drive the error catalog and golden-set feedback |

Logs must be able to answer: which change, for which type of user, broke at which stage.

## Anti-patterns

- Using public benchmarks as a substitute for customer-domain golden sets, and writing leaderboard rankings into acceptance criteria.
- Tuning repeatedly against the held-out set, then claiming good generalization.
- Demos that only cover the happy path, with no refusals, permissions, or tool-failure injection.
- Hiding confidence intervals and sample sizes when reporting.
- Letting the business side move the pass line "by feel" instead of revising the rubric text.

## One-week implementation cadence (example)

| Day | Action |
|----|------|
| D1 | Write out the problem, the cost, and the definition of success; find the data owner |
| D2 | Build a minimal reproducible script and a baseline score |
| D3 | Strengthen with stratified sampling; flag contentious items |
| D4 | Make one single-variable improvement and compare |
| D5 | Review failure classes; update the error catalog and the gates |

If you cannot reproduce the baseline within five days, fix data and engineering first instead of switching to a bigger model.

## 60-second interview version

For "loss functions" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on business cost, then choose metrics and gates, use offline regression to cover the known cases, use canary/shadow deployments to control the blast radius, and write versions, cost, and rollback into the same table.

## Quick checklist

- Can you explain in business language what problem this topic solves?
- Are success metrics, the definition of failure, and unacceptable side effects written out clearly?
- Do you distinguish offline reproducible signals from real online behavior?
- Do you have at least one counterexample showing when this does not apply?
- Are cost, latency, risk, and operability written into the trade-off table?
- Is a regression cadence and a clear owner agreed on?
- Do you avoid reporting a single total score, keeping slices and the error catalog?
- Have annotations/judges been spot-checked for calibration?
- Are decisions recorded so they can be reviewed later?
- Is a rollback or degradation path prepared?

- Extra self-check 1: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 2: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 3: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 4: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 5: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 6: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 7: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 8: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 9: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 10: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 11: do this week's failure cases still support the hypothesis about "loss functions"?

- Extra self-check 12: do this week's failure cases still support the hypothesis about "loss functions"?
