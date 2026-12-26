<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/21-Scaling-Laws缩放律.md sha256:c9fc066e585e89e5f61f0efd2e4ee294c8664da53d4f7bba69f3636baaa936a4 -->
# Scaling Laws

One-line intuition: across a wide range, model loss falls as a predictable power law in parameters, data and compute — but "bigger" is not the same as optimal for your business metrics, which are also constrained by data quality, alignment and the inference budget.

## Intuition

**Scaling Laws** describe the empirical relationship between model performance (usually cross-entropy loss) and **N (parameters)**, **D (data tokens)** and **C (compute)**. Work such as Kaplan / Hoffmann (Chinchilla) shows that for fixed compute there is a better balance between parameters and data; piling up parameters without enough data is wasted.

Translated for FDEs:

- Pretraining world: scaling laws guide the training recipe;  
- Application world: you buy a model at an **already-trained point** and layer alignment, tools and RAG on top;  
- Business metrics (conversion, ticket resolution rate) are **positively correlated with pretrain loss, but not equal to it**.

```mermaid
flowchart LR
  N[Parameters N] --> L[Pretraining loss ↓]
  D[Data D] --> L
  C[Compute C] --> L
  L --> Gen[General capability]
  Gen --> Biz[Business metrics]
  Align[Alignment / tools / RAG] --> Biz
```

**Inference-side scaling**: with the same model, more samples, more thinking tokens or more tool turns can also buy accuracy — see the note on inference-time compute; treat it as another scaling axis.

## Worked example (numbers/scenarios)

**Scenario: the client insists on "the biggest model"**  
The task is ticket classification with 20 classes. A 7B–13B class or smaller specialized model already hits 95%; the flagship hits 96% but costs 10× more and is 5× slower. Scaling laws do not support "mindlessly biggest"; marginal returns diminish.

**Scenario: continued training on private data**  
Only 50M high-quality in-domain tokens, yet the wish is to "continue-train" a 70B into a specialist. The data is far too small relative to the model — overfitting and forgetting are likely. Better: RAG + a light LoRA, or expand the data first.

**Chinchilla intuition (minimal)**: for fixed compute, a model too large with too few training tokens → undertrained; the other way around, a small model overfed. The exact optimal ratio follows the papers and later revisions; in the field, remember "parameters and data must match".

**Multi-task trade-off table (illustrative)**

| Model tier | Accuracy | Latency | Cost | Use |
|------------|----------|---------|------|-----|
| Small | 88% | excellent | excellent | classification/extraction |
| Medium | 93% | medium | medium | workhorse |
| Large | 95% | poor | poor | routing for hard cases |

## Trade-offs interviewers ask about

1. **Does scaling always hold?**  
   - Empirical laws have a range; data contamination, duplication, quality walls and alignment objectives change the curve.

2. **Open-source small model + good engineering vs closed large model?**  
   - The winner is usually decided by replicable evaluation and total cost, not parameter worship.

3. **Data quality vs quantity**  
   - Dirty data amplifies harmful patterns; scaling laws assume "suitable data".

4. **Training scaling vs inference scaling**  
   - The budget can go into a bigger model or into more inference tokens — see the product shape (quick answers vs deep thinking).

## How FDEs use this in the field

- Communicate with a "marginal-return curve", not model leaderboards.  
- Build a three-tier model ladder + routing that fits diminishing scaling returns.  
- Data strategy: prefer too little over dirty; count usable tokens and deduplicate.  
- Never promise "swap in a bigger base and business KPIs rise by N points".  
- Read scaling breakthroughs in the news and translate them into "does this change our price–quality–latency envelope".

### Common misconceptions

- "Parameter count = intelligence": ignores active parameters (MoE), data and alignment.  
- "Lower loss = better for my legal task": needs in-domain evaluation.  
- "Scaling laws are dead / divine": trust extreme narratives less; look at reproducible experiments.  
- "Scale inference only, no need for a good model": the two complement each other, but both have floors.

### With procurement

Write scaling thinking into the RFP: require vendors to show curves for different model tiers on **your data**, not just a flagship demo.

## Related notes in this knowledge base

- Concepts: [20-MoE mixture of experts](./20-moe-mixture-of-experts.md), [22-inference-time compute](./22-inference-time-compute.md), [27-model routing and cascading](./27-model-routing-and-cascading.md), [29-choosing models for enterprise deployment](./29-enterprise-deployment-model-selection.md)  
- Interview questions: [20. ways to cut latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [11. prompt vs RAG vs fine-tuning](../../09-interview-questions/1-llm-and-ai-fundamentals/11-prompt-vs-rag-vs-fine-tuning.md)

## Going deeper: the data wall and synthetic data

As high-quality human text peaks, labs extend their run with synthetic data. For enterprises, synthetic data can augment training/evaluation, but guard against the "models teaching models" echo. The key golden labels should still come from humans or trusted systems.

## Recap

Scaling laws explain why bigger is often stronger, and why marginal returns diminish. Business decisions look at your operating point on your curve, not at headlines.

## Supplement: a one-pager for the CFO

Title: bigger models cost more, with diminishing returns.  
Chart: accuracy–cost curve at three points (small/medium/large).  
Conclusion: a medium model as the workhorse + escalation for hard cases.  
Attachment: golden-label methodology and retest cadence.

This moves budget approval better than a scaling-law formula.


## Practical exercise (optional)

1. Use this note's concepts to find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flowchart three people can understand.  
3. Attach 5 regression cases to that decision point (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, answer it again with this note's terminology and compare against your gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several names (for example mixing "hallucination/hallucination generation" or "alignment/calibration"). Consistent naming is itself a collaboration-efficiency issue.


> Reading tip: read this note alongside the adjacent concept notes; in field discussions, draw the table first, then sink into details.

## References and sources

- Original synthesis: from pretraining laws to business marginal returns.  
- Kaplan et al., Scaling Laws for Neural Language Models, 2020.  
- Hoffmann et al., *Training Compute-Optimal Large Language Models* (Chinchilla), 2022.  
- Later public research and lab blogs on data quality and inference-time scaling.
