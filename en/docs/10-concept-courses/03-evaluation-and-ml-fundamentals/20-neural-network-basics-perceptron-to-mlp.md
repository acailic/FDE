<!-- en-source: docs/10-概念课程/03-评测与ML基础/20-神经网络基础感知机到MLP.md sha256:e4f32ba5b138473bce347bc2198d9c91c447a984626b8d412ca0d513b6664336 -->
# Neural network basics: from the perceptron to MLP

## Intuition

A **perceptron** handles linearly separable binary classification; stack multiple layers with activations and it becomes a **multilayer perceptron (MLP)**, able to approximate complex functions. The FFN inside today's Transformers is essentially still an MLP block.

## Explanation

### Structure

One layer: \(y=\sigma(Wx+b)\). An MLP: linear and nonlinear alternating. Capacity grows with width and depth, but it needs regularization and data.

Training relies on backpropagation to distribute gradients; residual connections / normalization make deeper networks trainable.

Relation to "prompt engineering": at the application layer you often don't train the whole network, but understanding MLPs helps the conversation: representations living in a geometric space, linear probes, adapter insertion points, and so on.

## Worked example

Use an MLP to classify tabular features as a baseline, then match it against tree models; if the MLP is clearly worse, first check feature scaling and class imbalance before talking about depth.

## Interview trade-offs

In interviews: draw the data flow of a three-layer MLP; explain why nonlinearity is needed; compare against a logistic regression baseline.

## FDE usage

1. When the customer wants to "go deep", first ask about data volume and the baseline.
2. If retrieval + rules can solve it, don't force a trained model.

## Related notes in this knowledge base

- Same track: [17 Activation functions](./17-activation-functions.md), [22 Convex and non-convex optimization](./22-convex-and-non-convex-optimization.md), [03 Gradient descent and learning rate](./03-gradient-descent-and-learning-rate.md)

## References and sources

- Rosenblatt Perceptron; Cybenko's universal approximation intuition
- Modern: where the Transformer FFN sits as an MLP

## Common confusions

The most common conceptual confusions around "neural network basics: from the perceptron to MLP" in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, shorter cycle times, or lower risk.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on storytelling.
4. **Ignoring annotation/rubric versions**: the metrics are not comparable, yet the change is presented as "the model got stronger".
5. **No rollback story**: you can explain the gains clearly, but not how you would cut your losses.

## Metrics and logging recommendations

To bring "neural network basics: from the perceptron to MLP" to a state you can operate on, keep at minimum:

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

For "neural network basics: from the perceptron to MLP" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on the business cost, then pick metrics and quality gates, use offline regression to cover the known failure modes, use canary/shadow deployments to control the blast radius, and write versioning, cost, and rollback into the same table.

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

- Additional self-check 1: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 2: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 3: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 4: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 5: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 6: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 7: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 8: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 9: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 10: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 11: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 12: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 13: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 14: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 15: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?

- Additional self-check 16: do this week's failure cases still support the hypotheses about "neural network basics: from the perceptron to MLP"?
