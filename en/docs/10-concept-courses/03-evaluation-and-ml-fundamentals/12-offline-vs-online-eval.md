<!-- en-source: docs/10-概念课程/03-评测与ML基础/12-离线vs在线评测.md sha256:75d16df4445677ecafd79d6660a87f21318105c85b9d3497dfa23bf11146cc6e -->
# Offline vs online evaluation

## Intuition

**Offline**: a fixed set, reproducible, answering "did the change make any known question worse". **Online**: real traffic and behavior, answering "are users and the business better off". The gap itself is a signal: the set does not resemble reality, or the product metrics lag / are noisy.

FDEs commonly run a double loop: the inner loop iterates fast offline, the outer loop proves the net win online / in CI.

## Explanation

### Comparison

| Dimension | Offline | Online |
|------|------|------|
| Repeatability | Strong | Weak (nondeterminism + distribution shift) |
| Realism | Limited by the set | Strong |
| Feedback speed | Minutes | Hours–weeks |
| Risk | Overfitting the set | Real harm |

Online metrics: adoption, re-asks, escalations, CSAT, task completion, complaints, time under human takeover. Watch for selection bias (who is willing to click like).

###  bridging

Feed online samples back into the golden set; add adversarial questions for the topics that fail; recalibrate the judge on a schedule.

## Worked example

Story: the offline judge score went up 6%, but the re-ask rate went up 10% after launch. The review found the golden set skewed toward "short answers" while users wanted steps. So the rubric's "completeness" was revised, and offline and online came back into alignment.

Gate suggestions:

- PR: offline smoke tests
- Release: held-out offline set + safety set
- Post-release: canary online guardrails

## Interview trade-offs

Avoid using a perfect offline score to pressure the customer into full rollout; equally, avoid skipping offline entirely and relying purely on an online "gut feeling". In the interview, stress the closed loop.

## How FDEs use this in the field

1. Make every loop's owner and cadence explicit.
2. Dashboards put offline scores and online proxy metrics side by side.
3. Distribution-drift alerts trigger more sampling and re-labeling.

## Related notes in this knowledge base

- [LLM eval double loop](../../03-ai-in-production/llm-eval-double-loop.md)
- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- Same track: [06-Golden datasets and eval sets](./06-golden-set-and-eval-set.md), [10-A/B, canary, and shadow testing](./10-ab-canary-shadow-testing.md)

## References and sources

- Awesome FDE / the industrial LLM eval double-loop idea (conceptually aligned; this note is a rewrite)
- Kohavi's online-experiment thinking and the limits of offline replay

## Quick checklist

Quick self-check before delivery or an interview:

- Can you explain in business language what problem "offline vs online evaluation" solves?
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

> Original concept note: Offline vs online evaluation.

## Common points of confusion

Around "offline vs online evaluation", the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption improved, cycle time shrank, or risk fell.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the review can only lean on storytelling.
4. **Ignoring labeling / rubric versions**: the metrics are not comparable, yet the story becomes "the model got stronger."
5. **No rollback story**: you can explain the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring "offline vs online evaluation" to an operable state, keep at minimum:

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

For "offline vs online evaluation" I grab hold of three things: the definition must be measurable, the evidence must be repeatable, the launch must be controllable. I align on the business cost first, then pick metrics and gates, use offline regression to cover the known questions, use canary / shadow to control the blast radius, and write versions, cost, and rollback into the same table.

## Quick checklist

- Can you explain in business language what problem this topic solves?
- Have you spelled out the success metric, the definition of failure, and unacceptable side effects?
- Have you separated offline, reproducible signals from real online behavior?
- Do you have at least one counterexample showing when it does not apply?
- Are cost, latency, risk, and operability written into the trade-off table?
- Have you agreed on a regression cadence and a clear owner?
- Do you avoid reporting a single overall score, keeping slices and an error log?
- Have you spot-checked calibration of the labeling / the judge?
- Are decisions recorded for later review?
- Is there a rollback or degraded path ready?
