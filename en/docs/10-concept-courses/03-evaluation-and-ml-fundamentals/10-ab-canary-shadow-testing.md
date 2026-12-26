<!-- en-source: docs/10-概念课程/03-评测与ML基础/10-AB-金丝雀-影子测试.md sha256:cd540ed1205668d0bb64a7d8cc3b69bb5b7e01c8d805c718831acb6e77a66527 -->
# A/B, canary, and shadow testing

## Intuition

Launching a new policy has three common forms of "exposure control": **A/B** splits user traffic and compares metrics; **canary** first releases a small share of real traffic and watches; **shadow** runs the new system alongside the traffic without affecting users, only comparing outputs.

The purpose in every case: control the blast radius under uncertainty and get attributable evidence.

## Explanation

### Comparison

| Mode | Visible to users | Main risk | Best for |
|------|----------|----------|------|
| A/B | Yes | Noisy metrics, ethical / business constraints | Product experience optimization |
| Canary | Partially | Still causes real harm | Progressive rollout |
| Shadow | No | Costs run twice; inconsistent behavior is hard to compare | High-risk replacement |

LLM specifics: stochastic outputs, latency tails, asymmetric costs; fix the seed, or compare rubric scores instead of literal text; monitor P95/P99 and \$/request.

### Statistical intuition

Define the minimum detectable effect and the sample size first; AI projects often post "false wins" because the sample is too small. Guardrail metrics (safety, complaints) need more sensitive stop-loss rules.

## Worked example

Replacing prompt v2:

1. One week in shadow: record v1/v2 judge scores and human spot checks
2. Canary 5% → 20%: watch the escalation rate and error tickets
3. Confirm cost stays within budget before full rollout

Rollback switches: feature flags + the old prompt version + the old index alias.

## Interview trade-offs

| Scenario | Better mode |
|------|----------|
| High compliance risk | Shadow → small canary |
| Copy / UX | A/B |
| Infrastructure replacement | Canary + error budgets |

Avoid: "roll out to everyone first and ask questions later" with no stop-loss.

## How FDEs use this in the field

1. The release checklist includes: metrics, guardrails, sample size, rollback owner.
2. Set expectations with the customer that "the experiment window may wobble".
3. Align shadow comparisons on the same request id.

## Related notes in this knowledge base

- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- Same track: [12-Offline vs online evaluation](./12-offline-vs-online-eval.md), [11-Multi-armed bandits](./11-multi-armed-bandits.md)
- Track 04: [20-SLO, SLI, and error budgets](../04-production-system-design/20-slo-sli-and-error-budgets.md)

## References and sources

- Kohavi et al., Trustworthy Online Controlled Experiments
- SRE progressive-release practice

## Quick checklist

Quick self-check before delivery or an interview:

- Can you explain in business language what problem "A/B, canary, and shadow testing" solves?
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

> Original concept note: A/B, canary, and shadow testing.

## Common points of confusion

Around "A/B, canary, and shadow testing", the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption improved, cycle time shrank, or risk fell.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the review can only lean on storytelling.
4. **Ignoring labeling / rubric versions**: the metrics are not comparable, yet the story becomes "the model got stronger."
5. **No rollback story**: you can explain the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring "A/B, canary, and shadow testing" to an operable state, keep at minimum:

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

For "A/B, canary, and shadow testing" I grab hold of three things: the definition must be measurable, the evidence must be repeatable, the launch must be controllable. I align on the business cost first, then pick metrics and gates, use offline regression to cover the known questions, use canary / shadow to control the blast radius, and write versions, cost, and rollback into the same table.
