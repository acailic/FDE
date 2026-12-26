<!-- en-source: docs/10-概念课程/03-评测与ML基础/11-多臂老虎机Bandits.md sha256:cad69289610c709c443f709730040a14a6628151c6c7735b9a28ddd7ed374d4c -->
# Multi-armed bandits

## Intuition

Multi-armed bandits handle "earn while you learn": **explore** the unknown arms vs **exploit** the currently best arm. Compared with classic A/B they waste less traffic on "known-worse options", but they make physical interpretation and long-run causality harder.

FDE scenarios: prompt / model routing, recommended talk tracks, threshold selection — automatically tilting traffic under constraints.

## Explanation

### Algorithm intuition

| Algorithm | Intuition |
|------|------|
| ε-greedy | Explore randomly with probability ε |
| UCB | Optimistic confidence upper bound |
| Thompson Sampling | Pick an arm by sampling from the posterior |

Contextual bandits bring user / query features in; closer to reality, but more engineering work.

### Boundary with A/B

- Clean causal conclusions or regulatory audits needed → lean A/B
- Many arms and you want to cut harm fast → lean bandit
- Heavily delayed rewards (next-day complaints) → hard for a bandit; you need proxy rewards

## Worked example

Three-model routing: cheap / mid / strong. Reward = task success - λ·cost.

Thompson Sampling updates success / failure counts weekly; hard constraint: safety failures must never gain traffic automatically.

Conceptual pseudocode:

```python
for req in traffic:
    arm = sample_thompson(posteriors)
    reward = execute(arm, req)  # 0/1 or shaped
    update(posteriors[arm], reward)
```

## Interview trade-offs

Make clear in the interview: the reward definition is the product definition; a wrong reward optimizes toward filler and boilerplate. The trade-off is speed vs explainable causality.

## How FDEs use this in the field

1. Estimate the reward in shadow first, then run a bandit on a small traffic share.
2. Keep a human-quota arm (the expert policy) as the safety floor.
3. Treat cost and safety as hard constraints, not just terms inside the reward scalar.

## Related notes in this knowledge base

- Same track: [10-A/B, canary, and shadow testing](./10-ab-canary-shadow-testing.md), [12-Offline vs online evaluation](./12-offline-vs-online-eval.md)
- [Architecture decision tree](../../03-ai-in-production/architecture-decision-tree.md)

## References and sources

- Lattimore & Szepesvári, Bandit Algorithms
- Blogs / white papers on exploration strategies in industrial systems (concept level)

## Quick checklist

Quick self-check before delivery or an interview:

- Can you explain in business language what problem "multi-armed bandits" solves?
- Have you spelled out the success metric, the definition of failure, and unacceptable side effects?
- Have you separated offline, reproducible signals from real online behavior?
- Do you have at least one counterexample showing when it does not apply?
- Are cost, latency, risk, and operability written into the trade-off table?
- Have you agreed on a regression cadence and a clear owner?
- Do you avoid reporting a single overall score, keeping slices and an error log?
- Have you spot-checked calibration of the labeling / the judge?
- Are decisions recorded for later review (ADRs / weekly reports)?
- Is there a rollback or degraded path ready?
- Did this week's failure cases challenge the relevant assumptions?
- Does the customer understand the metric definitions and confidence intervals?

---

> Original concept note: Multi-armed bandits.

## Common points of confusion

Around "multi-armed bandits", the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption improved, cycle time shrank, or risk fell.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the review can only lean on storytelling.
4. **Ignoring labeling / rubric versions**: the metrics are not comparable, yet the story becomes "the model got stronger."
5. **No rollback story**: you can explain the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring "multi-armed bandits" to an operable state, keep at minimum:

| Field / signal | Purpose |
|-----------|------|
| request_id / trace_id | Align offline, shadow, and online |
| Policy / model / prompt version | Attribution and rollback |
| Auto score + human spot-check flag | Calibration and audit |
| Latency percentiles and cost | Keep quality optimization from blowing the budget |
| Error-type labels | Drive the error log and golden-set backfill |

Logs must be able to answer: which change, for which kind of user, broke at which stage.

## Anti-patterns

- Substituting a public benchmark for golden labels in the customer's domain, and writing the ranking into acceptance criteria.
- Tuning hyperparameters repeatedly on the held-out set, then claiming good generalization.
- Only a happy-path demo, with no refusals, no permission checks, and no tool-failure injection.
- Hiding confidence intervals and sample sizes in reports.
- Letting the business side move the pass line "by feel" instead of changing the rubric text.

## One-week implementation rhythm (example)

| Day | Action |
|----|------|
| D1 | Spell out the problem, the cost, and the definition of success; find the data owner |
| D2 | Stand up a minimal reproducible script and a baseline score |
| D3 | Reinforce with stratified sampling; label the contested items |
| D4 | Make one single-variable improvement and compare |
| D5 | Review the failure categories; update the error log and the gates |

If the baseline cannot be reproduced within five days, fix the data and engineering first instead of switching to a bigger model.

## The 60-second interview version

For "multi-armed bandits" I grab hold of three things: the definition must be measurable, the evidence must be repeatable, the launch must be controllable. I align on the business cost first, then pick metrics and gates, use offline regression to cover the known questions, use canary / shadow to control the blast radius, and write versions, cost, and rollback into the same table.
