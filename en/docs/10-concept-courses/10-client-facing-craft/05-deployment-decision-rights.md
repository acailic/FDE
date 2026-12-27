<!-- en-source: docs/10-概念课程/10-客户面手艺/05-部署决策权Deployment-Decision-Rights.md sha256:f5d8225f80e00448859e219f97168f408254daa0b0583f144ee9da69607abc98 -->
# 05 · Deployment decision rights

One-line intuition: the deployment shape (SaaS / BYOC / private cloud / air-gapped) is often not the technically optimal solution but an organizational question of **who has the authority to decide and who carries the risk** — find the decision rights first, then draw the architecture.

## Intuition

**Deployment decision rights** clarify: for data residency, egress, identity, keys, change windows and incident accountability, which roles hold veto / advisory / informed rights. When RACI isn't enough, at minimum nail down "who is D (decider)".

Common roles:

| Role | Usually cares about |
|------|--------|
| Business sponsor | Go-live timing and results |
| Security / compliance | Residency, audit, vendors |
| Platform / Infra | Networking, K8s, keys |
| Legal / procurement | Contracts and data terms |
| You (the FDE) | Viable paths and evidence |

Typical symptom of having no decision rights map: every weekly alignment meeting ends in "agreed in principle", and the environment request stays stuck in an anonymous queue forever.

```mermaid
flowchart TB
  Need[Business needs an AI capability] --> Rights[Decision rights map]
  Rights --> Form[Deployment shape options]
  Form --> Evidence[Security and cost evidence]
  Evidence --> Gate[Written decision]
  Gate --> Build[Implementation]
```

## Worked example (numbers/scenarios)

**Scenario A: security holds a one-vote veto**

The business wants a two-week SaaS pilot; security requires data never to leave the campus.  
Wrong: team up with the business to fight over the schedule.  
Right: mark security as **D (decides residency)** and the business as **A (accountable for the outcome)**; rework the proposal into a thin VPC/BYOC slice, or a **written exception** for de-identified samples to cross the boundary — present both paths and let the people with authority sign.

**Scenario B: the platform team is the hidden D**

The model gateway must go through the enterprise's unified egress. Building a private tunnel on the side is political death. Decision rights: the platform owns egress, you own application configuration — co-design early.

**Scenario C: procurement lead time**

The hardware an air gap needs takes 12 weeks to procure; the pilot needs only 4. Split the decision rights: the pilot runs in an isolated VPC; air-gapped becomes Phase 2, with the sponsor confirming the sequence — no fake promises.

## Trade-offs interviewers ask about

1. **Can the FDE make the deployment decision for the client?**  
   - No — you cannot sign for someone else's risk. You provide options and consequences and push the right person to decide.  

2. **Caught between security and the business**  
   - Bring the conflict into the open on one option table; relaying messages privately loses.  

3. **"Build first, patch compliance later"**  
   - In a highly regulated industry that's a career risk; record the objection and the escalation path.  

4. **In multi-region, who decides failover?**  
   - Designate it in advance; arguing about decision rights mid-incident is a second incident.

## How FDEs use this in the field

- **Week-1 output**: a one-page Decision Rights (topic → D/A/C/I → due date).  
- **Architecture review**: at every arrow ask "does crossing this boundary have D's consent?"  
- **Minutes phrasing**: "On X, Y decides by date Z; options in the annex."  
- **Tie to scope**: the deployment shape goes into the Scope In/Out, not into verbal agreements.

## Related notes in this knowledge base

- Same track: [02 Scoping vague problems](./02-scoping-vague-problems.md), [04 Explaining trade-offs to non-engineers](./04-explaining-trade-offs-to-non-engineers.md), [07 Stakeholder management](./07-stakeholder-management.md)  
- Concepts: [Deployment models: SaaS, BYOC, on-prem, air-gapped](../04-production-system-design/18-deployment-models-saas-byoc-onprem-air-gapped.md), [VPC and air-gapped deployment](../04-production-system-design/08-vpc-and-air-gapped-deployment.md), [Enterprise deployment model selection](../01-llm-and-genai-fundamentals/29-enterprise-deployment-model-selection.md)  
- Capability: [Air-gapped and tactical edge deployment](../../05-skill-building/air-gap-and-tactical-edge-deployment.md)  
- Interviews: [Client simulation drills](../../04-interviews/customer-simulation-drills.md), [Palantir FDSE interview guide](../../04-interviews/palantir-fdse-interview-guide.md)

## Going deeper: a decision rights table example

| Topic | D decides | A drives it | C consulted | I informed |
|------|--------|------------|--------|--------|
| Does data leave the network | CISO | Business sponsor | Legal, FDE | Platform |
| Model vendor | Architecture committee | FDE | Security | Business |
| Pilot user scope | Business sponsor | Business manager | FDE | Security |
| Production change window | Platform | FDE | Business | Support |

### Escalation path

A disagreement outlives the agreed date → escalate to a joint session of sponsor + security lead; still no result → pause development (cheaper than building blind).

### Anti-patterns

- Treating "a nod in the meeting" as the decision, with no signature.  
- Making the most enthusiastic engineer the D.  
- Ignoring the silent veto of procurement and legal.

## Recap

Decision rights are deployment's true critical path. The next note covers benefits realization: after go-live, how to prove that money and risk actually moved.

## First-week on-site interview list (minimum set)

| Must interview | Output to walk away with |
|------|----------------|
| Business sponsor | Outcome definition and timebox |
| Security contact | Residency red lines and the exception process |
| Platform / network | Egress, DNS, certificate path |
| Identity administrator | SSO / service account feasibility |
| Frontline representative | The real work and what people fear |

Starting to build while interviews are missing is the most common precursor of a deployment decision-rights incident.

## Engineering discipline while the decision is still pending

- May continue: a Walking Skeleton that doesn't depend on the undecided boundary (fake data / de-identified).
- May not continue: real data leaving the boundary, production write paths, procurement lock-in.
- Ask at every daily stand-up: is anyone "pretending it's already approved"?


Make it a mantra: "who signed the decision?" predicts the delivery date better than "is the architecture pretty?".

## References and sources

- Original synthesis: the organizational decision rights behind deployment shapes (this note)  
- In this knowledge base: deployment models, VPC/air-gapped, client simulation  
- A field adaptation of RACI / decision rights thinking (not copied from external course material)
