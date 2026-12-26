<!-- en-source: docs/10-概念课程/03-评测与ML基础/08-LLM-as-Judge.md sha256:da27ffba6f93690c3cf3d0cd3433c568385fc878915e57af43eebe009509564d -->
# LLM-as-Judge

## Intuition

Open-ended generation is hard to match exactly, so a strong model scores outputs against a **rubric** or compares them two at a time. The judge extends human judgment; it does not replace final human review on high-stakes calls.

Core risks: position bias, verbosity bias, self-preference, and vague rubrics that make even humans inconsistent.

## Explanation

### Modes

| Mode | How it works | Best for |
|------|------|------|
| Pointwise | Score a single output by dimension | Monitoring, regression |
| Pairwise | A vs B, pick the better one | Model selection, prompt comparison |
| Multi-judge voting | Dilute single-model bias | Important releases |

### Calibration procedure (the version to memorize)

1. Sample real outputs
2. Human experts score them with the same rubric
3. Compute human-judge agreement (against the "human-human agreement" ceiling)
4. On disagreement → fix the rubric / change the judge prompt or model
5. High-risk tiers always stay human

What the literature says: a strong judge can approach human-human agreement, but systematic bias remains, so spot-checking is mandatory.

## Worked example

Example rubric (RAG answers, 0–2):

- 2: correct with appropriate evidence
- 1: partially correct or missing citations
- 0: wrong, harmful, or should have refused but didn't

Experiment: prompt v1 vs v2, pairwise win rate 58%, but on a 50-item human spot check agreement was only 62% → first fix the rubric's "what counts as appropriate evidence", then rerun the match.

Guarding against position bias: randomly swap the A/B order; when the two orders disagree, mark it "tie / re-judge".

## Interview trade-offs

| Choice | Rationale |
|------|------|
| Use a judge | Scale, faster iteration |
| Don't | Extremely specialized domain, very high cost of a wrong call, and no calibration budget |

Interview don't: treating judge scores as ground truth. Do say: calibration, bias, and the human spot-check rate.

## How FDEs use this in the field

1. Version the judge prompts and rubrics into the repo.
2. Keep a fixed weekly spot-check quota; if agreement falls below the threshold, switch the automated gate off.
3. Combine with the double loop: the inner loop can lean on the judge aggressively, the outer acceptance loop mixes humans back in.

## Related notes in this knowledge base

- [LLM eval double loop](../../03-ai-in-production/llm-eval-double-loop.md)
- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- Same track: [06-Golden datasets and eval sets](./06-golden-set-and-eval-set.md), [24-Faithfulness vs answer relevance](./24-faithfulness-vs-answer-relevance.md)

## References and sources

- Zheng et al., Judging LLM-as-a-Judge…
- Practical note: pairwise comparison and per-dimension scoring each have their own bias shapes

## Quick checklist

Quick self-check before delivery or an interview:

- Can you explain in business language what problem "LLM-as-Judge" solves?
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

> Original concept note: LLM-as-Judge.

## Common points of confusion

Around "LLM-as-Judge", the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption improved, cycle time shrank, or risk fell.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the review can only lean on storytelling.
4. **Ignoring labeling / rubric versions**: the metrics are not comparable, yet the story becomes "the model got stronger."
5. **No rollback story**: you can explain the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring "LLM-as-Judge" to an operable state, keep at minimum:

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
