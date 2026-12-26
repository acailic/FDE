<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/01-数据漂移与概念漂移.md sha256:75185a6f71945b461e6b79c2e2eee0b3a5acf0be14f774c1a52527463e38ebd0 -->
# Data drift and concept drift

One-line intuition: the model didn't change, the world did — either the input distribution moved (data drift), or the "input → label" rule changed (concept drift); without monitoring, quality quietly degrades.

## Intuition

The implicit assumption behind a production model: **the data distribution seen at launch roughly equals future traffic**. Drift breaks that assumption.

| Type | What changed | Typical signal | Example |
|------|----------|----------|------|
| Covariate drift (data drift) | \(P(X)\) | feature/query distribution shifts; the labeling rule may still hold | promo-season queries change; a new device model changes the log format |
| Label drift | \(P(Y)\) | the positive/negative class ratio changes | seasonal swings in the fraud rate |
| Concept drift | \(P(Y\|X)\) | same input, different correct label | the "high risk" policy changed; product SKU semantics redefined |
| Prior/channel drift | traffic source structure | channel mix, language, devices change | overseas support traffic suddenly hits 40% |

In LLM / RAG settings, drift often disguises itself as:

- **Stale corpus and documents**: the index is still Q1, but the business has already repriced;
- **Prompt and tool contract drift**: a downstream API renames a field;
- **User intent migration**: from "look up the policy" to "change my order";
- **Eval set distortion**: the golden set is still testing old answers.

```mermaid
flowchart TD
  A[Training/golden-set distribution] -->|time| B[Live distribution]
  B --> C{Monitoring}
  C -->|P X changes| D[Data drift]
  C -->|P Y given X changes| E[Concept drift]
  D --> F[Resample / retrain / reindex]
  E --> G[Change label definitions / change policy / realign evals]
```

Key distinction: **data drift** can often still be fixed with "same rule + new data"; **concept drift** demands updating "what counts as correct" first, before any talk of retraining or prompt changes.

## Worked example (numbers/scenarios)

**Scenario A: classification model (ticket priority)**

At launch, "urgent" made up about 8% of tickets. Three months later the urgent share reaches 22%, and the definition of "urgent" changed from "within 4 hours" to "same day".

| Observation | Interpretation | Action |
|------|------|------|
| Feature PSI rises | data drift | rebalance the training set, recalibrate thresholds |
| Same description, but human labels move from "normal" to "urgent" | concept drift | update the labeling guidelines and golden set first, then retrain |
| Accuracy drops 5pt, but recall rises | the label prior may have changed | look at per-class F1, not just accuracy |

**Scenario B: RAG customer support**

The weekly report shows "answer relevance" holding steady, but "faithfulness" declining: the model has started citing a discontinued return policy. The root cause is **document drift** (the source system changed, the index didn't keep up) — generalized data/knowledge drift, not broken weights.

Field actions:

1. A dashboard for document `updated_at` and index freshness;
2. Put a "policy change" slice in the golden set, regressed weekly;
3. Tag answers that hit a stale doc_id as "stale" and enter them in the error log.

**Scenario C: LLM prompt system**

The same prompt, after a minor vendor model upgrade, sees its JSON breakage rate jump from 1% to 7%. This is **model-side behavior drift** (a vendor generation change); handling is covered in this track in [06-Model versioning and migration](./06-model-versioning-and-migration.md), but the monitoring approach is shared with data drift: distributions + quality proxy metrics.

## Trade-offs interviewers ask about

1. **Statistical tests (KS/PSI) vs business metrics (adoption rate / escalation rate)**  
   - Statistics are sensitive and catch problems early; business metrics are more "real". Trade-off: statistics as the sentinel, business metrics as the judge.

2. **Automatic retraining vs human confirmation of whether the concept changed**  
   - Pure data drift allows more aggressive retraining; blindly retraining on concept drift bakes in wrong labels.

3. **Window comparison (this week vs launch baseline) vs sliding comparison (this week vs last week)**  
   - Against the baseline catches slow drift; against last week catches sudden breaks. You need both.

4. **Feature-space monitoring vs embedding-space monitoring (LLM)**  
   - Classic ML watches features; LLMs can watch query embedding cluster drift + output schema failure rate.

## How FDEs use this in the field

- **Project kickoff**: write down the "drift hypotheses" — which fields will change, who owns label definitions, the index SLA.  
- **Minimum dashboard**: input distributions (language/intent/length), quality proxies (escalation rate, refusal rate, schema failures), knowledge freshness.  
- **Alerts**: define "actionable" thresholds first (e.g. a golden-set slice drops >2pt and stays down for 3 days), to avoid PSI noise bombardment.  
- **Response playbook**: drift alert → sample 50 items for human review → decide data vs concept → retrain, relabel, reindex, or change the prompt.  
- **Contract language**: write "re-acceptance is required when the data distribution changes significantly" into the operations appendix, to avoid unlimited free firefighting.

## Related notes in this knowledge base

- Same track: [04-Model monitoring](./04-model-monitoring.md), [07-Eval regression suites and CI gates](./07-eval-regression-suites-and-ci-gates.md)  
- Evaluation: [Golden datasets and eval sets](../03-evaluation-and-ml-fundamentals/06-golden-set-and-eval-set.md), [Offline vs online evaluation](../03-evaluation-and-ml-fundamentals/12-offline-vs-online-eval.md)  
- Retrieval: [Index freshness and staleness windows](../02-retrieval-and-agents/25-index-freshness-and-staleness-window.md), [Embedding versions and drift](../02-retrieval-and-agents/24-embedding-versions-and-drift.md)  
- In production: [Productionization checklist](../../03-ai-in-production/productionization-checklist.md) (observability and quality gates)

## Recap

Drift is not "model aging" mysticism — it is a distribution assumption broken by reality. An FDE must master three things: detect it, classify it (data vs concept), and fix it correctly (retrain / relabel / reindex). The next note covers how models get promoted in the registry, so "a pickle in a notebook" never drops straight into production.


## Going deeper: how to get started with detection

### Classic tabular features
- **PSI / KS / mean and variance**: weekly comparisons on numeric and binned categorical features; set an "observe band" and an "act band".
- **Training-serving skew checks**: whether missing rates and default values for the same feature match between offline samples and live logs.
- **Slices**: look separately by channel, region, and product line — global averages hide local collapses.

### LLM / RAG
- Query length, language, distance of intent cluster centers;
- Empty retrieval result rate, age of top documents;
- Output side: schema failures, refusals, missing citations, swallowed tool timeouts.

### A "cheap probe" for concept drift
Each week, sample 30–50 items for blind labeling (or dual review) and compute agreement with live automatic labels / model outputs. If agreement collapses while input PSI is small → suspect a concept or labeling-definition change first.

### Field checklist
- [ ] Baseline distribution snapshot stored (launch day or golden-set freeze day)
- [ ] The data vs concept decision playbook is written into the runbook
- [ ] Index/document freshness shares an on-call dashboard with model monitoring
- [ ] Alerts are actionable (with a sampling link), not pure statistical noise
- [ ] The contract or operations appendix includes "significant distribution change requires re-acceptance"

### Common misconceptions
"If accuracy drops, retrain" — if the label definition changed, retraining just bakes in the error. "You can't monitor without labels" — distributions and proxy metrics can still serve as sentinels.

## References and sources

- Original synthesis: organized around three field settings in FDE delivery — classification, RAG, and prompt systems.  
- PSI / covariate drift concepts from the classic ML monitoring literature (industry common knowledge).  
- Training-serving skew discussions in Google / cloud-vendor "ML monitoring" practice.  
- Cross-checked against this knowledge base's eval double loop and productionization checklist; no dependence on paid course material.
