<!-- en-source: docs/09-面试题/2.RAG和Agent系统/17.MCP暴露给模型.md sha256:a4c6fd71aab236afac270d132df81cc78aa8f300560e6c5e8372e3d0bc75d2fb -->
# The customer wants to expose internal APIs to the model via MCP. Security design: authentication, least privilege, versioning.

This is an Anthropic-style interview question. The hidden scoring points: tools are a curated product interface, not a proxy for the OpenAPI spec; and the auth model plus the “confused deputy” trap are where most candidates stumble.


## 16 The customer wants to expose internal APIs to the model via MCP. Security design: authentication, least privilege, versioning.


> TL;DR: expose a small, task-oriented tool set; enforce the requesting principal's permissions at the server and in the backend. Verify credential audiences, use supported downstream delegation where needed; test access denials, schema changes, and ambiguous write outcomes before launch.

---

## How to approach it
An auto-generated catalog of endpoints does not decide which customer tasks the model should perform. Before exposing an endpoint, assess its context cost, its overlap with alternatives, and what it may access. Backend permissions can restrict endpoints, but tool descriptions still have to state the permitted use cases. First map the actual workflows: what task does the agent perform, on whose behalf, with which allowed effects?
Expose the smallest task-oriented tool set that covers the work. Five to fifteen is a reference starting range used for evaluation, not a protocol limit and not a universal optimum.

## A strong answer
```mermaid
flowchart LR
    A[Agent client] --> B[MCP server, versioned]
    B --> C[Auth gateway: OBO, tokens, least privilege]
    C --> D[Read tools]
    C --> E[Write tools: confirmation + caps]
    D & E --> F[Internal APIs]
    F --> G[Scoped audit events: principal, action, result]
```

Consider an example context cost: every request ships all 200 schema definitions at an average of 300 tokens each. That is 60000 tokens spent on definitions before the user's request or any retrieved evidence. Split into twelve equal-sized schemas, it is only 3600 tokens. Before you book these estimates as cost, measure how your actual host serializes, caches, and discovers tools. A host can expose only a subset of tools, and caching changes the overhead without necessarily shrinking the context footprint. This arithmetic gives one possible input cost, not a universal tool-count threshold or a measured selection accuracy. Test task completion, wrong-tool selection, and denied operations on representative requests.

The diagram shows one delegated-user deployment. Other compliant designs can use a service principal with an explicit application-level resource policy. The core requirement is authenticated, scope-limited operations; neither MCP itself nor an OAuth token guarantees that.

**Tool design**. Curate task-level tools: not `GET /orders`, `GET /orders/{id}/items`, `GET /shipments`, but `lookup_order(order_id)`, returning status, line items, and a shipping summary. One tool, composed server-side, returning only what the task needs (not 4KB of raw JSON, but a token-efficient summary with drill-down IDs). Tool descriptions are the API documentation the model reads: when to use, when not to use, parameter formats, and error semantics. Return actionable structured errors (for example "date must be ISO-8601 format"), because the model retries off them.

**Authentication** is the part that separates candidates. Authenticate inbound requests, verify the token's audience and required claims, and bind the resulting principal to the tool operations and resources it is allowed to touch. Then decide how the backend authenticates and enforces the same scopes. For delegated user access, use a supported token exchange or on-behalf-of flow; not every deployment needs that flow. Unattended workloads need their own explicitly authorized service scopes. When delegation fails, never substitute admin credentials.

The MCP security specification forbids receiving and forwarding tokens without proper audience validation. Preserve principal identity by design instead of forwarding an arbitrary bearer token to other services. Test that operator A cannot reach operator B's data through direct IDs, search, cached results, or a tool that calls another API internally. Shared credentials must be governed so the server cannot become a confused deputy.

**Least privilege and blast-radius control**. Read-only by default; split writes into separate tools with confirmation-step semantics (preview first, then confirm) and per-tool caps (refunds up to $X, per-user/per-session rate limits). Scope tools by use case: an agent-facing MCP server does not mount finance tools. Record audit events with appropriately narrow scopes — principal, action, authorized resource reference, and result; never write secrets or unnecessary sensitive parameters into logs. A result hash alone cannot show whether an operation took effect. Also treat tool outputs that originate in external content as untrusted input (retrieved data can carry prompt injection back in, so sanitize and flag it; write permissions must be governed by code, not by prompts).

**Versioning and lifecycle**. A tool schema is a contract: adding optional fields can stay structurally compatible, but adding a default, changing a description, or changing output meaning still changes behavior. Renames and removals need a migration plan for existing clients. Version the server and set overlapping transition windows to mark deprecations. Run contract evals: a golden set of task tests against the tool interface in CI, so “did a schema change break agent behavior” is a test result rather than a customer-reported incident. Monitor per tool: call frequency, error rates, retry loops (repeated failing calls may point to a description, schema, context, or model problem worth tracing).

### Questions interviewers ask next
“How many tools is too many?” (No universal fixed threshold. Measure selection accuracy and task success on your actual host and model; partition by task or use tool discovery if that improves the measured metrics.)
“Prompt injection through tool results?” (Treat all retrieved content as data; least privilege bounds the damage; never let untrusted content trigger a write tool without human confirmation.)
“Why MCP instead of custom function calling?” (Standardization of client and server, reusable across hosts: write once and plug into Claude, an IDE, or an internal app. That is the core value.)

Walk through a real failure case. This mock scenario: an operator may read only account A. `lookup_order` accepts an account field, but the backend credential can read both A and B. Requesting orders for account B returns valid JSON with the correct records. The tool technically succeeds while the authorization check fails. Derive the allowed account scope from the authenticated identity and reject requests for B before returning protected data; also verify that a cache entry created by an authorized user of account B cannot be reused by account A.

Now vary the write-tool scenario: the client times out after sending an update request. An empty response does not mean the operation did not happen. Keep the operation ID and check the result on the backend; retry only under the documented idempotency contract. One confirmation click represents approval of one specific operation; the persisted server-side result represents whether the operation was accepted. Keep the two records separate.

## Common mistakes
Auto-generating tools straight from the OpenAPI spec and calling it done. Using an all-powerful service account. No deprecation plan, so schemas change silently and production agents break. No evaluation at the tool layer at all, even though tool-call success rate is the most diagnostic metric an agent platform has.

## Key takeaways
- Design task-oriented tool interfaces, and measure the real context cost and selection cost.
- Authenticate the principal and enforce its scopes at the tool server and in the backend.
- Read-only by default; writes need confirmation mechanics and per-tool caps.
- Version schemas and behavior; test compatibility and access denial in CI with contract evals.

The confused-deputy problem is central to this design, and one corollary is worth spelling out: **OBO (on-behalf-of) token exchange only protects you when the downstream API actually enforces the user's authorization**.

Many internal APIs are designed assuming the caller has already done authz, so they trust any authenticated service. In that case OBO buys you nothing — you add extra steps and still ship the confused-deputy vulnerability.

Always audit whether the backend re-checks permissions; never assume it does.
