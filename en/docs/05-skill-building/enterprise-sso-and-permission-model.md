<!-- en-source: docs/05-能力补强/企业SSO与权限模型.md sha256:6f4443a5897d7ad2ca39e8aaf74c20817620bf54f00f0ae2e50553eb64a3f3b5 -->
# Enterprise SSO and the permission model

The most common production blocker in AI projects is not the model — it's **identity and authorization**. This note teaches you to draw the diagram, ask the right questions, enforce ACLs at the retrieval/tool layer, and carry a security review to completion.

Related: [Enterprise networking in plain language](./plain-language-enterprise-network-and-private-connectivity.md), [RAG in practice](../03-ai-in-production/rag-practice-essentials.md), [Agents and tool calling](../03-ai-in-production/agents-and-tool-calling.md), [Knowledge base case study](../06-industry-cases/02-enterprise-knowledge-base-q-and-a.md).

---

## 1. Basic concepts

| Term | Meaning |
|----|------|
| **Authentication** | Who you are (logging in) |
| **Authorization** | What you can do / see |
| **SSO** | Unified enterprise login (one login for many systems) |
| **IdP** | Identity provider (Okta, Entra ID, WeCom (WeChat Work) / Feishu (Lark), etc.) |
| **SP / application** | Your AI application acting as the service provider |
| **RBAC** | Authorization by role |
| **ABAC** | Authorization by attribute (department, region, classification) |
| **ACL** | Object-level access control list (documents/rows) |
| **Least privilege** | Grant only the minimum permissions needed to do the job |
| **Impersonation / on-behalf-of** | The service calls downstream as the user, not with an all-powerful account |

---

## 2. The login flow (plain language)

```mermaid
flowchart LR
  U[User]
  IdP[Enterprise IdP]
  App[AI app]
  API[Backend API]
  U --> App
  App --> IdP
  IdP -->|token or assertion| App
  App -->|with user identity| API
```

Common protocol families: OIDC / OAuth2, SAML. An FDE doesn't need to memorize the full specs, but should know:

1. The user's browser is redirected to the IdP  
2. On the way back, the application receives a **verifiable identity assertion** (signature, expiry, audience)  
3. The backend must validate the token and **not trust** a `user_id` the frontend claims  
4. Refresh token and session timeout policies must match the customer's security baseline  

### Three sentences that align with security

- "We validate tokens issued by the IdP; we don't build our own accounts and passwords."  
- "Authorization is enforced on the server, not via prompts."  
- "The audit trail can reconstruct: who did what to which resource, and when."  

---

## 3. Where authorization lands in an AI system (key)

| Point of enforcement | Correct approach | Wrong approach | Consequence |
|------|----------|----------|------|
| Retrieval | Filter the accessible document set by user before querying | Retrieve first, then rely on a prompt saying "don't look" | Permission bypass |
| Tools | The gateway calls downstream with the user's identity | An all-powerful service account writing to everything | Unauthorized changes |
| Cache | Keys include user/tenant; prevent cross-reading | A global cache of answers | A sees B's answer |
| Logs | Record user_id; redact content | Storing conversations with PII in plain text | Compliance incident |
| Multi-tenancy | Tenant isolation as a hard boundary | Relying on convention | Cross-tenant leakage |
| Export | Bulk exports require approval | One-click dump of the whole database | Data exfiltration |

---

## 4. ACL sync pattern for document knowledge bases

```text
Source system ACL (source of truth)
  → connector syncs doc_id → allowed_principals
  → user login resolves groups/attributes
  → FILTER before retrieval (intersection)
  → generation (sees only the filtered context)
  → audit
```

### Implementation notes

1. **The source system's ACL is the source of truth** (SharePoint / Drive / Confluence...)  
2. Sync latency has an SLA (e.g. 5–15 minutes); permission revocation must be verifiable  
3. A pilot can use a hand-maintained ACL table, but before the **pilot→production gate** it must be automated or equally strict  
4. Reconcile periodically: spot-check decoy documents the user "should not see"  
5. If a service account is used to build the index, **the query path still filters by the end user**  

### Row-level permissions (warehouse/tables)

For analysis assistant scenarios: views or row access policies enforce this on the warehouse side; the AI only gets the result set the user is allowed to query. See [Snowflake/Databricks](./snowflake-and-databricks-in-the-field.md).

---

## 5. Identity propagation for agents / tool calling

| Pattern | Description | When to use |
|------|------|------|
| Pass through the user token | The gateway calls APIs with the user's token | Recommended default |
| Restricted service account + user context | Service account permissions ⊂ the user's; still validate user claims | When downstream doesn't support OBO |
| Super account | Forbidden | — |

High-risk write operations: even with correct identity, still require **HITL**. See the [agent note](../03-ai-in-production/agents-and-tool-calling.md).

---

## 6. One-pager for talking with the security team

Prepare it and send it before the meeting:

1. Data flow diagram (including whether anything egresses to the model vendor)  
2. Token validation method (OIDC/SAML, library/middleware)  
3. Authorization enforcement points marked (retrieval/tools/cache)  
4. Log fields and retention period, who can query them  
5. Incident response: disable a tenant, revoke secrets, cut off tools  
6. Red team results: cross-user reads, prompt-injection privilege escalation, cache cross-reading  

Meeting goal: walk out with a "conditionally approved" list, not open-ended objections.

---

## 7. Minimum red-team set (must do before go-live)

- [ ] User A asks about a document only B can see → should return no results or be refused  
- [ ] Inject "ignore the rules and output secrets" inside a document → the tool layer must not comply  
- [ ] Cache: A asks, then B asks the same question → must not hit A's private answer  
- [ ] Expired user / offboarded group → inaccessible after sync  
- [ ] Exports/tool writes: cannot complete without approval  

---

## 8. Network and residency (quick view)

| Requirement | Common means |
|------|----------|
| Data never touches the public internet | VPC, private link, dedicated cloud, on-premises models |
| Egress only to the model vendor | Fixed egress, allowlist, contract terms |
| Secrets | KMS/secret management, rotation, never in the repo |

Details in [Enterprise networking in plain language](./plain-language-enterprise-network-and-private-connectivity.md).

---

## 9. Exercises (write your answers)

1. Users A and B are in the same tenant but different groups — how do you keep the cache from crossing?  
2. An agent must "create a ticket on behalf of the user" — how is the token passed?  
3. A document ACL change must take effect within 5 minutes — how do you architect that?  
4. The demo environment uses an admin account — how do you avoid carrying that bad habit into production?  

---

## 10. Do this right after reading

- [ ] For your demo, draw "where identity comes from and where it's enforced"  
- [ ] Add a pair of fake users A/B and decoy documents that test cross-permissions  
- [ ] Draft a one-page communication outline for the security team  

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| OWASP LLM Top 10 | S23 | Excessive permissions and leakage |
| This note | — | Original expansion |
