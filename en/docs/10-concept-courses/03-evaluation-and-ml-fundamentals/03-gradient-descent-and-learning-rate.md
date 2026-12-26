<!-- en-source: docs/10-概念课程/03-评测与ML基础/03-梯度下降与学习率.md sha256:fa17e1133b4251df0e5bdc6df72b1c8d462890a936d694c099b95667d5425bf6 -->
# Gradient descent and the learning rate

## Intuition

The loss function is a valley's terrain map, the parameters are where you stand, and the **gradient** points up the steepest slope — stepping in the opposite direction takes you down. The **learning rate** is the step size: too large and you bounce back and forth, even diverge; too small and you crawl, and you may get stuck on a plateau.

Almost all modern training is **minibatch stochastic gradient (the SGD/Adam family)**: gradients are estimated from a batch of samples, and the noise actually helps escape sharp bad local minima.

## Explanation

### The update rule

\[\theta \leftarrow \theta - \eta \nabla_\theta L\]

- \(\eta\): the learning rate
- Momentum: carries velocity, reducing oscillation
- Adam: adapts the step size per dimension, friendly to sparse gradients, but generalization is sometimes worse than carefully tuned SGD

### Schedules

Common: warmup (small to large first, stabilizing large-model training) → cosine/linear decay. When fine-tuning an LLM the learning rate is often 1–2 orders of magnitude lower than in pretraining; LoRA can go slightly higher.

### Diagnostic signals

| Symptom | Likely cause | What to try |
|---------|--------------|-------------|
| loss turns NaN | step too large / numerically unstable | lower the lr, clip gradients |
| loss plateaus | lr too small or not enough data | raise the lr or check the data |
| train↓ val↑ | overfitting | early stopping / regularization |
| violent jitter between batches | batch too small | increase the batch or accumulate gradients |

## Worked example

Fine-tuning a classification head in the field: freeze the backbone, train only the last layer.

1. Run a 1-epoch smoke test for each of 3 lrs: 1e-3 / 1e-4 / 1e-5
2. Watch training CE and validation F1, not just the train loss
3. Pick whichever validates best, then run full epochs + early stopping

Pseudocode (conceptual):

```python
for step, batch in enumerate(loader):
    loss = model(batch)
    loss.backward()
    clip_grad_norm_(model.parameters(), 1.0)
    optimizer.step(); optimizer.zero_grad()
    scheduler.step()
```

## Interview trade-offs

A common interview trap: reciting the Adam formulas without being able to explain “why fine-tuning needs a small lr”. A better answer: pretrained features are already useful, and large steps would destroy the representations; at the application layer, use a small lr or adapters.

The trade-off: Adam converges fast and saves tuning effort; keep an SGD+momentum option when comparing against strong baselines.

## How FDEs use this in the field

1. When the customer asks to “just retrain it”, first ask about data volume, whether results can be validated, and whether the weights can be rolled back.
2. Write the lr, batch, epoch and seed into the training config and into logs like MLflow/W&B.
3. Continued training in production must keep shadow comparisons against the old model, to guard against catastrophic forgetting.

## Related notes in this knowledge base

- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- Same track: [04-Bias-variance trade-off](./04-bias-variance-trade-off.md), [15-Catastrophic forgetting](./15-catastrophic-forgetting.md), [22-Convex and non-convex optimization](./22-convex-and-non-convex-optimization.md)

## References and sources

- Goodfellow et al., Deep Learning (the optimization chapter)
- The original Adam paper: Kingma & Ba
- Practice notes on fine-tuning large models: smaller lr, warmup, gradient clipping

## Quick checklist

A quick run-through before a delivery or an interview:

- Can you explain in one sentence to a non-technical stakeholder what problem “gradient descent and the learning rate” solves?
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

> This is an original concept-track note: it builds transferable engineering judgment around “gradient descent and the learning rate”, not formulas to memorize.

## Common follow-up questions (brief answers)

**Q: Why does an FDE need to understand gradient descent and the learning rate?**  
A: Because customers buy operable outcomes, not a one-off demo; the concept determines how you set gates and communicate risk.

**Q: What is the minimal viable implementation?**  
A: A fixed handful of golden examples + one reproducible script + one trade-off table + an explicit pass line.

**Q: The easiest pitfall?**  
A: Substituting public leaderboards or gut feeling for customer-domain evaluation; or changing ten variables at once, so nothing can be attributed.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “gradient descent and the learning rate” still hold.

## Commonly confused points

Around “gradient descent and the learning rate”, the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, cycle time or risk has improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning several knobs at once**: nothing can be attributed, and the postmortem is all narrative.
4. **Ignoring labeling/rubric versions**: the metrics are not comparable, yet it gets spun as “the model got stronger”.
5. **No rollback story**: you can state the upside, but not how you would stop the bleeding.
