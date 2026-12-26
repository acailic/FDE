<!-- en-source: docs/10-概念课程/03-评测与ML基础/02-精确率召回率F1.md sha256:2f4fbdf5f39004cb3fc30a57c0e9ac99b86cf6cc06ef2f3a5dadb5a18465e9d3 -->
# Precision, recall and F1

## Intuition

**Precision**: of the things you report, how many are real. **Recall**: of all the real things, how many you catch. **F1**: the harmonic mean of the two, which punishes “maxing out only one of them”.

Missed medical diagnoses fear low recall; a spam filter killing legitimate mail fears low precision. In FDE scenarios — permission refusals, sensitive-content detection, ticket routing, entity extraction — you must first ask “which costs more, a false positive or a miss”.

## Explanation

### The four cells of the confusion matrix

|  | Predicted positive | Predicted negative |
|--|--------------------|--------------------|
| Actual positive | TP | FN (a miss) |
| Actual negative | FP (a false alarm) | TN |

- Precision = TP / (TP+FP)
- Recall = TP / (TP+FN)
- F1 = 2PR/(P+R)

Multiclass can go macro (score each class first, then average) or micro (pool TP/FP/FN first). With extreme class imbalance, macro better exposes a collapsing rare class; micro is close to the overall-accuracy measure.

### Thresholds and the PR curve

Once a probabilistic model outputs scores, moving the threshold up tends to raise precision and lower recall. Do not default to 0.5; pick the operating point by business cost, or report PR-AUC.

### Relation to generative tasks

Strict TP/FP is hard for open-ended QA; but **structured extraction, whether citations hit the golden passages, and whether a tool should have been called** can still be cast as set-matching P/R/F1.

## Worked example

Example: extracting the contract clause “termination notice days”. The golden set is 100 contracts containing that field.

- The system extracts 80, of which 70 are correct → P=70/80=87.5%, R=70/100=70%, F1≈77.8%
- A product manager looking only at “95% accuracy” (it includes many negatives that lack the field) would misread that as healthy

RAG citation evaluation: take “the set of chunk ids that should be cited” as the golden set and compute F1 over the predicted citation set — more stable than only comparing answer strings.

Suggested table layout:

| Slice | P | R | F1 | Notes |
|-------|---|---|----|-------|
| Overall | | | | |
| High-risk intent | | | | separate threshold |
| Long-tail products | | | | few samples, wide confidence intervals |

## Interview trade-offs

| Optimization target | Typical scenarios | Risk |
|---------------------|-------------------|------|
| High recall | safety detection, compliance scanning | human review cost rises |
| High precision | automated execution, outbound sending | key cases get missed |
| High F1 | balanced reporting | masks the cost asymmetry |

Interview bonus: ask for the cost matrix proactively; propose a “two-stage” setup — a high-recall retriever + a high-precision verifier.

## How FDEs use this in the field

1. Fill in “which incident costs more, a miss or a false alarm” together with the customer, then set the threshold.
2. Acceptance reports must never give Accuracy alone; at minimum P/R/F1 + slices.
3. Agent tool calling: build separate confusion matrices for “should have called but didn't / called when it shouldn't have”.
4. Recompute the baseline whenever the golden set changes, so metric drift is not mistaken for a stronger model.

## Related notes in this knowledge base

- [Evaluation (evals) and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)
- Same track: [19-Imbalanced data](./19-imbalanced-data.md), [09-Evaluating RAG systems](./09-evaluating-rag-systems.md)

## References and sources

- Powers, Evaluation: From Precision, Recall and F-Measure…
- An information-retrieval classic: Manning et al., Introduction to Information Retrieval
- In practice: the average parameter documented in sklearn.metrics

## Quick checklist

A quick run-through before a delivery or an interview:

- Can you explain in one sentence to a non-technical stakeholder what problem “precision, recall and F1” solves?
- Are success metrics, the definition of failure, and unacceptable side effects written down clearly?
- Do you distinguish “reproducible offline signals” from “real online behavior”?
- Have you prepared at least one counterexample showing when the technique does not apply?
- Are cost, latency, risk and operability written into the same trade-off table?
- Has a regression cadence been agreed (every change / daily / per release)?
- Are owners assigned: who watches the numbers, who signs off the go-live, who owns the rollback?
- Do you avoid reporting a single total score, keeping sliced breakdowns and an error log instead?
- Have you spot-checked labeling quality and judge calibration?
- Is this decision recorded in an ADR or a weekly report for later review?

---

> This is an original concept-track note: it builds transferable engineering judgment around “precision, recall and F1”, not formulas to memorize.

## Common follow-up questions (brief answers)

**Q: Why does an FDE need to understand precision, recall and F1?**  
A: Because customers buy operable outcomes, not a one-off demo; the concept determines how you set gates and communicate risk.

**Q: What is the minimal viable implementation?**  
A: A fixed handful of golden examples + one reproducible script + one trade-off table + an explicit pass line.

**Q: The easiest pitfall?**  
A: Substituting public leaderboards or gut feeling for customer-domain evaluation; or changing ten variables at once, so nothing can be attributed.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

- Additional checkpoint: against this week's failure cases, ask whether the assumptions related to “precision, recall and F1” still hold.

## Commonly confused points

Around “precision, recall and F1”, the most common conceptual confusions in the field:

1. **Treating proxy metrics as business outcomes**: a rising technical score does not mean adoption, cycle time or risk has improved.
2. **Looking only at averages, not slices**: while the whole looks healthy, the high-risk long tail may already have collapsed.
3. **Turning several knobs at once**: nothing can be attributed, and the postmortem is all narrative.
4. **Ignoring labeling/rubric versions**: the metrics are not comparable, yet it gets spun as “the model got stronger”.
5. **No rollback story**: you can state the upside, but not how you would stop the bleeding.
