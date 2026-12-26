<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/10-RBAC-ABAC与Agent运行时身份.md sha256:7719c2ece22f9db8f46373d64d212bc9902e759d2f714865a730cbfc02f681fa -->
# RBAC, ABAC and agent runtime identity

One-line intuition: RBAC grants permissions by role; ABAC makes fine-grained decisions on attributes; and an agent additionally needs a "runtime identity" — on whose behalf it acts, and how much authority it can borrow.

## Intuition

**RBAC (role-based)**: user → role → permission. Simple, easy to audit, prone to role explosion.

**ABAC (attribute-based)**: policies written with subject, resource, environment and action attributes (e.g. "department=HR AND resource tag=HR AND time=weekday"). Fits row-level/document-level control; more complex.

**Agent runtime identity** raises additional questions:

| Pattern | Meaning | Risk |
|------|------|------|
| User delegation | The agent acts holding the user's token | With permissions too broad, the blast radius equals the user's |
| Service identity | The agent uses its own machine identity | Needs fine-grained permissions + impersonating the user to read data |
| Dual identity | Service authentication + user authorization context | The common robust design |

```mermaid
flowchart TD
  U[User identity] --> P[Policy engine]
  A[Agent service identity] --> P
  R[Resource attributes] --> P
  P -->|allow/deny| T[Tool execution]
```

Anti-patterns: agents sharing one all-powerful service account that reads the whole company; or handing the user's JWT verbatim to an untrusted tool chain.

## Worked example (numbers/scenarios)

**Scenario A: permission-aware RAG**

ABAC before retrieval: `user.clearance >= doc.clearance AND doc.tenant == user.tenant`. The agent gets no separate "privilege escalation" channel.

**Scenario B: tool calling**

`create_ticket` is allowed; `wire_transfer` requires the role `finance.approver` + amount under the limit + HITL. An agent identity does not get approved just because "it can talk".

**Scenario C: role explosion**

80 bespoke roles per customer. Governance changes to: baseline RBAC + resource attribute tags, with policies centralized.

| Decision | Recommendation |
|------|------|
| Coarse-grained admin plane | RBAC |
| Document/row level | ABAC/ReBAC |
| High-risk tools | Explicit allowlist + human review |
| Impersonating users | Short-lived, audited, never usable for privilege escalation |

## Trade-offs interviewers ask about

1. **RBAC alone?**  
   - Works for the admin plane; usually not enough for the data plane.  

2. **Should an agent hold more permissions than the user?**  
   - No by default. Exceptions need a written risk acceptance.  

3. **ReBAC (relationship-based)?**  
   - The Google Zanzibar family; fits complex sharing relationships, but the adoption cost is high.  

4. **Put the policy in the prompt?**  
   - Documentation only; enforcement lives in the policy engine/data layer.  

## How FDEs use this in the field

1. Draw the identity map: four boxes for users, agents, tools and data.  
2. Annotate every tool with the permissions it needs and its identity pattern.  
3. Connect enterprise SSO claims → roles/attributes.  
4. Put cross-permission and privilege-escalation tests into acceptance.  
5. Sound bite: "An agent is a principal, not the administrator of the universe."

For the detailed design, see this knowledge base's [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md).

## Related notes in this knowledge base

- Capability: [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md)  
- Same track: [Enterprise SSO: SAML and OIDC](./09-enterprise-sso-saml-oidc.md), [IAM and least privilege](./12-iam-and-least-privilege.md), [Agent sandboxes and execution isolation](./16-agent-sandboxing-and-execution-isolation.md), [Multi-tenancy and data isolation](./06-multi-tenancy-and-data-isolation.md)  
- Retrieval: [Permission-aware RAG](../02-retrieval-and-agents/18-permission-aware-rag.md), [Bounded autonomy and human in the loop](../02-retrieval-and-agents/20-bounded-autonomy-and-hitl.md)

## Going deeper: policy engines and testing

### Policy as code
Use a testable policy language/engine (or a central service), with unit tests attached: given subject attributes and a resource, expect allow/deny.

### Token exchange
The user → agent service token exchange constrains audience and scope, so the token cannot be grabbed into a browser and misused.

### Emergency elevation
break-glass roles carry time limits and alerting; ban the "long-lived god-mode agent".

### And retrieval
The ABAC decision must happen before retrieval; a prompt that says "don't look at other people's files" has no effect.

### Recap
Runtime identity design comes before the tool list; the tool list comes before prompt eloquence.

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

- Original synthesis: RBAC/ABAC and dual-identity design for agents (this note).  
- This knowledge base's long-form note on enterprise SSO and permission models.  
- The insecure-output and permission-related items in the OWASP LLM list.  
- Reminder: measure permission testing with "should fail" cases.
