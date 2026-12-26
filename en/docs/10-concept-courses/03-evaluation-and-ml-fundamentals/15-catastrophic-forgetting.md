<!-- en-source: docs/10-概念课程/03-评测与ML基础/15-灾难性遗忘.md sha256:791c843af0acf060b30049ee2f6d3b4750606046e8e5a77a2601acc021790de2 -->
# Catastrophic forgetting

## Intuition

When a neural network learns a new task and performance on old tasks drops sharply, that is **catastrophic forgetting**. Continued fine-tuning, feeding only new business corpora, or frequently swapping adapters can all make the model suddenly unable to answer policy questions it handled fine last year.

## Explanation

### Mitigation approaches

| Method | Intuition |
|------|------|
| Replay | Mix in old samples and retrain |
| Regularization constraints (EWC etc.) | Lock important weights |
| Multi-task/joint training | See all domains at once |
| Adapter isolation | New LoRA per new domain, routing to select |
| Frozen backbone | Train only the head / retrieval side |

A RAG architecture is usually more resistant to forgetting than "pouring knowledge into the weights": knowledge lives in the index, and the model focuses on reasoning and instruction-following.

## Worked example

A new policy goes live; after fine-tuning, new questions score 85% while old-policy QA falls from 90% to 60%. Handling: replay 30% of the old golden data; or route new-policy questions to a separate LoRA; include a hard old-policy set in the regression suite.

## Interview trade-offs

Trade-offs: joint training is stable but heavy; multiple adapters are flexible but add orchestration complexity. In interviews, tie this to continual learning and release gates.

## How FDEs use this in the field

1. Any continued training must run the "legacy-capability golden set".
2. Weigh index updates vs weight updates first.
3. Version the weights and support one-click rollback.

## Related notes in this knowledge base

- Same track: [03-Gradient descent and learning rate](./03-gradient-descent-and-learning-rate.md), [05-Overfitting and regularization](../../../../docs/10-概念课程/03-评测与ML基础/05-过拟合与正则化.md)
- [RAG in practice: the essentials](../../03-ai-in-production/rag-practice-essentials.md)

## References and sources

- Classic catastrophic forgetting literature such as McCloskey & Cohen and French
- Engineering practice for LoRA/adapter routing

## Common points of confusion

The conceptual mix-ups seen most often in the field around "catastrophic forgetting":

1. **Treating proxy metrics as business outcomes**: a higher technical score does not mean adoption, cycle time, or risk actually improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on narrative.
4. **Ignoring annotation/rubric versions**: metrics are not comparable, yet the change gets sold as "the model got stronger".
5. **No rollback story**: you can state the upside clearly but cannot explain how to cut your losses.

## Metrics and logging recommendations

To put "catastrophic forgetting" into an operable state, keep at minimum:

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

For "catastrophic forgetting" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on business cost, then choose metrics and gates, use offline regression to cover the known cases, use canary/shadow deployments to control the blast radius, and write versions, cost, and rollback into the same table.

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

- Extra self-check 1: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 2: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 3: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 4: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 5: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 6: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 7: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 8: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 9: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 10: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 11: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 12: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?

- Extra self-check 13: do this week's failure cases still support the hypothesis about "catastrophic forgetting"?
