<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/12-IAM与最小权限.md sha256:0f818293d260776a85c99dc5a4fc5322cfd0657fd6f49f8f44d1be307ae0959d -->
# IAM and least privilege

One-line intuition: IAM decides "who may touch what"; least privilege means deny by default and open only the shortest privileges needed to get the task done — it applies to people and agents alike.

## Intuition

**Identity and access management (IAM)** covers the identity life cycle, authentication, authorization, privilege management and audit. Cloud IAM (roles, policies, condition keys) and application RBAC are two layers that usually exist side by side.

**Least privilege**: a principal gets only the necessary permissions — bounded in time, bounded in resources, bounded in actions. The opposite is the shared admin account, long-lived AK/SK pairs, and `"*:*"` policies.

The privilege surface of an AI system:

| Principal | Common over-grants |
|------|----------------|
| Data scientist | Read-only on production object storage quietly becomes read-write |
| CI pipeline | Administrator on the cloud account |
| Agent runtime | Full-table queries, unrestricted outbound network |
| Vector pipeline | Reads every bucket |
| Support staff | Reads production prompts with no audit trail |

```mermaid
flowchart TD
  Id[Identity] --> AuthN[Authentication]
  AuthN --> AuthZ[Authorization policies]
  AuthZ --> Res[Resource actions]
  AuthZ --> Aud[Audit]
```

Privilege elevation should go through JIT (just-in-time), approval and expiry; break-glass comes with two-person control and a retrospective.

## Worked example (numbers/scenarios)

**Scenario A: an agent queries the warehouse**

Wrong: the service account can `SELECT` from any database. Right: only `views.ai_safe_*`; row-level policies; statement timeouts and scan limits.

**Scenario B: credentials leak into the repo**

CI accidentally prints environment variables and IAM keys leak. Mitigations: short-lived credentials, OIDC federation into the cloud (no long-term keys), leak scanning.

**Scenario C: permission creep over six months**

Roles were never revoked when the project ended. Quarterly access reviews cut permissions; the metric: the number of privileged human and machine identities.

| Practice | Notes |
|------|------|
| Deny by default | Allow explicitly |
| Separation of duties | Who changes policy ≠ who approves |
| Short-lived credentials | On the scale of hours |
| Conditional policies | IP/VPC/time/MFA |
| Continuous discovery | Shrink unused permissions |

## Trade-offs interviewers ask about

1. **Give developers admin because it is faster?**  
   - Fine temporarily in a POC; before production it must be revoked and the risk written down.  

2. **ABAC conditions vs many roles?**  
   - Conditions reduce role explosion; too much complexity gets hard to audit.  

3. **Human vs machine identities?**  
   - Manage them separately; machines use workload identities.  

4. **And zero trust?**  
   - Least privilege is one of the pillars of zero trust; continuous verification is also required.  

## How FDEs use this in the field

1. List every human/machine identity and its cloud + application permissions.  
2. Give agents/tools their own roles; borrowing personal cloud keys is forbidden.  
3. Privilege review before go-live; cut again 30 days after.  
4. Hook up SSO groups; avoid local permanent admins.  
5. Sound bite: "Permissions are liabilities — as few as possible, as short as possible."

## Related notes in this knowledge base

- Same track: [Enterprise SSO: SAML and OIDC](./09-enterprise-sso-saml-oidc.md), [RBAC, ABAC and agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md), [OAuth2, JWT and service credentials](./13-oauth2-jwt-and-service-credentials.md), [Secrets management](./15-secrets-management.md)  
- Capability: [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md)  
- OWASP: [OWASP Top 10 risks for LLM applications](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)

## Going deeper: machine identities and reviews

### Workload identity
K8s SA → cloud IAM role; node-level all-powerful roles are banned. Agent deployments get their own SA.

### Permission analytics
Use the cloud's "last used" times to shrink policies; quarterly access review meetings leave minutes behind.

### Policy testing
IAM simulators/dry runs: before release, confirm you will not accidentally kill production read-only paths, and that you will not open writes either.

### Human accounts
Personal cloud accounts stay separate from production; production uses federated login + MFA.

### Recap
Least privilege is a continuous process: grant, use, shrink, grant again.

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

- Original synthesis: an IAM least-privilege checklist for AI/agent delivery (this note).  
- Cloud vendors' IAM best practices (tailor to the customer's cloud).  
- This knowledge base's notes on permissions and SSO.  
- Reminder: policy as code — go through PRs and planned policy diffs.
