<!-- en-source: docs/10-概念课程/02-检索与Agent/16-ReAct循环.md sha256:856e2d9b7c8fb02380900ca085c16875c5fe79b0cf0edf2f3ea67439f68ab30a -->
# 16 · The ReAct loop (Reason + Act)

## One-line intuition

**Think one step, act, look at the result, then keep thinking** — an explicit "reasoning trace + action" turns tool use into an observable loop.

---

## Intuition

ReAct (Reasoning + Acting) breaks one agent step into a recordable structure: the model produces a thought (Thought), chooses an action (Act / tool call), receives an observation (Observation), and enters the next round, until it gives the final answer (Final). It is not the only implementation, but it is the shared language of interviews and design discussions.

```mermaid
flowchart LR
  T[Thought: reasoning] --> A[Act: tool call]
  A --> O[Observation]
  O --> T
  T --> F[Final: answer]
```

Compared with "hiding the chain of thought and calling tools directly," ReAct emphasizes **observable intermediate reasoning**, which makes debugging and auditing easier; it also brings longer trajectories, more tokens, and "performative thinking" (beautiful reasoning, wrong action).

What to watch out for in production:

| Point | Recommendation |
|----|------|
| Thoughts exposed | Hideable from users, kept in logs (mind sensitive information) |
| Stop conditions | Max steps, max cost, goal-reached detection |
| Tool errors | Return a structured error in the Observation, not a blank |
| Fit with workflows | Run a short ReAct inside a workflow node rather than letting it loose globally |

ReAct solves "how to loop"; it does not automatically solve permissions, HITL, or evaluation — those have to be added separately.

---

## Worked example

**Task**: "Check stock for SKU-118; if below 20, create a restock draft."

| Round | Thought (summary) | Act | Observation |
|----|-----------------|-----|-------------|
| 1 | Need to read stock first | `get_stock("SKU-118")` | `{qty: 12}` |
| 2 | Below 20 — create a draft | `create_restock_draft(...)` | `{draft_id: D91}` |
| 3 | Done | Final | Tell the user the draft id |

**Failed round**: the model's Thought is right but the Act misspells the SKU → Observation 404 → the next round corrects or clarifies. Without a step circuit breaker, it may loop forever querying the same wrong code.

**Evaluation**: don't just check the final right/wrong — also check for redundant calls, skipped HITL, and hallucinated stock numbers when observations are insufficient.

---

## Trade-offs interviewers ask about

**Q: Does ReAct have to output Thought text?**  
A: Conceptually there must be reasoning-action alternation; in implementation an internal scratchpad works, not necessarily shown to the end user.

**Q: Difference from Plan-and-Execute?**  
A: The latter makes a longer plan first, then executes it; ReAct interleaves more immediately. For complex tasks you can "draft a coarse plan first, then execute with ReAct."

**Q: Why do some people oppose agents?**  
A: Loops amplify cost and uncertainty. See the interview question "arguments against agents" — ReAct is a mechanism, not a reason you must take it to production.

| Trade-off | Short loop | Long loop |
|------|--------|--------|
| Capability | Limited | Stronger exploration |
| Risk | Low | High |
| Cost | Controllable | Exploding tail |

---

## How FDEs use this in the field

In demos, open the "trajectory panel" and show the customer Thought/Act/Obs to build trust; at go-live, collapse thoughts by default, visible only to audit.

Write the maximum step count (say 6) into configuration and into the contract's cost clauses. Beyond it, hand off to a human and keep the trajectory.

---

## Related notes in this knowledge base

- Same directory: `07-AI-Agent与工具使用`, `15-Agent-vs-工作流-vs-单次调用`, `17-Agent轨迹评测`, `20-有界自主与人在回路`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interview: `19.反对使用智能体理由.md`, `17.工具调用失败.md`

---

## Suggested trajectory storage fields

`trace_id, step, thought_redacted, tool, args_digest, observation_digest, latency_ms, cost, decision`

Raw thoughts may contain sensitive data; store them redacted by default. Raise the detail level on demand when debugging.

## Combining with Plan-and-Execute

Long tasks: produce a 5-step plan first (a human may edit it) → a short ReAct per step → checkpoints between steps. The version of the plan after a human's edits must enter the audit trail.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency constrain one another?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking the article.

---

## Quick-reference recap

The core of this note compresses into three sentences you can pull out on the spot in an interview or a customer conversation:

1. **The nature of the problem**: what failure this topic is meant to solve.  
2. **The default approach**: what you usually do first in an enterprise setting.  
3. **The escalation signal**: which metric or bad case makes you reach for a heavier design.  

Using the tables and examples above, rewrite these three sentences in the language of your customer's industry; if you can't, the concept isn't internalized yet — go back to the "Worked example" section and redo the role-play.

## Implementation checklist

- Are the owner and the data/tool boundaries written down clearly  
- Is there a regression-capable eval or assertion  
- Are the trade-offs among latency, cost, and permissions explicit  
- Is there failure fallback and auditing  
- Is the terminology consistent with neighboring notes in this knowledge base  

Finish the checklist before moving on to the next concept — avoid "read every note, then freeze the moment you need to speak in the field."

---

## References and sources

- Original synthesis: ReAct as the teaching model and production constraint set for enterprise agent loops (this note)  
- Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models  
- Implementation documentation of ReAct-style agents in each framework
