<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/27-模型路由与级联.md sha256:c41965daa87743f9200023a8aee43eecab6bfcc3f724bb0ee3504942088b7ccc -->
# Model routing and cascading

One-sentence intuition: don't let the flagship model answer everything — lead with a cheap fast model and escalate the hard cases, minimizing average cost and latency subject to a quality constraint.

## Intuition

**Model routing** selects the model or prompt tier by request features. **Cascading** is the sequential form: small first, large later — call the bigger model only when the small one isn't confident enough or validation fails.

Where routing signals come from:

| Signal | Examples |
|------|------|
| Intent classification | chit-chat / refund / legal |
| Length and complexity heuristics | multi-hop, math keywords |
| Small-model confidence | entropy, refusals, self-consistency |
| Business risk | money amounts, medical, compliance |
| Tenant plan | SLA tier |
| Validators | schema, unit tests, retrieval hits |

```mermaid
flowchart TB
  Req[Request] --> Gate[Safety / quota gate]
  Gate --> R[Router]
  R --> S[Small fast model]
  S --> C{Validate / confident?}
  C -->|pass| Out[Response]
  C -->|fail| L[Large slow model]
  L --> Out
  R -->|high-risk direct| L
```

The objective, approximated: \(\min \mathbb{E}[cost]\) s.t. quality ≥ SLO. Without routing, cost is held hostage by the hardest 5% of requests.

## Worked example (numbers/scenarios)

**Illustrative numbers**: small model \$0.1/1M tokens, large model \$1/1M; 90% of traffic is solved by the small model, 10% escalates.

- No routing, all large: cost baseline 100%  
- With routing: on the order of \(0.9\times10\% + 0.1\times100\% \approx 19\%\) (plus routing itself and possible double calls)  

If the escalation path calls the small model first and then the large one, that 10% pays twice — do that arithmetic explicitly.

**Scenario: coding assistant**  
Syntax-level completion → small/local; architecture-level questions → large. Validation: compile/test.

**Scenario: misrouting**  
The classifier treats a "complaint lawyer's letter" as chit-chat → the small model answers nonsense. High-risk intents must **escalate or go to a human by default** — you can't optimize for savings alone.

## Trade-offs interviewers ask about

1. **Who plays the router?**  
   - Rules, a lightweight classifier, embedding similarity, or the same small LLM. Complex routing itself has latency and errors.

2. **Cascade vs calling the large model directly**  
   - Cascading saves average cost but adds tail latency and complexity. Look at the shape of the traffic.

3. **Do users notice they've been "downgraded"?**  
   - If the quality gap is obvious, it hurts the brand. You can guarantee the model for paid tiers.

4. **Relation to agents?**  
   - An agent can also route tools and models internally; don't allow unconstrained multi-layer nesting that makes spend uncontrollable.

## How FDEs use this in the field

- Get the eval set and the cost dashboard in place before turning on smart routing.  
- Define escalation reason codes to make analysis possible.  
- Shadow mode: production still takes the large model while a side channel records whether the small model could have handled it.  
- Set explicit SLOs: accuracy, P95 latency, monthly cost.  
- A rollback switch: one click for "all large / all small".

### Routing feature engineering

- Language, presence of code blocks, whether browsing is needed, conversation turns, retrieval scores.  
- Avoid the easily gamed, purely user-reported "this is a hard problem".  
- Adversarial case: users push you to escalate to burn resources — you need quotas.

### Designing cascade validators

A good validator is hard (regex, types, tests).  
A weak validator vouches for itself: "I'm confident".  

They compose: hard validation first, soft scores second.

## Related notes in this knowledge base

- Concepts: [21-scaling-laws](./21-scaling-laws.md), [22-inference-time-compute](./22-inference-time-compute.md), [29-enterprise-deployment-model-selection](./29-enterprise-deployment-model-selection.md), [28-prompt-cache-and-semantic-cache](./28-prompt-cache-and-semantic-cache.md)  
- Interview questions: [20. Ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [10. Choosing between classifier precision and recall](../../09-interview-questions/1-llm-and-ai-fundamentals/10-classifier-precision-vs-recall.md), [19. Arguments against using agents](../../09-interview-questions/1-llm-and-ai-fundamentals/19-arguments-against-agents.md)

## Going deeper: the router needs versioning too

Change the routing rules or the classifier model and cost and quality change together. The release safety net includes:
- shadow-traffic comparisons;
- escalation-rate monitoring;
- quality reports by intent.

## Recap

Routing and cascading free average cost from the "all-flagship" default. Risky intents escalate by default, validators should be hard, and always keep a master switch.

## Supplement: escalation-rate anomaly alerts

If the escalation rate drifts from 10% to 40%:
- was a routing threshold changed?  
- did the small model's version roll back?  
- attack traffic?  
- validators too strict?  

The escalation rate is the leading indicator for cost and belongs on the on-call dashboard.


## Practice exercise (optional)

1. Using this note's concepts, find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flow diagram three people can understand.  
3. Give that decision point 5 regression test cases (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and check it against your gaps.

## Glossary (this note)

Collect the terms that appear for the first time in this note into the team vocabulary list, so the same concept doesn't circulate under several names (mixing "hallucination / hallucination generation" or "alignment / calibration"). Terminology consistency is itself a collaboration-efficiency problem.

## References and sources

- Original synthesis: the cost–quality–risk triangle.  
- Academic and industry blogs on model cascading / routing.  
- The cloud vendors' "router" product documentation (similar concepts).  
- Classification thresholds and the precision-recall trade-off (cross-linked interview question).
