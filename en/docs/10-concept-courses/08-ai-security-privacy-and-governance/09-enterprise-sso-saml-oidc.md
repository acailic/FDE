<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/09-企业SSO-SAML-OIDC.md sha256:6b28c75282a9d70a3a2cc2f52087a865a4cf478123f3e5ad37be7775d7d39153 -->
# Enterprise SSO: SAML and OIDC

One-line intuition: what the enterprise wants is "sign in with the company account, and access dies the day someone leaves" — SAML/OIDC hands the identity truth to the IdP, and the application only consumes assertions/tokens.

## Intuition

**Single sign-on (SSO)**: the user signs in once and gets access to many applications. The enterprise IdP (Okta, Entra ID, Keycloak and similar) is the identity authority.

| Protocol | Common settings | Credential form |
|------|----------|----------|
| SAML 2.0 | Traditional enterprise SaaS | XML assertions |
| OIDC | Modern apps/APIs/SPAs | ID token (JWT), usually paired with an OAuth2 access token |
| OAuth2 | Delegated authorization | Access/refresh tokens (not an authentication protocol itself) |

```mermaid
flowchart LR
  U[User] --> App[AI application]
  App --> IdP[Enterprise IdP]
  IdP -->|SAML assertion/OIDC Token| App
  App --> Sess[Application session established]
```

FDE key points:

1. **Enforce SSO**: turn off local permanent passwords, or keep them only for break-glass  
2. **SCIM / joiner-mover-leaver**: the account life cycle  
3. **Claim mapping**: email, department, groups → application roles  
4. **Sessions and logout**: SLO support is uneven — test it  

The capability-reinforcement note expands the details and the permission model; this note covers the essentials of wiring in an AI product.

## Worked example (numbers/scenarios)

**Scenario A: a 50-person pilot connected to Entra ID**

OIDC authorization code + PKCE; the `groups` claim maps to application roles `ai.admin` / `ai.user`. When someone leaves, the IdP disables the account and the refresh token dies — verify "it no longer works the next day".

**Scenario B: only social login was built**

The customer's security team rejects it: an enterprise IdP is mandatory. The POC login has to be rebuilt, and the schedule often overruns — align early.

**Scenario C: SAML and OIDC side by side**

The old BI runs on SAML, the new agent console on OIDC; one IdP, two application integrations. Keep the role claims identically named to cut down on double bookkeeping.

| Integration item | Acceptance |
|--------|------|
| SP/client configuration | Correct ACS/redirect URI |
| Signing/encryption | Assertion signatures verified |
| Claims | Groups/roles complete |
| Clock | Skew tolerance configured |
| Departure | Access denial tested end to end |

## Trade-offs interviewers ask about

1. **SAML or OIDC?**  
   - New applications lean OIDC; if the customer only offers SAML, adapt. Do not start an ideological war.  

2. **Store the JWT directly in the browser as the session?**  
   - Watch out for theft and revocation; enterprises usually use a short-lived access token plus server-side session/refresh policies.  

3. **Does service-to-service traffic also go through SSO?**  
   - User SSO ≠ service credentials; see the OAuth2/JWT and service credentials note.  

4. **And MFA?**  
   - MFA is enforced by IdP policy; the application can require claims such as `amr`.  

## How FDEs use this in the field

1. In the first week, confirm the IdP type and whether SSO is mandatory.  
2. Write into the RACI who maintains the role claims (IdP groups or inside the application).  
3. The AI admin plane (changing prompts, exporting logs) must sit behind SSO + strong roles.  
4. Read this knowledge base's full capability-reinforcement note for field-level design.  
5. Sound bite: "The identity authority is the IdP; the application must not build its own universe of users."

## Related notes in this knowledge base

- Capability reinforcement: [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md)  
- Same track: [RBAC, ABAC and agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md), [OAuth2, JWT and service credentials](./13-oauth2-jwt-and-service-credentials.md), [IAM and least privilege](./12-iam-and-least-privilege.md)  
- Production: [VPC and air-gapped deployment](../04-production-system-design/08-vpc-and-air-gapped-deployment.md)

## Going deeper: failures and claims

### High-frequency failures
Clock skew, expired certificates, an ACS URL written for the wrong environment, attribute name mismatches, users not yet assigned to groups.

### Claim design
The minimum: a stable subject ID, email, groups/roles. Avoid stuffing sensitive HR attributes into a frontend-visible token.

### Logout
Test clearly how SP-initiated logout relates to the IdP session; AI admin-plane session timeouts should be short.

### Syncing with application roles
SCIM push vs. just-in-time mapping at login; delayed sync causes "already added to the group but still getting 403".

### Recap
SSO sits on the project's critical path; run it in parallel with model selection and do not leave it to the final week.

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

- Original synthesis: the essentials of enterprise SSO and SAML/OIDC when integrating AI products (this note).  
- This knowledge base: [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md).  
- Public OIDC/SAML specifications (for implementations, defer to the IdP documentation).  
- Reminder: clock skew and certificate rotation are high-frequency field failures — put them in the runbook.
