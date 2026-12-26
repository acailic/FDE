<!-- en-source: docs/10-概念课程/03-评测与ML基础/07-校准与不确定性.md sha256:c5e4c2441cafe32202e0c1799f99e08353a54fb2c32fc6cefcc7987d7f9ba9e4 -->
# Calibration and uncertainty

## Intuition

**Calibration**: when a model says "70% confident", is it actually right about 70% of the time over the long run? Accurate yet overconfident, or correct yet too timid to say so — either way decisions suffer.

Uncertainty comes in two kinds: **aleatoric uncertainty** (noise in the data) and **epistemic uncertainty** (what the model has never seen). A RAG system that lacks evidence should show high uncertainty and refuse / escalate, not fabricate fluently.

## Explanation

### Metrics

- Reliability diagram: confidence buckets vs actual hit rate
- ECE (Expected Calibration Error): a weighted average of per-bucket bias
- Brier score: an overall score for probabilistic predictions

For classification, temperature scaling can fit a T on a validation set; tree models can use isotonic regression. A generative model's self-reported confidence is often inaccurate, so it needs external signals: retrieval scores, self-consistency, tool-based checks.

### Practical proxies for LLMs

| Signal | Usage | Limitation |
|------|------|------|
| Gap in top retrieval scores | Small gap → uncertain | Quantiles need calibration |
| Agreement rate across multiple samples | Low agreement → be cautious | Cost × N |
| Whether citations are present | Downweight when absent | Fake citations |
| Judge confidence | Auxiliary | Needs calibration |

## Worked example

Ticket-priority classification: the model outputs P(high). After launch, of the samples scored 0.9 only 0.6 were truly high — the ECE was bad.

Remediation:

1. Learn a temperature T on the validation set
2. Re-pick decision thresholds based on cost
3. For slices with bad ECE (new business lines), use a separate model or rules

RAG: if the cosine-score gap between top1 and top2 is < τ, force the reply "I'm not sure — escalated to a human."

## Interview trade-offs

Interview point: reciting ECE matters less than being able to say "high-risk actions need independent verification; never trust self-reported confidence."

Trade-off: estimating uncertainty with multiple samples is more robust but expensive; temperature scaling is cheap but assumes the outputs are true probabilities.

## How FDEs use this in the field

1. Put a "confidence + rules" double gate on every automated execution path.
2. Dashboards watch accuracy alongside ECE and the escalation rate.
3. Teach customers: fluent ≠ trustworthy; show citations and the uncertainty state.

## Related notes in this knowledge base

- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- Same track: [08-LLM-as-Judge](./08-llm-as-judge.md), [01-Information theory: Entropy, Cross-Entropy, KL, Perplexity](./01-entropy-cross-entropy-kl-perplexity.md)

## References and sources

- Guo et al., On Calibration of Modern Neural Networks
- Kendall & Gal, What Uncertainties Do We Need…

## Quick checklist

Quick self-check before delivery or an interview:

- Can you explain in business language what problem "calibration and uncertainty" solves?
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

> Original concept note: Calibration and uncertainty.

## Common points of confusion

Around "calibration and uncertainty", the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption improved, cycle time shrank, or risk fell.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the review can only lean on storytelling.
4. **Ignoring labeling / rubric versions**: the metrics are not comparable, yet the story becomes "the model got stronger."
5. **No rollback story**: you can explain the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring "calibration and uncertainty" to an operable state, keep at minimum:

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

For "calibration and uncertainty" I grab hold of three things: the definition must be measurable, the evidence must be repeatable, the launch must be controllable. I align on the business cost first, then pick metrics and gates, use offline regression to cover the known questions, use canary / shadow to control the blast radius, and write versions, cost, and rollback into the same table.
