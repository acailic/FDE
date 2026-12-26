<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/04-审计轨迹与可追溯.md sha256:3073e50be2b1f648d7c92d041195b0c96b803f22197376bf894a5b49098d3455 -->
# Audit trails and traceability

One-sentence intuition: audit trails make "who did what, to which data, with which model, when" provable — traceability is the oxygen of governance and incident retrospectives.

## Intuition

**Audit trail**: a time-ordered record of security-relevant events that is complete enough, tamper-resistant, and searchable. An AI system must cover at least:

| Object | What to record |
|------|--------|
| Identity | User / service / Agent identity, tenant, impersonation switches |
| Request | Session id, time, endpoint, tool name and a parameter digest |
| Data access | Retrieved doc_id, row-level policy version, whether a deny was hit |
| Model | Model name / version, prompt template version, decoding parameters |
| Output | Answer hash, whether it includes outbound sends, human overrides |
| Control plane | Key rotation, policy changes, index rebuilds |

**Traceability**: from a customer-facing answer you can trace back to the evidence chunks, the policy version, and the model version; from a tool call you can trace back to the authorization decision.

```mermaid
flowchart LR
  Req[Request] --> L[Audit log]
  Retr[Retrieval hit] --> L
  Tool[Tool call] --> L
  L --> SIEM[SIEM/lake]
  L --> Inc[Incident retrospective]
```

Note: full prompt text may contain PII — auditing must balance "enough" against "minimization": store reference ids and hashes; access the raw text with secured tokens when necessary.

## Worked example (numbers and scenarios)

**Scenario A: retrospective on a wrong refund**

The business complains: the Agent issued refunds recklessly. The audit shows:

1. User X, tool `refund`, amount 899  
2. The policy version at the time, v3, allowed automatic approval below 100 and required human review at 100 or above — but the flag `skip_hitl=true` had been left on by mistake  
3. The linked change ticket: who changed the flag, when  

Without the audit, it becomes mutual blame.

**Scenario B: investigating a permission leak-through**

A user should not see HR documents. The logs show retrieval returned `doc_id=HR-..` — dig further into whether the metadata lacks an ACL or the filter was bypassed.

**Scenario C: compliance spot checks**

A SOC2 / customer audit samples 25 high-risk conversations: export an audit package (identity, time, model version, tools, human-confirmation records) with no unnecessary plaintext PII.

| Field | Recommendation |
|------|------|
| request_id | Globally unique |
| actor | Both the user and the service principal |
| resource | Data / tool |
| decision | allow/deny reason code |
| versions | Model / policy / index |
| ts | UTC |

## Trade-offs interviewers ask about

1. **Don't logs themselves leak?**  
   - They can; hence tiered storage, access control, masking, and retention periods.  

2. **Can distributed tracing (trace) replace auditing?**  
   - Trace helps debugging; audits emphasize the completeness and tamper-resistance of security events. Use them together.  

3. **Should you store every token?**  
   - By default no; cost and privacy both blow up. Sample by risk or cold-store to object storage.  

4. **Blockchain auditing?**  
   - Most enterprises are fine with WORM / object lock / SIEM; don't put things on a chain for the story.  

## How FDEs use this in the field

1. Go-live gate: high-risk tools without auditing are not allowed to be switched on.  
2. Build the field dictionary together with legal / security.  
3. Drill "tracing one wrong answer back to the root cause" in ≤30 minutes.  
4. Divide labor with observability: metrics/trace watch health, audit watches accountability.  
5. Talking point: "Intelligence that cannot be traced is just automation that cannot be held accountable."

## Related notes in this knowledge base

- Same track: [14-AI incident response](./14-ai-incident-response.md), [08-AI governance SOC2-EU-AI-Act](./08-ai-governance-soc2-eu-ai-act.md), [10-RBAC-ABAC and Agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md), [01-Prompt injection and defense](./01-prompt-injection-and-defense.md)  
- Production: [04-Production system design/06-Observability for AI systems](../04-production-system-design/06-ai-system-observability.md)  
- OWASP: [../../07-外文精读/07-OWASP-LLM应用风险Top10.md](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)

## Going deeper: tamper-resistance and retention

### Tamper-resistance options
WORM object storage, append-only logs, SIEM checksums, a separate account that writes the audit. Your application's own DB tables can be modified by users with the same privileges — not enough.

### Retention
Security audit logs and product analytics logs get separate TTLs. What compliance requires keeping long-term is masked and cold-stored.

### Correlation IDs
`trace_id` / `request_id` / `session_id` / `tenant_id` run through the gateway, retrieval, model, and tools. Missing any one link breaks the accountability chain.

### Spot-check cadence
Each month, randomly sample 20 high-risk operations and manually verify whether policies were bypassed.

### Recap
Traceability is a design property: fields, storage, permissions, and drills — the four-piece set.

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

- Original synthesis: Minimal audit fields for AI systems and traceability acceptance (this note).  
- Audit-evidence thinking from SOC2 / ISO and the like (at the control-objective level).  
- This knowledge base's observability note and OWASP close reading.  
- Reminder: the audit system is itself a sensitive system; protect it at the highest watermark.
