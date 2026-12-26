<!-- en-source: docs/10-概念课程/03-评测与ML基础/09-评测RAG系统.md sha256:3aba00298dafcfb77bb06b91fa184cf40d7e23ecc7d79397c53e2102d9ba51ac -->
# Evaluating RAG systems

## Intuition

A RAG system can break in retrieval, in generation, or in orchestration. One end-to-end "answer score" hides the cause of the failure. Evaluate in layers: **retrieval quality → generation faithfulness / relevance → end-to-end business metrics**.

## Explanation

### Layered metrics

| Layer | Example metrics | What it asks |
|----|--------|--------|
| Retrieval | Recall@k, nDCG, hitting the golden chunk | Is the evidence there |
| Generation | Faithfulness, hallucination rate, citation correctness | Is it making things up |
| Relevance | Answer relevance, intent satisfaction | Is it answering the wrong question |
| System | Latency, cost, refusal rate, adoption rate | Can it go live |

Golden labels can mark "documents / passages that must be hit"; answers can be open-ended, scored by a judge plus humans.

### Common failure modes

- Retrieval is right but generation ignores the evidence
- Retrieval is wrong but the model gets it right on parametric knowledge (not reproducible, a compliance risk)
- The chunking strategy kills recall
- The retrieval set goes empty after permission filtering, and nothing handles it

## Worked example

A one-week eval setup:

1. 80 questions, labeled with gold_chunk_ids
2. Report Recall@5 and MRR
3. Run faithfulness / relevance judges on generation
4. Slices: multi-hop, tables, rare products

Diagnostic matrix:

| Retrieval | Answer | Action |
|------|------|------|
| Bad | Bad | Fix retrieval / chunking first |
| Good | Bad | Fix the prompt / citation constraints |
| Bad | Good | Check whether it leaned on parametric knowledge; add refusals |
| Good | Good | Look at latency and cost |

## Interview trade-offs

Trade-off: optimizing only the retrieval leaderboard can hurt the generation experience; looking only at answer scores lets permission and citation problems slip through. In the interview, draw the layers proactively.

## How FDEs use this in the field

1. Release gate: retrieval smoke tests + end-to-end held-out set + a safety refusal set.
2. Show the customer "failure-case reviews" rather than only showcasing good examples.
3. Treat an index change like a model change: rerun the retrieval regression.

## Related notes in this knowledge base

- [RAG in practice: the essentials](../../03-ai-in-production/rag-practice-essentials.md)
- [LLM eval double loop](../../03-ai-in-production/llm-eval-double-loop.md)
- Same track: [24-Faithfulness vs answer relevance](./24-faithfulness-vs-answer-relevance.md), [02-Precision, recall, F1](./02-precision-recall-f1.md)

## References and sources

- RAG evaluation surveys and the retrieval / answer dimensions in platform documentation
- Internal practice: permission slices must go into the golden set

## Quick checklist

Quick self-check before delivery or an interview:

- Can you explain in business language what problem "evaluating RAG systems" solves?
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

> Original concept note: Evaluating RAG systems.

## Common points of confusion

Around "evaluating RAG systems", the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption improved, cycle time shrank, or risk fell.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning multiple knobs at once**: attribution becomes impossible, and the review can only lean on storytelling.
4. **Ignoring labeling / rubric versions**: the metrics are not comparable, yet the story becomes "the model got stronger."
5. **No rollback story**: you can explain the upside, but not how you would stop the bleeding.

## Metrics and logging recommendations

To bring "evaluating RAG systems" to an operable state, keep at minimum:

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
