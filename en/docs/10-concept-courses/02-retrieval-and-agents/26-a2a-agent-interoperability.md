<!-- en-source: docs/10-概念课程/02-检索与Agent/26-A2A智能体互操作.md sha256:a97bda561979144f51091527d6fe653b7eb37bb46bcbb6a51ff6f0879812dd87 -->
# 26 · A2A agent interoperability (Agent-to-Agent)

## One-sentence intuition

**Let agents from different vendors and teams discover each other and delegate tasks like services do** — what interoperates is the protocol and the trust, not welding two chatbots together.

---

## Intuition

A2A (Agent-to-Agent) refers broadly to standardized collaboration between agents: discovering each other's capabilities, sending tasks, synchronizing state, and returning results. It differs from 'multi-agent orchestration inside a single application' — the latter usually lives in one process or one orchestrator; A2A emphasizes **crossing boundaries** (across teams, vendors, security domains).

What needs standardizing:

| Aspect | Problem |
|----|------|
| Capability description | What the other side can do; input/output schema |
| Task lifecycle | Submitted, in progress, needs a human, completed, failed |
| Identity and trust | Who is delegating, how to authenticate, how to audit |
| Data minimization | Send only the context needed to complete the task |
| Cancellation and timeout | Across organizations you cannot assume always-on |

```mermaid
flowchart LR
  A[Agent A sales assistant] -->|delegates| B[Agent B inventory expert]
  B -->|result/follow-up| A
  A --> U[User]
```

A2A does **not** dissolve permissions and HITL: when write operations are delegated across agents, the responsibility boundary has to be contractual — is it the user's authorization on A's side, or a second approval on B's side?

---

## Worked example

**Scenario**: a procurement agent sends a compliance agent the query 'can we order from supplier X?'

1. Discover the compliance agent's capability card (what checks it runs, which fields it needs)  
2. Send the minimal data packet: supplier id, category, country  
3. Compliance returns: `allow/deny + reason_code + policy_refs`  
4. The procurement side then decides whether to enter the order-placement HITL step  

**Anti-pattern**: dumping the full customer conversation transcript on an external agent; or chained delegation losing the audit trail (after A→B→C nobody can answer why the order was placed).

**Relationship to MCP**: MCP is about 'connecting a model application to tools/resources'; A2A is about 'agent-to-agent delegation'. They can coexist: each agent uses MCP internally to connect to tools, and A2A for external sessions.

---

## Trade-offs interviewers ask about

**Q: Do we still need A2A when multi-agent frameworks already exist?**  
A: If orchestration within one framework is enough, don't adopt it. Re-evaluate interoperability protocols once you hit cross-product, cross-vendor boundaries.

**Q: How do you secure it?**  
A: mTLS/OAuth, audience restriction, payload redaction, scoped delegation tokens, and a trace id across the whole chain.

**Q: Who is responsible when it fails?**  
A: Define it in advance: who owns timeouts, partial success, and human takeover, plus what the user sees in each case.

| Trade-off | Monolithic multi-agent | Cross-boundary A2A |
|------|--------------|----------|
| Fast to integrate | Yes | No |
| Organizational scaling | Weak | Strong |
| Attack surface | Smaller | Larger |

---

## How FDEs use this in the field

If the customer brings up 'ecosystem interoperability / a multi-agent marketplace', build the threat model and the responsibility matrix first, then talk protocol selection. In the POC, simulating A2A with two internal agents and getting the audit trail working end to end is worth more than hooking up a public demo.

Track how the public protocols evolve, but implement with an enterprise gateway at the center; avoid agents connecting point-to-point in the raw.

---

## Related notes in this knowledge base

- Same directory: `09-多Agent编排`, `14-MCP模型上下文协议`, `28-AG-UI协议`, `29-AP2智能体支付协议`  
- [Google ADK and multi-agent orchestration](../../03-ai-in-production/google-adk-and-multi-agent-orchestration.md)  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)

---

## Trust domains

Cross-organization A2A assumes no mutual trust by default. Use:

- Tokens with an explicit audience  
- Capability scope declarations (may answer compliance questions, may not place orders)  
- Data classification labels (PII fields must not be transmitted)  
- Bidirectional audit export  

## Product form

An 'agent marketplace' without review turns into shadow IT. Reuse the internal API launch process: tiering, SLA, owner, retirement policy.

---

## Exercises and self-check

After finishing this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to an FDE's daily work than just bookmarking the article.

---

## Quick recap

The core of this note compresses into three sentences, handy to pull out on the spot in interviews or customer conversations:

1. **The essence of the problem**: what failure is this topic meant to solve.  
2. **The default approach**: what enterprises usually do first in this scenario.  
3. **Escalation signals**: which metric or bad case triggers a heavier solution.  

Using the tables and examples above, rewrite these three sentences in the language of your customer's industry; if you can't, the concept hasn't been internalized yet — go back to the worked example section and redo the role-play.

## Implementation checklist

- Are owners and the data/tool boundaries written down clearly  
- Is there a regression-capable eval or assertion  
- Are the trade-offs among latency, cost, and permissions explicit  
- Is there failure degradation and auditing  
- Is the terminology consistent with neighboring notes in this knowledge base  

Finish the checklist before moving on to the next concept, so you don't end up having 'read every note, yet failing to speak when it matters in the field'.

---

## References and sources

- Original synthesis: an enterprise problem framing for A2A and the division of labor with MCP (this note)  
- Public industry specifications/announcements on agent interoperability (follow the official texts)  
- This knowledge base's note on multi-agent orchestration
