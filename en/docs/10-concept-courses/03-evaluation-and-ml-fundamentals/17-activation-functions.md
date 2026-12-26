<!-- en-source: docs/10-概念课程/03-评测与ML基础/17-激活函数.md sha256:070d17d192d6c49d8811ad38bf0503a88276a0bb126f49547039db615ee1754b -->
# Activation functions

## Intuition

Without nonlinearity, a multi-layer network is equivalent to a single linear layer. **Activation functions** inject nonlinearity between affine transforms so the network can learn curved decision boundaries. Modern choices are commonly ReLU/GELU/SiLU; output layers may use Softmax/Sigmoid.

## Explanation

### Common families

| Name | Characteristics |
|------|------|
| Sigmoid/Tanh | Saturating; gradients struggle in deep networks |
| ReLU | Simple; can kill neurons |
| Leaky/ELU | Ease the dead zone |
| GELU/SiLU | Common in Transformers |

The hidden-layer activation affects how hard optimization is; the output activation must match the loss and the label semantics (probabilities vs logits).

## Worked example

A binary classification head mistakenly wired as two-output Softmax instead of one-output Sigmoid causes confusion around thresholds and calibration interpretation. Standardize on: output logits + BCEWithLogits.

## Interview trade-offs

The interview does not require memorizing every curve, but you must be able to explain "why nonlinearity is needed" and "how the output layer matches the loss".

## How FDEs use this in the field

1. When reproducing experiments, pin the activation and the framework defaults (GELU variants differ).
2. In explainability discussions, avoid treating internal activations as business probabilities.

## Related notes in this knowledge base

- Same track: [20-Neural network basics: from perceptron to MLP](../../../../docs/10-概念课程/03-评测与ML基础/20-神经网络基础感知机到MLP.md), [16-Loss functions](./16-loss-functions.md)

## References and sources

- Glorot/Bengio; the GELU paper
- The activation defaults in framework documentation

## Common points of confusion

The conceptual mix-ups seen most often in the field around "activation functions":

1. **Treating proxy metrics as business outcomes**: a higher technical score does not mean adoption, cycle time, or risk actually improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on narrative.
4. **Ignoring annotation/rubric versions**: metrics are not comparable, yet the change gets sold as "the model got stronger".
5. **No rollback story**: you can state the upside clearly but cannot explain how to cut your losses.

## Metrics and logging recommendations

To put "activation functions" into an operable state, keep at minimum:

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

For "activation functions" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on business cost, then choose metrics and gates, use offline regression to cover the known cases, use canary/shadow deployments to control the blast radius, and write versions, cost, and rollback into the same table.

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

- Extra self-check 1: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 2: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 3: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 4: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 5: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 6: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 7: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 8: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 9: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 10: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 11: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 12: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 13: do this week's failure cases still support the hypothesis about "activation functions"?

- Extra self-check 14: do this week's failure cases still support the hypothesis about "activation functions"?
