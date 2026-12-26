<!-- en-source: docs/10-概念课程/03-评测与ML基础/06-金标数据集与Eval集.md sha256:d5b1915bcd372b8ba9337afe17a0560eb7bb283e07cd9f898afe81d999f4eab3 -->
# Golden sets and eval sets

## Intuition

A golden set (Golden Set) is the executable definition of “what good means for this customer”: inputs + expectations (answers/citations/behavior/rubric scores) + metadata slices. Without a golden set, the project is just a show; with one, changes can be regression-tested.

Eval sets can come in layers: a smoke-test set, a dev set, a held-out validation set, an adversarial set, a permission-refusal set.

## Explanation

### Sources and layering

Sources: real historical queries (de-identified), expert-authored items, deliberately hard cases, compliance refusals, tool-failure injections.

Example slicing dimensions: intent, product line, language, whether retrieval is needed, whether tools are needed, risk level, difficulty.

### Sizing intuition

| Stage | Size | Purpose |
|-------|------|---------|
| Smoke test | 20–50 | must run on every PR |
| Pilot | 100–300 | gate |
| Production core | keeps growing | release regression |

Quality beats quantity: a wrong label is worse than no label. Set up labeling guidelines and two-person spot checks.

### Fit with the development process

The inner loop uses a small set for fast iteration; the outer loop uses held-out + online samples to prove a net win. Never treat the held-out set as a tuning dial.

## Worked example

A one-week rollout rhythm:

1. Day 1: sample 80 tickets, coarsely label intent
2. Day 2: experts score on a 0–2 rubric; contested items go into the guidelines
3. Day 3: carve out 30 held-out items; the rest become the dev set
4. Run the dev set on every prompt change; run held-out + safety sets before a release

Suggested item fields:

```text
id, input, expected_answer, must_cite_ids[],
intent, risk, should_refuse, notes
```

Failure analysis: every week, classify the failure cases into the error log and feed them back into the golden set.

## Interview trade-offs

The trade-off: a golden set too small → overfitting; too large → labeling collapses and iteration slows. FDEs commonly use “a core hard set + a rotating extension set”.

In interviews, emphasize: the golden set is part of the contract language — the pass line, the sampling method, who is allowed to change labels.

## How FDEs use this in the field

1. The PoC→Pilot gate must carry an initial eval (even if only 20–50).
2. The customer-signed rubric and pass line go into the SOW/appendix.
3. Version every label change; note the golden-set version when comparing metrics.
4. In high-risk domains, keep a budget for human spot checks.

## Related notes in this knowledge base

- [Evaluation (evals) and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- [Two-loop LLM evaluation](../../03-ai-in-production/llm-eval-double-loop.md)
- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- Same track: [12-Offline vs online evaluation](./12-offline-vs-online-eval.md), [08-LLM-as-Judge](./08-llm-as-judge.md)

## References and sources

- Industry surveys of evaluation practice (LLM eval surveys)
- Explicit note: the sizing intuition in this knowledge base's delivery documents is an empirical range and must be adjusted per domain

## Quick checklist

A quick self-check before a delivery or an interview:

- Can you explain in business language what problem “golden sets and eval sets” solves?
- Are success metrics, the definition of failure, and unacceptable side effects written down clearly?
- Do you distinguish reproducible offline signals from real online behavior?
- Have you prepared at least one counterexample showing when it does not apply?
- Are cost, latency, risk and operability written into the trade-off table?
- Have you agreed on a regression cadence and explicit owners?
- Do you avoid reporting a single total score, keeping slices and an error log?
- Have you spot-checked and calibrated labeling/judges?
- Are decisions recorded for later review (ADR/weekly report)?
- Is a rollback or degradation path prepared?
- Have this week's failure cases challenged the relevant assumptions?
- Does the customer understand the metric definitions and confidence intervals?

---

> Original concept note: golden sets and eval sets.

## Commonly confused points

Around “golden sets and eval sets”, the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, cycle time or risk has improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning several knobs at once**: nothing can be attributed, and the postmortem is all narrative.
4. **Ignoring labeling/rubric versions**: the metrics are not comparable, yet it gets spun as “the model got stronger”.
5. **No rollback story**: you can state the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring “golden sets and eval sets” to an operable state, keep at minimum:

| Field/signal | Purpose |
|--------------|---------|
| request_id / trace_id | aligning offline, shadow and online runs |
| policy/model/prompt version | attribution and rollback |
| automatic score + manual spot-check flag | calibration and audit |
| latency percentiles and cost | keeping quality optimization from blowing the budget |
| error-class labels | driving the error log and golden-set feedback |

The logs must be able to answer: which change, for which kind of user, broke at which link in the chain.

## Anti-patterns

- Substituting public benchmarks for a customer-domain golden set, and writing leaderboard rank into acceptance criteria.
- Tuning repeatedly against the held-out set, then claiming good generalization.
- Only a happy-path demo, with no refusal, permission or tool-failure injection.
- Hiding confidence intervals and sample sizes when reporting.
- Letting the business side move the pass line “by feel” without touching the rubric text.

## One-week rollout cadence (example)

| Day | Action |
|-----|--------|
| D1 | write down the problem, the costs and the success definition; find the data owner |
| D2 | build a minimal reproducible script and a baseline score |
| D3 | strengthen with stratified sampling; annotate the contested items |
| D4 | make one single-variable improvement and compare |
| D5 | review the failure classes; update the error log and the gates |

If the baseline cannot be reproduced within five days, fix the data and the engineering first instead of switching to a bigger model.
