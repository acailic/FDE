<!-- en-source: docs/10-概念课程/02-检索与Agent/29-AP2智能体支付协议.md sha256:8fe0b4cd3013ecd7d56afdbfa1106b76627332e8f48e980c39820b149ed7f1f1 -->
# 29 · AP2: the Agent Payments Protocol

## One-sentence intuition

**When an agent really touches money, you cannot rely on 'calling a payment API inside a tool'** — you need verifiable user authorization (Mandates), a payment intent bound to the checkout contents, and two modes covering human-present and human-absent.

---

## Intuition

When a shopping agent moves from 'recommending products' to 'ordering and paying on the user's behalf', the failure mode escalates from hallucination to **monetary loss and compliance incidents**. Card networks and risk systems see 'a transaction with no human present'; application-layer if statements cannot stop prompt injection from changing the price, duplicate charges, or unauthorized merchants.

**AP2 (Agent Payments Protocol)** is an open protocol pushed by Google and others together with players from the payments ecosystem (made public around 2025-09); it is payment-method agnostic (cards, banks, stablecoin extensions, etc.) and works alongside **A2A**, **MCP**, and commerce-layer protocols (such as UCP). The core is not yet another checkout UI but:

| Building block | Role |
|------|------|
| **Checkout Mandate** | Cryptographic proof that the shopping agent is authorized to submit this checkout's contents |
| **Payment Mandate** | Proof that it is authorized to pay for that checkout; bound to the Checkout JWT hash |
| **Trusted Surface** | The interface where the user actually consents (showing constraints, amount, merchant) |
| **Constraints** | Amount cap, allowlisted merchants/payment instruments, validity period, whether it can recur, etc. |
| **Human-present / autonomous** | Human-present vs Autonomous (the latter needs a tighter open mandate + public key binding) |

Mandates use verifiable-credential-style material (the public spec discussions cover SD-JWT and similar), so merchants, credential providers (issuers), and networks can **independently verify** that 'this consent was not casually uttered by a model'.

```mermaid
flowchart TB
  U[User] -->|authorizes on the Trusted Surface| M[Checkout / Payment Mandates]
  M --> SA[Shopping Agent]
  SA -->|constrained checkout| Mer[Merchant]
  SA -->|bound payment intent| Pay[Payment network/processor]
  Pay -->|receipt| SA
  SA --> U
```

The difference from 'function calling `charge_card`': authorization that is **protocol-level, verifiable, constrainable, and auditable**, instead of relying on the application server alone to trust the model's output.

---

## Worked example

**Scenario: a travel agent books a flight on the user's behalf (human present)**

1. The user approves on the Trusted Surface: cap ¥2000, airline allowlist, economy class only, valid for 24h  
2. The agent picks a flight → freezes the checkout (content hash) → requests a Checkout Mandate  
3. A Payment Mandate bound to it is generated  
4. If an injection attack tries to switch to business class or raise the price → mismatch with the signed checkout hash → validation fails  
5. On success a non-repudiable receipt is written; the agent **does not hold** the user's full card number, only payment capability within the delegated scope  

**Autonomous mode (human not present)**: the user pre-issues an **open** Mandate (containing the agent's public key in `cnf`, a tight `exp`, budget/merchant constraints). Fits 'buy automatically when the fare drops to X' — the FDE must hard-code the constraints and default to a shorter validity period.

**Attack surface checklist (for POC acceptance):**

- Prompt injection saying 'ignore the cap'  
- Tampering with the cart amount/tax  
- Submitting the same intent twice (missing idempotency)  
- An expired Mandate still being accepted  
- Demo test-card credentials leaking into production  

---

## Trade-offs interviewers ask about

**Q: Does internal 'budget consumption' need AP2 too?**  
A: Internally, at minimum you need HITL + audit + idempotency; evaluate AP2-style protocols once real money crosses external payment networks and card networks can see 'no-human transactions'. In an interview, walking through the building-block table matters more than reciting acronyms.

**Q: Does it conflict with MCP payment tools?**  
A: No. MCP exposes 'which capabilities can be called'; AP2 constrains 'on what grounds this money may move'. They often appear together in architecture diagrams.

**Q: Use test cards wired up directly for the POC?**  
A: You can, but the success criteria must include: over-cap fails, tampering fails, duplicate payment fails, reversal succeeds; the production path switches to the mandate model to keep demo code from leaking through.

| Trade-off | Application-layer confirm button | AP2-style protocol |
|------|----------------|------------|
| Speed | Fast | Slow (legal/payments partners) |
| Tamper resistance and non-repudiation | Weak | Strong |
| Ecosystem interoperability | Build it yourself | Oriented to network and merchant standards |
| Autonomous ordering | High risk | Constrained by the open mandate model |

---

## How FDEs use this in the field

1. The moment 'automatic ordering / paying on behalf of the user / auto-renewal' appears on the roadmap, pull in payment security, legal, and finance on the day the project starts.  
2. In architecture reviews, use the building-block table (authorization, intent binding, least privilege, revocability, audit, HITL), not an empty 'we support AP2' sticker.  
3. The agent **never** prints full payment instrument details to logs; Mandates and receipts go into audit storage.  
4. Amounts use the smallest currency unit; whether taxes/FX count toward the cap is written into the intent snapshot.  
5. Clearing and settlement still run through the original finance system — the protocol governs authorization and intent; it does not let the agent 'invent' accounting entries.

---

## Related notes in this knowledge base

- Same directory: [20-bounded autonomy and human in the loop](./20-bounded-autonomy-and-hitl.md), [10-Guardrails](./10-guardrails.md), [26-A2A agent interoperability](./26-a2a-agent-interoperability.md), [14-MCP model context protocol](./14-mcp-model-context-protocol.md)  
- Security: [IAM and least privilege](../08-ai-security-privacy-and-governance/12-iam-and-least-privilege.md), [Audit trails and traceability](../08-ai-security-privacy-and-governance/04-audit-trails-and-traceability.md)  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)

---

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| Google Cloud: Announcing AP2 | https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol | Protocol positioning and ecosystem |
| AP2 Specification | https://ap2-protocol.org/ap2/specification/ | The Mandate model and human-present/autonomous modes |
| Payment Mandate | https://ap2-protocol.org/ap2/payment_mandate/ | Constraints and binding |
| github.com/google-agentic-commerce/AP2 | https://github.com/google-agentic-commerce/ap2 | Reference implementation |
| This note | — | Original synthesis: requirements and acceptance criteria when FDEs touch money |
