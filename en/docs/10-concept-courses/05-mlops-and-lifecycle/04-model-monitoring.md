<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/04-模型监控.md sha256:fb5c85ecf673ef9d6f31934be381582fd38f67f199b475a2a99200886788e3f1 -->
# Model monitoring

One-line intuition: launch is not the end — a three-layer dashboard of "system health + data distribution + task quality" turns silent degradation into an event on-call can act on.

## Intuition

Traditional service monitoring watches latency/error rates; a model must also answer: **is it still doing the right thing?**

| Layer | What to monitor | Examples |
|----|----------|-----|
| L1 system | availability, latency, saturation, cost | 5xx, P95 TTFT, GPU utilization, \$/request |
| L2 data | input/output distributions, drift, skew | language mix, token tail, empty retrieval rate |
| L3 quality | task-success proxies, safety, drift adjudication | escalation rate, refusal rate, schema failures, spot-check scores |

For live traffic without labels, L3 mostly uses **proxy metrics + sampled human/LLM Judge review**, rather than fantasizing that every item has a golden label.

```mermaid
flowchart TB
  subgraph L1[System]
    A[Latency/errors/cost]
  end
  subgraph L2[Data]
    B[Distribution/drift/freshness]
  end
  subgraph L3[Quality]
    C[Proxy metrics/sampled evals]
  end
  L1 --> D[Alerts and on-call]
  L2 --> D
  C --> D
  D --> E[Runbook: degrade/rollback/relabel]
```

**Training-serving skew** is a monitoring classic: live missing-value imputation inconsistent with training, prompt template versions inconsistent, tool timeouts silently swallowed — it looks like "the model got dumber", while the root cause is the pipeline.

## Worked example (numbers/scenarios)

**Scenario A: classification API**

| Metric | Baseline | Alert | Action |
|------|------|------|------|
| P95 latency | 120ms | >250ms for 15min | scale out / check dependencies |
| Share predicted "fraud" | 3–6% | <1% or >12% | check thresholds and data |
| Feature null rate | <0.5% | >2% | check upstream ETL |
| Weekly sampled precision | ≥0.90 | <0.85 | trigger a retraining review |

**Scenario B: RAG assistant**

Minimum dashboard:

- Retrieval: `hit_rate@k`, empty result rate, index age;  
- Generation: TTFT, completion tokens, JSON/tool failure rate;  
- Product: thumbs-down rate, handoff-to-human rate, task completion rate (if instrumentable);  
- Safety: injection hits, unauthorized-action refusals;  
- Cost: \$ per session, cache hit rate.

**Scenario C: label-free quality monitoring**

Sample 100 items a day: rules check whether citations are in the retrieved set; an LLM Judge scores faithfulness; humans review 20 items to calibrate the Judge. The cost stays under control — an order of magnitude better than "not looking at quality at all".

## Trade-offs interviewers ask about

1. **Proxy metrics vs offline golden sets**  
   - Proxies are fast and noisy; golden sets are slow and accurate. Alert on proxies live; calibrate against golden sets periodically.

2. **High-sensitivity alerts vs on-call fatigue**  
   - Page "actionable" first; exploratory drift goes into the daily report.

3. **Full-text logs vs privacy**  
   - Store hashes/summaries/features by default; sampling raw text requires compliance sign-off and a retention period.

4. **Monitoring model scores vs monitoring product outcomes**  
   - Ultimately align with the business (tickets closed, deals won); model scores are the middle layer.

## How FDEs use this in the field

- **Before launch**: tick the observability items in the [Productionization checklist](../../03-ai-in-production/productionization-checklist.md); at least 5 runbooks.  
- **Labeling standard**: every request carries `model_version`, `prompt_version`, `index_version`, `request_id`.  
- **Tie to SLOs**: quality proxies can feed error budgets (see [SLO/SLI and error budgets](../04-production-system-design/20-slo-sli-and-error-budgets.md)).  
- **Week-one deliverable**: one dashboard + alerts routed to a real person, not "we'll add monitoring later".  
- **Customer communication**: the weekly meeting looks at trends, not one-off accuracy showpieces.

## Related notes in this knowledge base

- Same track: [01-Data drift and concept drift](./01-data-drift-and-concept-drift.md), [07-Eval regression suites and CI gates](./07-eval-regression-suites-and-ci-gates.md)  
- Production: [Observability for AI systems](../04-production-system-design/06-ai-system-observability.md), [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)  
- Evaluation: [LLM-as-Judge](../03-evaluation-and-ml-fundamentals/08-llm-as-judge.md), [Evaluating RAG systems](../03-evaluation-and-ml-fundamentals/09-evaluating-rag-systems.md)

## Recap

Model monitoring = system SRE + data sentinels + quality sampling. An FDE's value is wiring the three layers into on-call and rollback, not piling up ownerless metrics. The next note covers how feature stores reduce training-serving skew.


## Going deeper: a dashboard built from scratch in one week

| Day | Deliverable |
|----|------|
| D1 | Request logs forced to carry the three version fields + request_id |
| D2 | L1: error rate, P95, \$/request |
| D3 | L2: language/length/empty-retrieval distributions |
| D4 | L3: daily sample of 50–100 items, rules + spot checks |
| D5 | 5 runbooks and alerts routed to a person |

### Alert tiers
- **P1**: availability collapse, safety refusals failing, runaway cost spike
- **P2**: quality proxies breaching thresholds repeatedly, drift crossing the act band
- **P3**: exploratory distribution shifts go into the weekly report

### Field checklist
- [ ] A "version dimension" drill-down exists, not just global curves
- [ ] Sampled evals and online proxy metrics can calibrate each other
- [ ] PII/raw-text retention complies with the contract
- [ ] Tied to the error-budget meeting (not just spam in a tech group chat)
- [ ] Training-serving skew has a dedicated check item

### Common misconceptions
GPU utilization with no quality; alert storms everyone learns to ignore; offline leaderboard scores substituting for live monitoring.

## References and sources

- Original synthesis: the L1/L2/L3 monitoring tiers and a minimal RAG dashboard.  
- The SRE four golden signals idea extended to ML.  
- Industry common knowledge on monitoring practices such as training-serving skew and PSI.  
- This knowledge base's observability notes and productionization checklist.
