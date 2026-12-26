<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/14-AI事件响应.md sha256:9446a8101541380dafce032f56ad3c1d20d2b5524379b7cf18e4959b2d09193a -->
# AI incident response

One-line intuition: an AI incident is not just a 500 — it also includes a successful prompt injection, cross-tenant leakage, toxic output, model poisoning, and secrets ending up in prompts; the response needs owners, playbooks, and switches.

## Intuition

**Incident response (IR)**: prepare → detect → contain → eradicate → recover → review. AI systems extend classic IR to the "content and decisions" layer.

Typical AI incident categories:

| Category | Example |
|------|-----|
| Security | injection leading to tool abuse, data exfiltration |
| Privacy | PII into logs / echoed back by the model |
| Integrity | poisoned corpus, a wrong index released to everyone |
| Availability | vendor outage, cost blowout |
| Safety and alignment | harmful / discriminatory output appearing at scale |
| Compliance | unapproved use cases getting enabled |

```mermaid
flowchart LR
  Det[Detect] --> Tri[Triage]
  Tri --> Con[Contain: disable tools / switch to read-only / take offline]
  Con --> Ev[Forensics: audit and versions]
  Ev --> Fix[Fix]
  Fix --> PIR[Review and gates]
```

Key preparation artifacts: **kill switches** (disable tools, switch to a rules engine, degrade to FAQ), **communication templates**, **forensics-package fields**, **on-call RACI**.

## Worked example (numbers / scenarios)

**Scenario A: indirect injection triggers bulk exfiltration**

Detect: a sudden spike in outbound webhooks. Contain: revoke tool credentials, cut egress, invalidate sessions. Forensics: the related `request_id`s, the retrieved `doc_id`s, prompt template versions. Eradicate: clean the poisoned documents, fix the filter, add HITL. Review: red-team samples go into the library.

**Scenario B: a hallucinated policy causes customer complaints**

Not a security incident, but it needs the lightweight IR flow: roll back the index version, publish a correction, spot-check similar Q&A.

**Scenario C: the model vendor serves wrong content in the middle of the night**

Degrade to a backup model or read-only retrieval summaries; hold the error-budget meeting the next day.

| Severity | Example | Initial action |
|--------|-----|----------|
| SEV1 | large-scale leak / financial loss | shut down all high-risk tools + loop in management |
| SEV2 | localized cross-tenant leakage / harmful output | tenant-level disable + fix |
| SEV3 | a single hallucination complaint | ticket + content fix |

## Trade-offs interviewers ask about

1. **Shut down the whole assistant the moment something happens?**  
   - Depends on the blast radius; cut high-risk capabilities first, keep read-only value running.  

2. **Merge with traditional AppSec IR?**  
   - Merge the on-call, but the playbook needs AI-specific entries.  

3. **Disclose publicly or not?**  
   - Legal/contracts decide; engineering prepares the factual timeline.  

4. **Who gets blamed in the review?**  
   - Blame the gaps in the system; no scapegoating individuals.  

## How FDEs use this in the field

1. Deliver the minimal IR runbook before go-live (including kill-switch operation).  
2. Run one tabletop drill of an injection or cross-tenant incident.  
3. Make sure the audit fields are enough for forensics (see the audit note).  
4. Wire the escalation path into the customer's SOC.  
5. Talking point: "Intelligence without a switch is a risk you cannot contain."

Build a scenario library against the OWASP LLM risks: [07-OWASP-LLM application risks Top10](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md).

## Related notes in this knowledge base

- Foreign material: [07-OWASP-LLM application risks Top10](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)  
- Same track: [01-Prompt injection and defense](./01-prompt-injection-and-defense.md), [04-Audit trails and traceability](./04-audit-trails-and-traceability.md), [08-AI governance SOC2-EU-AI-Act](./08-ai-governance-soc2-eu-ai-act.md), [16-Agent sandboxing and execution isolation](./16-agent-sandboxing-and-execution-isolation.md)  
- Production: [04-Production system design/16-Degradation and vendor failover](../04-production-system-design/16-degradation-and-vendor-failover.md), [04-Production system design/20-SLO / SLI and error budgets](../04-production-system-design/20-slo-sli-and-error-budgets.md)

## Going deeper: communications, forensics, and the review

### Communications
Internal channels, Customer Success, Legal, and PR each have a role; technical facts and external statements get separate approval.

### Minimal forensics-package checklist
Timeline, list of request_ids, model/prompt/index versions, tool calls, related document ids, change tickets.

### 24/72 hours
24h: containment and customer notification (if needed); 72h: root cause and interim controls; two weeks: verify the gate fixes.

### Tabletop drill scenario
"An injection sentence is planted in the retrieval corpus and triggers exfiltration" — walk through the roles and the switches.

### Recap
IR capability = switches + audit + playbook + drills; miss one and all you have is post-hoc arguing.

## Quick checklist and a one-week rollout

### 60-second self-check on arrival
-  Are the success criteria measurable and alertable?
- When it fails, can you block downstream or degrade instead of staying silent?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Do security and privacy controls iterate with the feature instead of being stickers slapped on at go-live?

### Suggested one-week rhythm
| Day | Action |
|----|------|
| D1 | Map the current state and the blast radius; name the authoritative sources / identities / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (should-fail cases) |
| D3 | Land the minimal control or a pipeline slice |
| D4 | Validate with real-world magnitudes / red-team samples |
| D5 | Write the runbook, the customer talking points, and the residual risks |

### The 60-second interview version
Start with the business blast radius of the problem, then 2–3 key controls and observable evidence, and finally the rollback/gate. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (restated)
- Only a happy-path demo, no negative tests  
- Retries/automation amplify the incident (missing idempotency or missing switches)  
- Treating prompts/docs as the only enforcement point  
- Metrics nobody can compute or nobody watches  
- Cost, quality, and security telling three mutually contradictory stories  

### Handoff line for upstream and downstream
"The exit of this concept page is a gate you can write into the SOW and an operations guide someone can go on-call with; the next note keeps filling in adjacent capabilities."

## References and sources

- Original synthesis: AI-specific incident types and an FDE-deliverable IR playbook (this note).  
- The classic IR phase model + OWASP LLM risk scenarios.  
- The audit and degradation notes in this knowledge base.  
- Reminder: drills expose missing switches better than polished documents do.
