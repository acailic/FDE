<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/05-联邦学习.md sha256:571b27f7809f602356af71a3bd55666f03ebf55676e5b606e26c4a0201a46fa4 -->
# Federated learning

One-sentence intuition: federated learning lets the model "go out and learn" while the data "stays local as much as possible" — but it is not zero-risk; gradients and aggregation can still leak, and engineering matters as much as governance.

## Intuition

**Federated learning (FL)**: multiple parties train locally on private data and upload only model updates (gradients / weight deltas); a coordinator aggregates them (e.g. FedAvg) into a global model. Motivations: data residency, keeping competitors isolated, and compliance limits on "raw data leaving the country / the domain".

| Role | Responsibility |
|------|------|
| Participant | Local training, quality gates, secure channels |
| Coordinator | Choosing the aggregation scheme, participant selection, the global version |
| Security layer | Transport encryption, optional secure aggregation, DP |

```mermaid
flowchart TD
  C[Coordinator] -->|Sends the model| A[Participant A]
  C -->|Sends the model| B[Participant B]
  A -->|Updates| C
  B -->|Updates| C
  C --> G[Global aggregation]
```

A taxonomy intuition: cross-device (massive numbers of phones) vs cross-silo (a few participants such as hospitals / banks). Enterprise FDEs mostly see cross-silo: few participants, and each party's data quality and legal terms matter more.

FL **does not automatically equal** a compliance pass: you still need agreements, audits, poisoning defenses, and membership-inference evaluation.

## Worked example (numbers and scenarios)

**Scenario A: three hospitals jointly building an imaging assistance model**

Raw images never leave the hospital; each hospital trains locally and uploads updates on a weekly cadence. The coordinator aggregates inside a trusted environment. The contract states: update retention, the right to withdraw, and incident liability.

**Scenario B: poisoning**

A malicious participant uploads poisoned updates that contaminate the global model. Mitigations: update clipping, anomaly detection, admission of trusted participants, and secure aggregation to reduce what any single party can observe.

**Scenario C: FL is not actually needed**

The customer is simply "afraid of handing data to the vendor". If centralized training inside the customer's VPC is possible (data never crosses the customer's boundary), it is often an order of magnitude simpler than FL. FL is a tool, not a medal.

| Option | Data location | Complexity |
|------|----------|--------|
| Centralized training (customer VPC) | Inside the customer | Medium |
| Centralized after masking | Depends on the masking | Medium |
| Federated | Local at multiple parties | High |
| Prompting / RAG only | Never enters training | Relatively low |

## Trade-offs interviewers ask about

1. **FL vs differential privacy?**  
   - They stack: local / central DP limits how much information the updates carry; FL alone without DP can still leak.  

2. **What is secure aggregation?**  
   - The coordinator can only see the aggregated result and cannot easily see any single party's update; implementation and performance carry costs.  

3. **Non-IID data?**  
   - When the parties' distributions differ a lot, the global model can be poor; it takes federated algorithms and evaluation design.  

4. **How does it relate to confidential computing?**  
   - TEEs / confidential computing can strengthen trust in the coordinator; that is yet another layer of engineering.  

## How FDEs use this in the field

1. First verify that "the data cannot be centralized" is a real constraint; on a false constraint, don't do FL.  
2. Write the threat model down: honest-but-curious coordinator? Malicious participants?  
3. Pilot with horizontal tabular data / small models to validate the engineering chain before talking about LLM-scale federation (rarely necessary).  
4. Governance: participant admission, withdrawal, audits, and model ownership.  
5. Talking point: "Federation reduces raw-data movement, not the security workload."

## Related notes in this knowledge base

- Same track: [03-Differential privacy](./03-differential-privacy.md), [11-Data residency and sovereignty](./11-data-residency-and-sovereignty.md), [08-AI governance SOC2-EU-AI-Act](./08-ai-governance-soc2-eu-ai-act.md), [06-Multi-tenancy and data isolation](./06-multi-tenancy-and-data-isolation.md)  
- Deployment: [04-Production system design/18-Deployment models SaaS-BYOC-OnPrem-air-gapped](../04-production-system-design/18-deployment-models-saas-byoc-onprem-air-gapped.md)

## Going deeper: incentives, evaluation, and exit

### Participant incentives
Who provides the compute, who owns the global model, how the commercial value is split — non-technical questions that decide whether FL lives or dies.

### Horizontal vs vertical
Feature alignment (vertical) and sample alignment (horizontal) differ greatly in engineering; sketch the data first, then pick the algorithm buzzword.

### Withdrawal and poisoning cleanup
After a participant withdraws, can its past updates be "forgotten" from the model? In reality perfect forgetting is very hard; the contract and the retraining policy must state this.

### When FDEs should say no
If the goal is "make the LLM smarter using three parties' private corpora" and the data can be centralized into the customer's trusted environment, prefer VPC training / RAG and skip FL.

### Recap
Federation is a constraint-driven architecture, not a resume keyword.

## Quick checklist and a one-week rollout

### 60-second self-check when you arrive
- Are success criteria measurable and alertable?
- On failure, can you block downstream or degrade instead of failing silently?
- Do key artifacts have a clear owner and a version?
- Is there a demonstrable rollback / rerun path?
- Are security and privacy controls shipped in the same iteration as the feature, rather than stickers at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the authoritative sources / identity / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Implement the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer talking points, and open risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally rollback / gating. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (stressed again)
- Only happy-path demos, no negative tests  
- Retries / automation amplifying incidents (missing idempotency or a kill switch)  
- Treating prompts / documents as the only enforcement point  
- Metrics that cannot be computed or that nobody watches  
- Cost, quality, and security as three mutually contradictory voices  

### Handoff line to upstream and downstream
"The exit from this concept note is a gate that can be written into an SOW and an operations manual someone can go on call with; the next note continues to fill in adjacent capabilities."

## References and sources

- Original synthesis: The boundaries of applicability for federated learning and trade-offs in enterprise cross-silo scenarios (this note).  
- FedAvg and other classic aggregation ideas (concept level).  
- This knowledge base's notes on residency and differential privacy.  
- Reminder: full-parameter federation of LLMs is unrealistic in most FDE projects; first pin down the target model shape.
