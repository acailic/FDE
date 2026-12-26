<!-- en-source: docs/10-概念课程/03-评测与ML基础/14-Benchmark及其局限.md sha256:b04eebc4a480e1645b8fdc55fcef3764e8142f5476371593395c0c35c2be1892 -->
# Benchmarks and their limits

## Intuition

Public leaderboards provide a comparable yardstick of progress, but **customer success is not on the leaderboard**. Benchmark questions may be contaminated, skew toward English academic style, and have nothing to do with permissions or workflows. FDEs use them for first-pass screening in model selection, and in-domain golden sets for acceptance.

## Explanation

### List of limitations

1. Training contamination and leaderboard gaming
2. Tasks misaligned with real workflows
3. A single total score hides weak spots
4. Cost/latency/deployability are absent
5. Insufficient coverage of culture and industry terminology

Healthy usage: shortlist → retest on a private set → online metrics in a pilot.

## Worked example

A customer asks "can the model ranked first on some leaderboard go straight into production": respond "a first-pass screening signal; we retest with your 120 tickets and look at refusals and citations". Showing slice scores on a private set is more persuasive than reciting leaderboard names.

## Interview trade-offs

Never write "reach a certain public leaderboard score" into an SOW. Write business metrics and golden-set pass lines instead.

## How FDEs use this in the field

1. Selection table: public score | private score | \$/1k | P95 | deployment constraints.
2. Never freeze a model based solely on public leaderboards.

## Related notes in this knowledge base

- [Architecture decision tree](../../03-ai-in-production/architecture-decision-tree.md)
- Same track: [06-Golden datasets and eval sets](../../../../docs/10-概念课程/03-评测与ML基础/06-金标数据集与Eval集.md), [12-Offline vs online evaluation](./12-offline-vs-online-eval.md)

## References and sources

- Known controversies and contamination discussions around public LLM/leaderboard results
- Evaluation engineering: private held-out sets and regular rotation

## Common points of confusion

The conceptual mix-ups seen most often in the field around "benchmarks and their limits":

1. **Treating proxy metrics as business outcomes**: a higher technical score does not mean adoption, cycle time, or risk actually improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on narrative.
4. **Ignoring annotation/rubric versions**: metrics are not comparable, yet the change gets sold as "the model got stronger".
5. **No rollback story**: you can state the upside clearly but cannot explain how to cut your losses.

## Metrics and logging recommendations

To put "benchmarks and their limits" into an operable state, keep at minimum:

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

For "benchmarks and their limits" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on business cost, then choose metrics and gates, use offline regression to cover the known cases, use canary/shadow deployments to control the blast radius, and write versions, cost, and rollback into the same table.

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

- Extra self-check 1: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 2: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 3: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 4: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 5: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 6: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 7: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 8: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 9: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 10: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 11: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 12: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 13: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?

- Extra self-check 14: do this week's failure cases still support the hypothesis about "benchmarks and their limits"?
