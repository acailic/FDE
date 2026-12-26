<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/5.过度自主权限.md sha256:8d678994939484fca5e232f897f103e10e10606216a6ed8d697731df426ec664 -->
# Excessive autonomous permissions (translation of the original, strictly matching the original content)
## Title
In AI agent systems, what does **excessive agency** mean? What controls can limit it?

> OWASP LLM06 marks the point where AI security stopped being a novelty and became a **least-privilege** problem — which is exactly why interviewers like to probe it. The control list is not long; knowing which control to reach for first is the heart of what is being tested.

---
### TL;DR
Excessive agency means an agent can take actions beyond what its task requires. It comes in three types: excessive functionality, excessive permissions, and excessive autonomy. The governing principle is least privilege: minimize tools per task, have the agent act as the end user with short-lived, narrowly scoped credentials (rather than an all-powerful service account), enforce autonomy gates at the tool layer, contain the blast radius, and audit every tool call completely.

### How to approach it
Define it in one sentence, split it into the three types (excessive functionality, excessive permissions, excessive autonomy), then put the weight on the controls — with special weight on the credential model. The interviewer is checking whether you can map this onto least privilege — a governance idea security teams already speak fluently — instead of treating agents as an unfathomable black box.

### A strong answer
Excessive agency means an LLM-driven system can take actions beyond what the task requires — actions that cross the safety boundary when the system is manipulated, or simply makes a mistake. OWASP splits it into three types, and the split is genuinely useful:
- **Excessive functionality**: the agent has tools it does not need. For example, a summarization tool that can also send email;
- **Excessive permissions**: the tools are needed, but the scope is too broad. For example, a ticket-reading tool carrying an admin token that can also delete tickets;
- **Excessive autonomy**: no human review gate on high-consequence actions. For example, the agent completes a refund outright instead of only drafting one.

### Controls (in implementation order)
1. **Minimize tools per task**: the agent gets exactly the tools the current workflow explicitly enumerates — not an MCP server exposing the organization's entire API surface. Every extra tool widens the attack surface; the “we might need it later” habit is exactly how the summarization tool ends up with permission to send email.
2. **Credential identity and scoping (the one I lead with in customer conversations)**: the agent acts as the end user, under the user's permissions, using short-lived, narrowly scoped tokens (OAuth on behalf of the user, not a service account). This is the highest-value control: the worst case is limited to what that user could do anyway — a bounded, auditable risk a CISO can accept. A shared, broadly privileged service account is a design that security reviews will veto outright.
3. **Autonomy gates**: tier the actions: reversible/internal actions (run automatically: retrieval, drafting, reading); irreversible/external actions (human confirmation: sending, paying, deleting, deploying to production). The gate must be **enforced at the tool layer**, not written into the prompt; a prompt line like “always ask before sending” is advice, not a security control.
4. **Blast-radius limits**: rate limits per agent and per tool (an agent should never send 500 emails in a minute), amount caps, code-execution tools run inside a sandbox; and **audit every tool call completely**, with its arguments, so any security incident can be reconstructed.

> “Audit logs” only meet the bar if you are explicit about what fields each record carries and what questions it must answer. A tool-call record usable for incident reconstruction contains:
> a timestamp, the agent run ID (so all calls under one task can be chained together), the end user the agent acted for, the tool name and its arguments (if arguments contain PII, store a hash plus a redacted copy), the credential scope used for this call, the gate decision (automatic / human-approved, and the approver), and a reference to the triggering context — the message or document the model was processing when it decided to call the tool.
> That last field is the one teams most often forget, and it is the key to incident response: when a CRM mass-update incident happens, we need to know not only **what the agent did** (tool-call records answer that in minutes) but **what made it do it**; the context reference traces back to that poisoned email instead of leaving us staring at a black box.
> An agent platform whose logs can answer both questions turns a frightening security incident into a routine event; grasping this matters more than reciting any single control.

### The three risk types map cleanly onto the controls:
```mermaid
flowchart TD
    A[Excessive agency] --> B[Excessive functionality]
    A --> C[Excessive permissions]
    A --> D[Excessive autonomy]

    B --> B1[Control: minimize tools per task]
    C --> C1[Control: end-user scoped, short-lived creds]
    D --> D1[Control: autonomy gate in the tool layer]

    B1 --> E[Tool-call audit log]
    C1 --> E
    D1 --> E
```

### Follow-up questions interviewers commonly ask
- **“Human-in-the-loop damages product value — automation is the whole point. What do you do?”**
  Tier it: run automatically below a low-impact threshold (say, refunds under \$50, internal-only actions); anything above the threshold requires confirmation. Loosen the threshold once the error rate stays consistently low. Approval fatigue is real, so we gate only the 5% of actions that carry 95% of the risk.
- **“Where does the permission check live?”**
  At the tool/API layer, checked with the user's real credentials. The LLM can never be the enforcement point; it can only be the requester.
- **“Give me a real excessive-agency incident.”**
  Indirect injection: an inbound email tricks a support agent holding CRM write access into mass-editing customer records; or an agent holding a repository token opens a PR and uses the CI pipeline to exfiltrate secrets. In both cases the root cause is a failed permission-scope design, not the model itself.

### Common mistakes
1. Prompt-only mitigation: telling the agent to “be careful.” This risk category exists precisely because prompt instructions are not a security control.
2. Designing one all-powerful service account to keep things simple. It is the most common design in the wild, and the one most quickly eliminated in interviews and customer security reviews.
3. Making human-in-the-loop a binary on/off switch instead of tiered controls — a sign you have never weighed the user-experience trade-off with a product owner.
4. Leaving out audit logs. The interviewer keeps a follow-up in reserve: “how would you know this happened?” Only an answer where tool-call auditing was in the plan from the start holds up.

> The reason this risk category exists at all: prompt instructions are not controls; a prompt-only approach (telling the agent to be careful) breaks at the first push. The enforcement point must sit at the tool layer, using the user's real credentials — never the model. Prepare for the product-level pushback: human review breaks the value of automation, and the strong answer is tiering by impact, not a binary approval switch. Also have the audit story ready, because “how would you discover the incident” is the question the interviewer has hidden in their pocket — tool-call auditing needs to be in the plan from the start.

---
### From the comment section

Tiered controls are the right idea, but thresholds erode over time: launch with a \$50 automatic-refund cap, and once an attacker discovers they can chain many sub-threshold actions, the cap stops meaning anything. **Cumulative caps per actor and per time window** matter as much as per-action caps, or the attacker walks around the gate with many small calls instead of breaking through with one big one.

---
### Terminology cross-reference (for easy comparison)
- excessive agency: the standard OWASP LLM06 term in AI agent security
- least-privilege: least privilege
- excessive functionality: excessive functionality
- excessive permissions: excessive permissions
- excessive autonomy: excessive autonomy
- autonomy gate: autonomy gate
- blast-radius: blast radius (security term for the scope of an incident's impact)
- short-lived credentials: short-lived credentials
- service account: service account
- human-in-the-loop: human in the loop / human-in-the-loop
- indirect injection: indirect injection
- PII: personally identifiable information
- MCP server: MCP server (Model Context Protocol)
- materiality tiering: tiering by impact
