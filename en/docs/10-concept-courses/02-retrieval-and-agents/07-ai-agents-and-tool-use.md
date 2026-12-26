<!-- en-source: docs/10-概念课程/02-检索与Agent/07-AI-Agent与工具使用.md sha256:3e6a677136dc3c21ec7148cad904049825ebabec652d4dc6075ba5f20f32eaeb -->
# 07 · AI agents and tool use

## One-line intuition

**The model doesn't just talk — it acts, within boundaries** — it reads and writes systems through tools, but its autonomy must be bounded.

---

## Intuition

In engineering, an agent usually means **an LLM + memory/state + tools + loop control** — something that can break a goal into multiple steps, observe the results, and continue. The difference from a single completion is not the model brand but **whether it is multi-step and whether it touches external side effects**.

Three shapes you must keep straight (a frequent interview topic):

| Shape | Who decides the steps | Side effects | Enterprise default |
|------|------------|--------|----------|
| Single call | Hard-coded to one round | None, or one tool | Simple Q&A |
| Workflow / orchestration | Predefined as a state machine or graph | Controllable | **First choice for most production systems** |
| Autonomous agent | The model plans dynamically | Unpredictable | Exploratory, reversible scenarios |

```mermaid
flowchart LR
  G[Goal] --> P[Plan / reason]
  P --> T[Select tool]
  T --> E[Execute and authorize]
  E --> O[Observe result]
  O --> P
  O --> A[Give an answer / escalate to a human]
```

The core risks of tool use are not about whether the model can emit JSON, but about:

- **Permissions**: borrowing a super service account to bypass user ACLs  
- **Irreversibility**: refunds, data deletion, outbound email  
- **Non-observability**: no record of what was called or why  
- **Runaway loops**: repeated trial and error that burns money or hammers an API  

So the FDE narrative should be **bounded autonomy + human-in-the-loop (HITL)**, not "a fully automated employee."

---

## Worked example

**Scenario**: an IT helpdesk assistant. "Check the status of ticket INC-8891, and if it's still stuck with the vendor, create a follow-up comment."

| Step | Action | Tool | Policy |
|----|------|------|------|
| 1 | Parse intent | — | Workflow node |
| 2 | Read ticket | `get_ticket(id)` | L0 read-only, automatic |
| 3 | Decide whether to escalate | Rules + model | Explainable rationale |
| 4 | Write comment | `add_comment` | L1, automatic or sampled |
| 5 | If the priority must change | `update_priority` | L2, mandatory HITL |

**Counter-example**: handing the model a `run_sql(any)` or `shell(any)` "super-tool". Fun in a demo, an incident in production.

**Cost intuition**: autonomous agents commonly average 5–15 model calls per task; evaluate with "task success rate / human takeover rate / cost per task", not the price of a single token.

---

## Trade-offs interviewers ask about

**Q: The customer says "we want agents". How do you respond?**  
A: First reconstruct whether the task really needs dynamic multi-step behavior and write operations. Most "agent" requests can be met with a workflow plus tool calling; the autonomous loop comes last.

**Q: How do agents relate to RAG?**  
A: RAG is a tool-like capability for reading knowledge; an agent may call retrieval at some step. The two are orthogonal and composable.

**Q: How do you prove an autonomous agent is warranted over a workflow?**  
A: Step order depends strongly on intermediate observations, branches explode, and pre-modeling the flow costs more than a risk-bounded autonomous exploration — and the actions are reversible or under HITL.

| Trade-off | Workflow | Autonomous agent |
|------|--------|------------|
| Predictability | High | Low |
| Long-tail coverage | Weak | Strong |
| Auditing | Easy | Requires trace storage |
| Cost | Stable | Expensive in the tail |

---

## How FDEs use this in the field

On day one, draw the three-shapes table in the customer's language and have the business check off which actions can be automated and which must be approved by a human. Write the tool tiering into scope: L0–L3.

Example POC success criteria:

- Read-only task automation rate ≥ some threshold  
- 100% of write operations leave an audit trail  
- 100% of high-risk operations under HITL  
- A P95 cap on steps and cost per task  

See the dedicated agent note in this knowledge base for details; this concept course emphasizes boundaries, not framework brands.

---

## Related notes in this knowledge base

- Same directory: `08-工具与函数调用`, `09-多Agent编排`, `15-Agent-vs-工作流-vs-单次调用`, `16-ReAct循环`, `20-有界自主与人在回路`  
- In production: [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md), [Google ADK and multi-agent orchestration](../../03-ai-in-production/google-adk-and-multi-agent-orchestration.md)  
- Interviews: `17.工具调用失败.md`, `19.反对使用智能体理由.md`

---

## The autonomy scale

Align customer expectations with one sentence: "The system may look things up and draft on its own, but anything that changes data, spends money, or communicates externally must be escalated according to its tier."

| Tier | Autonomy | Examples |
|------|------|------|
| L0 | High | Retrieval, explanation |
| L1 | Medium | Drafting |
| L2 | Low | Changing state, refunds |
| L3 | None / dual control | Deleting data, money transfers |

## Organizational change

Agent projects often fail not because the model is weak but because no one owns the responsibilities: who approves, who reads the audits, who trains the corpus. An FDE must deliver both the technical architecture and the operating model.

---

---

## Going deeper: the agent loop, skills, and prompt assembly (harness diagrams)

The loop itself is simple: **call the model → any tool calls? → execute → append the results to the message list → loop again**. The message list is the memory; at turn N, replaying the prior history makes cost grow roughly quadratically — which is exactly the motivation for context compaction.


### How the loop takes shape

The same loop goes by different names in different projects (`runLoop` / `run_conversation` / `run_turn` / `query()`); the difference in line count reflects how thick the middle layers are.

![How the loop is derived: call the model → tool? → execute → append → loop again](../../../../docs/assets/agent-harness/draw-00-agent-loop-reasoning.png)

*How the loop is derived: call the model → tool? → execute → append → loop again*

![Three roles and one ever-growing list = the agent's entire memory](../../../../docs/assets/agent-harness/draw-02-three-roles-growing-list.png)

*Three roles and one ever-growing list = the agent's entire memory*

![One turn = call + execute + append; at turn N replaying the prior history → quadratic cost](../../../../docs/assets/agent-harness/draw-03-call-exec-append-quadratic.png)

*One turn = call + execute + append; at turn N replaying the prior history → quadratic cost*

![One lap of the run loop: stream → tool calls → execute → append → repeat](../../../../docs/assets/agent-harness/gen-38.png)

*One lap of the run loop: stream → tool calls → execute → append → repeat*

![The same loop under four names: Pi runLoop / Hermes run_conversation / Codex run_turn / Claude query](../../../../docs/assets/agent-harness/gen-36.png)

*The same loop under four names: Pi runLoop / Hermes run_conversation / Codex run_turn / Claude query*

### SKILL: on-demand loading and self-checking

The frontmatter is always resident, the body loads when triggered, and attached files are paid for only when opened; after an edit, verification must pass before continuing. Experience can be captured with `/learn` into a reusable `SKILL.md`.

![What a skill file is: the frontmatter always loads, the body loads on demand](../../../../docs/assets/agent-harness/draw-15-what-is-skill-file.png)

*What a skill file is: the frontmatter always loads, the body loads on demand*

![Skills are paid for in three installments: name and description resident → body on trigger → attached files on open](../../../../docs/assets/agent-harness/draw-12.png)

*Skills are paid for in three installments: name and description resident → body on trigger → attached files on open*

![How much freedom to give: a narrow bridge with precise scripts vs. an open field with goals](../../../../docs/assets/agent-harness/draw-13.png)

*How much freedom to give: a narrow bridge with precise scripts vs. an open field with goals*

![Let the skill check its own output: edit → verify → fix, continue only once it passes](../../../../docs/assets/agent-harness/draw-14.png)

*Let the skill check its own output: edit → verify → fix, continue only once it passes*

![Turn what just happened into a skill: /learn → a new SKILL.md (description ≤ 60 characters)](../../../../docs/assets/agent-harness/gen-13.png)

*Turn what just happened into a skill: /learn → a new SKILL.md (description ≤ 60 characters)*

![Turn what just happened into a skill (a variant on the same theme as gen-13)](../../../../docs/assets/agent-harness/gen-14.png)

*Turn what just happened into a skill (a variant on the same theme as gen-13)*

For the full comparison table and the project research, see [32 — open-source harness practices compared](./32-agent-harness-open-source-comparison.md).


## References and sources

- Original synthesis: agent shapes and risk boundaries in enterprise settings (this note)  
- ReAct and other tool-loop papers (see the dedicated ReAct note)  
- In this knowledge base: [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
