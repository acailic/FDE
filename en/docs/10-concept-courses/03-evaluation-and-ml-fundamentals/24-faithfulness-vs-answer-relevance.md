<!-- en-source: docs/10-概念课程/03-评测与ML基础/24-忠实度vs答案相关性.md sha256:62716c9f601eee377a80930c0be3f6cb4a15ff3f66776d836412fd354acb342a -->
# Faithfulness vs answer relevancy

## Intuition

Two orthogonal axes in RAG / grounded generation: **faithfulness** — whether each statement can be supported by the given evidence; **answer relevancy** — whether the answer addresses what the user asked. High relevance with low faithfulness = fluent hallucination; high faithfulness with low relevance = reciting the right text to no effect.

## Explanation

### Why split them

A single end-to-end "is it good" score hides the root cause. The remediation strategies differ:

| Symptom | Priority action |
|------|----------|
| Low faithfulness | mandatory citations, refusal, lower temperature, evidence-constrained decoding |
| Low relevance | fix routing / rewrite the retrieval query / clarify the task in the prompt |
| Both low | fall back on retrieval and intent detection |

Judge prompts must score each dimension separately, so that "writes beautifully" cannot override everything else.

## Worked example

Question: "What is the return window?" The retrieval returned the shipping-fee policy. The model answered very relevantly but fabricated 30 days — relevance up, faithfulness down. Fix: mandatory refusal when there is no evidence; mandatory citations.

Another example: the evidence was correct but the answer described the warehousing process — faithfulness up, relevance down; query rewriting needed.

## Interview trade-offs

In interviews, draw a 2×2: faithfulness × relevance. Set the thresholds for customer acceptance separately.

## FDE usage

1. Dashboards broken out by dimension, not just the total score.
2. In high-risk domains, faithfulness outweighs polish.
3. Use LLM-as-Judge and calibrate for human-machine agreement.

## Related notes in this knowledge base

- [RAG essentials](../../03-ai-in-production/rag-practice-essentials.md)
- [The dual loop of LLM evaluation](../../03-ai-in-production/llm-eval-double-loop.md)
- Same track: [09 Evaluating RAG systems](./09-evaluating-rag-systems.md), [08 LLM-as-Judge](./08-llm-as-judge.md)

## References and sources

- The faithfulness/relevancy concepts in RAGAS and similar frameworks (aligned in spirit; the implementation can be built in-house)
- The grounding and hallucination literature

## Common confusions

The most common conceptual confusions around "faithfulness vs answer relevancy" in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, shorter cycle times, or lower risk.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the retrospective can only lean on storytelling.
4. **Ignoring annotation/rubric versions**: the metrics are not comparable, yet the change is presented as "the model got stronger".
5. **No rollback story**: you can explain the gains clearly, but not how you would cut your losses.

## Metrics and logging recommendations

To bring "faithfulness vs answer relevancy" to a state you can operate on, keep at minimum:

| Field / signal | Purpose |
|-----------|------|
| request_id / trace_id | aligning offline, shadow, and online |
| policy/model/prompt version | attribution and rollback |
| automatic scores + manual spot-check labels | calibration and auditing |
| latency percentiles and cost | keeping quality optimization from blowing the budget |
| error class labels | driving the error log and golden-label backfill |

Logs must be able to answer: which change, for which type of user, and at which step it broke.

## Anti-patterns

- Using a public benchmark in place of customer-domain golden data, and writing the ranking into acceptance.
- Tuning hyperparameters repeatedly on the held-out set, then claiming good generalization.
- Only a happy-path demo, with no refusals, permissions, or tool-failure injection.
- Hiding confidence intervals and sample sizes in reports.
- Letting the business side move the passing threshold "by feel" without changing the rubric text.

## One-week implementation cadence (example)

| Day | Action |
|----|------|
| D1 | write down the problem, the cost, and the definition of success; find the data owner |
| D2 | build a minimal reproducible script and a baseline score |
| D3 | strengthen with stratified sampling; annotate the contested items |
| D4 | make one single-variable improvement and compare |
| D5 | review the failing classes; update the error log and quality gates |

If the baseline cannot be reproduced within five days, fix the data and engineering first instead of switching to a bigger model.

## 60-second interview version

For "faithfulness vs answer relevancy" I hold on to three things: the definition must be measurable, the evidence must be reproducible, and the launch must be controllable. I first align on the business cost, then pick metrics and quality gates, use offline regression to cover the known failure modes, use canary/shadow deployments to control the blast radius, and write versioning, cost, and rollback into the same table.

## Quick-reference checklist

- Can you explain in business language what problem this topic solves?
- Are the success metrics, the definition of failure, and the unacceptable side effects written down clearly?
- Do you distinguish offline reproducible signals from real online behavior?
- Do you have at least one counterexample showing when this does not apply?
- Are cost, latency, risk, and operability written into the trade-off table?
- Have you agreed on a regression cadence and a clear owner?
- Do you avoid reporting only a single overall score, keeping slices and the error log?
- Have you spot-checked the calibration of annotations and judges?
- Are decisions recorded so they can be reviewed afterwards?
- Is there a rollback or degradation path?

- Additional self-check 1: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 2: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 3: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 4: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 5: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 6: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 7: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 8: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 9: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 10: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?

- Additional self-check 11: do this week's failure cases still support the hypotheses about "faithfulness vs answer relevancy"?
