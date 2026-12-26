<!-- en-source: docs/10-概念课程/02-检索与Agent/20-有界自主与人在回路.md sha256:f77ac30b0b29693543176519ef7ba4ac5c57864b22d382fcc806116c6676d8a3 -->
# 20 · Bounded autonomy / HITL

## One-sentence intuition

**Autonomy is not free-range; it is "running inside a fence"** — who may act automatically and who must have a human nod is written down in advance.

---

## Intuition

Bounded autonomy holds that an agent decides only within explicit capability, data, action, and budget boundaries. Human-in-the-loop (HITL) is the enforced gate on those boundaries: high-risk actions require human approval, intervention, or after-the-fact audit.

| HITL mode | Behavior | When to use |
|-----------|----------|-------------|
| Shadow | Suggests only, never executes | Cold start |
| Confirm | Shows the plan; executes after human approval | Default for high risk |
| Intervene | The human fills critical slots | Missing info / high compliance |
| After-the-fact audit | Runs first, spot-checked later | Only low-risk, high-confidence |

```mermaid
flowchart LR
  Intent[intent] --> Risk{risk tiering}
  Risk -->|L0/L1| Auto[automatic/spot check]
  Risk -->|L2/L3| HITL[human confirmation]
  HITL --> Exec[execute]
  Auto --> Exec
  Exec --> Audit[audit]
```

The boundary checklist includes at least: a tool whitelist, data scope, max steps/cost, time boxes, rollbackability, and an escalation path. "Autonomy" without an escalation path is fake autonomy.

---

## Worked example

**Scenario**: a procurement assistant requests a payment.

- The model may generate payment-request drafts automatically (L1)  
- Amount < 5,000 and the vendor is on the whitelist: single approval  
- Amount ≥ 5,000: dual approval  
- Any change to the vendor's bank account: mandatory human step + freeze automation  

**SLA design**: HITL wait timeout (say 4h) → reminder → escalate to the manager → task closed as expired; never silently auto-approve.

**Metrics**: auto-approval rate, average wait, rejection rate, number of out-of-bounds interceptions. A rising autonomy rate must be premised on zero out-of-bounds actions.

---

## Trade-offs interviewers ask about

**Q: Does HITL negate the value of AI?**  
A: No. It puts AI on "accelerating drafting and retrieval" and humans on "accountable actions". That is a narrative you can sell to risk and compliance.

**Q: How do you keep humans from becoming a rubber stamp?**  
A: Show risk points and evidence in the interface; sample-check approval quality; highlight changes to critical fields.

**Q: Where are boundaries written?**  
A: In a policy engine / config center, not buried deep in prompts.

| Trade-off | High autonomy | High HITL |
|-----------|---------------|-----------|
| Speed | Fast | Slow |
| Risk | High | Low |
| Compliance friendliness | Poor | Good |

---

## How FDEs use this in the field

In discovery interviews ask directly: "which three actions, if they go wrong, would put you on the news?" Those three default to HITL. Write the tiering table into scope and POC acceptance.

Demo one happy path that runs "up to the confirmation screen", then a "reject approval" path, showing that the system stops.

---

## Related notes in this knowledge base

- Same directory: `07-AI-Agent与工具使用`, `10-Guardrails护栏`, `15-Agent-vs-工作流-vs-单次调用`, `17-Agent轨迹评测`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interview: `19.反对使用智能体理由.md`

---

## Product copy examples

- Shadow: `Suggestion below (not executed)`  
- Confirm: `About to execute: refund ￥120 to the original payment method. Approve / Reject`  
- Intervene: `Please choose the receiving warehouse; the system cannot infer it from the ticket`  

Clear copy reduces rubber-stamping: people need to know what they are taking responsibility for.

## Metrics dashboard

Autonomy rate, HITL wait P50/P95, rejection rate, out-of-bounds interceptions, number of issues found by after-the-fact audits. A week-over-week spike in autonomy rate is a warning that "approvals are being skipped".

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you do not build this capability, what is the failure mode?  
2. What components does a minimal viable implementation need?  
3. Which three metrics gate the go-live?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to FDE daily life than just bookmarking the article.

---

## Quick-reference summary

The core of this note compresses into three sentences, ready to call up on the spot in interviews or customer conversations:

1. **The problem**: what failure does this topic address.  
2. **The default play**: what enterprise scenarios usually do first.  
3. **The escalation signal**: which metric or bad case triggers a heavier solution.  

Using the tables and examples above, rewrite these three sentences in your customer's industry language; if you cannot, the concept has not been internalized yet — go back to the "Worked example" section and redo the role-play.

## Implementation checklist

- Is the owner and the data/tool boundary written down  
- Is there a regression-capable eval or assertion  
- Are the trade-offs on latency, cost, and permissions explicit  
- Is there failure degradation and auditing  
- Is the terminology consistent with adjacent notes in this knowledge base  

Finish the checklist before moving on to the next concept — avoid "having read every note, then freezing the moment you open your mouth in the field".

---

## References and sources

- Original synthesis: a catalog of bounded-autonomy and HITL modes (this note)  
- The tool-tiering and human-in-the-loop chapters of this knowledge base  
- General industry practice in automation governance (analogy)
