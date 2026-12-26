<!-- en-source: docs/10-概念课程/03-评测与ML基础/13-合成数据生成.md sha256:87b83fc52550072e4aed3e571e04abe2ab88d606ab0f43a8f510558d11ab6333 -->
# Synthetic data generation

## Intuition

When annotation is expensive, rare classes are scarce, or privacy constraints are tight, use a model or rules to **synthesize** inputs and labels to grow the dataset. Synthesis speeds up cold starts, but it also manufactures **distribution hallucinations**: the model teaches itself, eval scores look inflated, and everything shatters on first contact with reality.

Principle: synthesis is fuel; golden ground truth and online spot checks are the anchor.

## Explanation

### Common approaches

| Path | Approach | Risk |
|------|------|------|
| Template slots | Fill slots with rules | Poor diversity |
| LLM rewriting/generation | Expand from seed questions | Style collapse, leakage |
| Back-translation/augmentation | Meaning-preserving transforms | Semantic drift |
| Simulated users | Agents sparring with each other | Diverges from real humans |

Quality gates: automatic validators (format, consistency, solvability) + manual spot checks + **the real held-out set is never mixed with synthetic data**.

Synthetic data for training, real data for reporting — write this separation of roles into the plan.

## Worked example

The permission-refusal set is too small: use policy clauses to generate 200 question phrasings that should be refused, manually sample 40 of them for revision; the 30 held-out items are all written by humans. Synthetic data goes only into training/prompt development.

Contamination experiment: after mixing 50% synthetic data into the dev set, offline scores jumped while the human held-out set stayed flat — down-weight synthetic data immediately.

## Interview trade-offs

Trade-off: speed vs credibility. In regulated domains, be cautious about using synthetic data for acceptance. In interviews, stress the "anchor" and leakage (test questions leaking into training).

## How FDEs use this in the field

1. Contracts state clearly whether synthetic data is allowed and how it is audited.
2. Pipelines tag `source=synthetic|human`.
3. Claim headline metrics only on human/held-out data.

## Related notes in this knowledge base

- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- Same track: [06-Golden datasets and eval sets](../../../../docs/10-概念课程/03-评测与ML基础/06-金标数据集与Eval集.md), [14-Benchmarks and their limits](./14-benchmarks-and-their-limits.md)

## References and sources

- Discussions of synthetic data and model collapse
- Privacy scenarios: synthetic does not mean anonymous; legal review is still required

## Common points of confusion

The conceptual mix-ups seen most often in the field around "synthetic data generation":

1. **Treating proxy metrics as business outcomes**: a higher technical score does not mean adoption, cycle time, or risk actually improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on narrative.
4. **Ignoring annotation/rubric versions**: metrics are not comparable, yet the change gets sold as "the model got stronger".
5. **No rollback story**: you can state the upside clearly but cannot explain how to cut your losses.

## Metrics and logging recommendations

To put "synthetic data generation" into an operable state, keep at minimum:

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

For "synthetic data generation" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on business cost, then choose metrics and gates, use offline regression to cover the known cases, use canary/shadow deployments to control the blast radius, and write versions, cost, and rollback into the same table.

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

- Extra self-check 1: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 2: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 3: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 4: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 5: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 6: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 7: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 8: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 9: do this week's failure cases still support the hypothesis about "synthetic data generation"?

- Extra self-check 10: do this week's failure cases still support the hypothesis about "synthetic data generation"?
