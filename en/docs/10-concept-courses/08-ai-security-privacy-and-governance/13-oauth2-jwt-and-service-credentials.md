<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/13-OAuth2-JWT与服务凭证.md sha256:74708b146e3ad841d9b6827560f3927853c3a2247b683a627ad144bd1a4d6614 -->
# OAuth2, JWT, and service credentials

One-line intuition: OAuth2 governs "delegated authorization"; OIDC adds "who is signing in" on top of it; JWT is the common token format; service credentials are machine-to-machine trust — don't blur them together.

## Intuition

**OAuth 2.0**: an authorization framework. After the resource owner consents, the client gets an **Access Token** to call protected APIs. Common grants: authorization code (+PKCE), client credentials, device code, and others.

**OIDC**: adds an **ID Token** on top of OAuth2 to express user authentication. Modern enterprise SSO mostly uses OIDC.

**JWT (JSON Web Token)**: a signed (optionally encrypted) bundle of claims, often used as the ID/Access Token. Note: a JWT is self-contained, so **revocation needs extra mechanisms** (short TTL, blacklists, version numbers).

**Service credentials**: `client_id/secret`, cloud IAM roles, mTLS certificates, workload identities. Used for Agent↔tool and backend↔model gateway trust.

```mermaid
flowchart LR
  User[User] -->|OIDC sign-in| App
  App -->|user access token| API
  App -->|client credentials| Tool[Tool service]
  Tool --> Data[data plane]
```

Anti-patterns: storing user passwords in the Agent long-term; stuffing secrets into prompts; using one client secret against every environment.

## Worked example (numbers / scenarios)

**Scenario A: an Agent calls an internal enterprise API**

The user signs in and gets a delegated token (or a token exchange); the Agent backend calls the API with **its own** service identity and passes user-context claims. The API verifies two layers: the calling service + the user's permissions.

**Scenario B: a JWT so big it bloats the header**

Stuffing the permission tree into the JWT made the header 20KB. Switch to a thin token + a server-side policy lookup.

**Scenario C: a leaked client secret**

A secret turned up in Git history. Rotate immediately, invalidate the old credential, pull the audit log. Move to a secrets manager and scanning gates.

| Credential | TTL rule of thumb | Storage |
|------|------------|------|
| Access Token | minutes to hours | memory / secure storage |
| Refresh | longer | HttpOnly / server |
| Client Secret | rotatable | secrets manager |
| Cloud role | temporary STS | no long-lived keys |

## Trade-offs interviewers ask about

1. **JWT vs. an opaque token?**  
   - JWTs save the lookup; revocation and size are the cost. Common where a gateway validates heavily.  

2. **Will client credentials get abused?**  
   - Yes; least scope, network restrictions, mTLS, rotation.  

3. **Hand the Access Token to a front-end Agent.js?**  
   - Public clients are high risk; prefer the BFF pattern and keep secrets on the server.  

4. **Difference from an API key?**  
   - API keys are simple but coarse; OAuth scopes and delegation are clearer. Legacy systems may run both side by side.  

## How FDEs use this in the field

1. Keep the three diagrams distinct: user sign-in, user delegation, service-to-service.  
2. Every secret goes into the secrets manager; scan the repositories.  
3. The model gateway uses short-lived service credentials, not personal keys.  
4. Record `client_id`, scopes, and the user subject in the audit log.  
5. Talking point: "A token is a photocopy of power — photocopies must be revocable."

## Related notes in this knowledge base

- Same track: [09-Enterprise SSO: SAML and OIDC](./09-enterprise-sso-saml-oidc.md), [12-IAM and least privilege](./12-iam-and-least-privilege.md), [15-Secrets management](./15-secrets-management.md), [10-RBAC-ABAC and Agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md)  
- Capability: [Enterprise SSO and the permission model](../../05-skill-building/enterprise-sso-and-permission-model.md)  
- Production: [04-Production system design/12-REST API design for integrations](../04-production-system-design/12-rest-api-design-for-integrations.md)

## Going deeper: scopes, audiences, and rotation

### audience / scope
Bind the token audience to the specific API; scope granularity is `tool:refund`, not `admin`.

### Refresh and revocation
A user leaves: invalidate the IdP session, invalidate the refresh token, and let the gateway blacklist plus short TTL mop up the remainder.

### mTLS
Between highly sensitive services you can layer on mutual-authentication certificates to reduce replay of a stolen bearer token.

### Environment isolation
Different clients for dev/staging/prod; prevents dev from calling production.

### Recap
Keep the three chains distinct — sign-in, delegation, service credentials; every chain has a TTL and a rotation playbook.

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

- Original synthesis: the boundaries of OAuth2/OIDC/JWT/service credentials in AI integrations (this note).  
- Public OAuth 2.0 / OIDC specifications.  
- The SSO and Secrets notes in this knowledge base.  
- Reminder: copy-pasting "JWT is the most secure" is wrong; security lives in the full chain of issuance, storage, TTL, and verification.
