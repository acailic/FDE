<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/08-AI治理SOC2-EU-AI-Act.md sha256:2e9bb4a09194b7f0534da82c19f3f39eed6effab579a8ba1cb89a17dfd73e11a -->
# AI governance: SOC2 and EU AI Act

One-line intuition: governance locks "what the model may do" inside policies, controls and evidence — SOC2 leans toward proving a service organization's controls, the EU AI Act leans toward risk tiers and obligations; an FDE has to be able to translate them into gates, not play lawyer.

## Intuition

**AI governance**: how an organization decides, records, monitors and holds accountable AI systems across their whole life cycle — use-case approval, data, models, risk, human oversight, incidents.

**SOC 2**: the trust services criteria for service organizations (security, availability, confidentiality, processing integrity, privacy and other principles, scoped to what applies). Customers often ask for a SOC2 Type II report to prove the controls operate continuously and effectively. AI products fold into the existing controls: access, change, logging, vendors, incident response; plus model/data-specific controls added on top.

**EU AI Act**: the EU's artificial intelligence regulation, tiered by risk (unacceptable / high-risk / limited risk / minimal, and so on — details defer to the official text and its application dates). High-risk systems carry obligations for data governance, logging, human oversight, transparency and more. Even if the team is not in the EU, a customer's product entering the EU market can pass the requirements through.

```mermaid
flowchart TD
  Use[Use case] --> Risk[Risk tier]
  Risk --> Ctrl[Controls]
  Ctrl --> Ev[Evidence and audit]
  Ev --> Ops[Continuous monitoring]
```

The FDE's role: turn regulatory/audit language into **architectural controls + operational evidence**, and escalate to the legal/compliance owner — without substituting for their sign-off.

## Worked example (numbers/scenarios)

**Scenario A: a SOC2 audit asks about the AI support agent**

The auditor samples questions: who can change the system prompt? How are production changes recorded? How is the third-party model vendor assessed? You have to produce: change tickets, RBAC, audit log samples, the vendor's SOC report/DPA, incident drill records.

**Scenario B: a high-risk hiring-screening assistant**

If it falls into the high-risk use-case narrative: data quality, bias assessment, a human making the final decision, log retention and user notification are required. The product design moves from "fully automatic rejection letters" to "recommendation + human review".

**Scenario C: limited-risk transparency obligations**

Disclose to users that they are talking with an AI; mark deepfake-like content — product copy and UI need to leave room for both.

| Framework | Examples of evidence an FDE can deliver |
|------|------------------|
| SOC2 security | SSO, least privilege, secrets, audit |
| SOC2 change | Approval for prompt/model/index version changes |
| AI Act high-risk | Risk file, human-oversight design, logs |
| General | Incident response, vendor inventory |

## Trade-offs interviewers ask about

1. **Does having SOC2 mean AI Act compliance?**  
   - No. The overlap is in security controls; the sets of obligations differ.  

2. **Does self-hosting open models dodge governance?**  
   - No; responsibility is often bigger (you become the operator).  

3. **Will governance drag innovation to death?**  
   - Tier the governance: a fast path for low risk, heavy gates for high risk.  

4. **How does an FDE answer "are we compliant"?**  
   - "The controls are mapped; the final opinion belongs to compliance/legal" — a clear boundary actually earns points.  

## How FDEs use this in the field

1. Tier the use case by risk at project kickoff (a simple internal rubric is enough).  
2. Map against the customer's existing SOC2 controls and list the AI gaps.  
3. Keep contract and architecture in sync: residency, sub-processors, logs, human review.  
4. Prepare a "one-page audit sheet": data flows, models, controls, owner.  
5. Sound bite: "Governance is auditable gates, not values on a slide deck."

## Related notes in this knowledge base

- Same track: [Audit trails and traceability](./04-audit-trails-and-traceability.md), [AI incident response](./14-ai-incident-response.md), [Data residency and sovereignty](./11-data-residency-and-sovereignty.md), [PII handling and redaction](./02-pii-handling-and-masking.md)  
- OWASP: [OWASP Top 10 risks for LLM applications](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)  
- Production: [From POC to production](../04-production-system-design/01-from-poc-to-production.md)

## Going deeper: a sample control mapping table

### Mapping table sketch
| Obligation/principle | Control | Evidence |
|-----------|------|------|
| Access security | SSO+RBAC | Config screenshots/exports |
| Change management | Prompt/model PRs | Ticket number |
| Monitoring | Audit + alerting | Dashboard |
| Human oversight | HITL tooling | Design notes + sampling |
| Vendors | Inventory + DPA | Contract |

### Risk-tiering workshop
A half-day workshop: list use cases → initial tiering → gaps → scheduling. The output goes into the SOW.

### Multinational products
Design the defaults for the strictest sales region and relax the lower-requirement regions through configuration — the reverse is much harder.

### Recap
The governance deliverable is the mapping table and the evidence folder, not a values poster.

## Quick checklist and one-week rollout

### 60-second self-check on arrival
-  Are the success criteria measurable and alertable?
- When something fails, can downstream be blocked or degraded instead of failing silently?
- Do the key artifacts have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls built in the same iteration as the feature, rather than a sticker slapped on at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the sources of truth, identities and boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Ship the minimal control or a pipeline slice |
| D4 | Validate with realistic volumes / red-team samples |
| D5 | Write the runbook, the customer talking points and the residual risks |

### The 60-second interview version
First give the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally the rollback/gates. An FDE earns points through operability, not through stacking buzzwords.

### Common anti-patterns (repeated)
- Only a happy-path demo, no negative tests  
- Retries/automation amplify the incident (no idempotency or no kill switch)  
- Treating the prompt/documentation as the only enforcement point  
- Metrics that cannot be computed, or that nobody watches  
- Cost, quality and safety split into three voices that contradict each other  

### Handoff line to upstream and downstream
"What this concept page hands over is a gate that can be written into the SOW and an operations guide someone can go on call with; the next note keeps filling in the adjacent capabilities."

## References and sources

- Original synthesis: translating the SOC2 and AI Act risk narratives into FDE gates and evidence (this note).  
- Public information on AICPA SOC 2 and the EU AI Act (defer to the official text / advisory opinions).  
- This knowledge base's close reading of the OWASP LLM Top 10 (complementary technical risks).  
- Reminder: regulations are time-sensitive; verify the applicable version and jurisdiction before delivery.
