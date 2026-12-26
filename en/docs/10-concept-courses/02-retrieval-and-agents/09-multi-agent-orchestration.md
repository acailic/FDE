<!-- en-source: docs/10-概念课程/02-检索与Agent/09-多Agent编排.md sha256:7a34d03c88f2948630cf3f1e04716cd4f4ac161a3ec1bcb092fa47fb54695486 -->
# 09 · Multi-agent orchestration

## One-line intuition

**Split complex tasks across specialized roles and let an orchestrator combine the results** — but every extra agent adds its own failure modes and cost.

---

## Intuition

When a single prompt has to retrieve, calculate, draft an email, and run a compliance check, the context gets long and dirty. Multi-agent splits the responsibilities into roles such as "researcher / writer / reviewer / router", passing intermediate results through an orchestration protocol.

Common topologies:

| Topology | Structure | Good for | Risk |
|------|------|------|------|
| Pipeline | A→B→C | Stable steps | Early errors amplify downstream |
| Supervisor–specialists | Router + workers | Multi-skill portals | Mis-routing |
| Debate / review | Generation + critique | High-stakes text | High latency and cost |
| Parallel fan-out | Many read-only paths merged | Research | Merge conflicts |

```mermaid
flowchart TB
  U[User task] --> R[Router / supervisor]
  R --> A1[Retrieval agent]
  R --> A2[Calculation agent]
  A1 --> M[Merge and conflict handling]
  A2 --> M
  M --> C[Compliance review]
  C --> Out[Output or HITL]
```

Orchestration can use a workflow engine (more controllable) or let a "supervisor agent" dispatch dynamically (more flexible, more adrift). Enterprise default: **a static graph with explicit nodes**; dynamic dispatch only for low-risk subtasks.

Failure modes: roles passing the buck, duplicated work, shared context exploding, reviewer agents rubber-stamping, endless call loops. You must have a **global step/cost circuit breaker** and trace storage.

---

## Worked example

**Scenario**: a bid-proposal assistant.

1. The router recognizes that compliance review is needed  
2. The retrieval agent pulls historical bid clauses (permission-filtered)  
3. The drafting agent produces a first draft (never sent out directly)  
4. The review agent scores it against a checklist and outputs risk points  
5. Only after human approval can it enter the "export" node  

**Versus a single agent**: cramming "all the knowledge + all the rules" into one context leads to missed checklist items; multi-agent makes the checklist a hard node, but total tokens ≈ the sum of all segments, and cost is often ×2–×4.

**Merge strategy**: fix the intermediate format (a JSON list of claims + citations); "passing prose" is banned because it loses information.

---

## Trade-offs interviewers ask about

**Q: Is multi-agent always stronger than single-agent?**  
A: Not necessarily. When the task fits in a single context, multi-agent just buys complexity. Use evals to prove the split pays off.

**Q: How do you keep the reviewer from playing nice?**  
A: Review against a fixed checklist with a mandatory risk-array output; sample manually for spot checks; critical items go through a rules engine, not an LLM.

**Q: How does this compare to microservices?**  
A: Somewhat — but the "services" are non-deterministic. Contract testing and trace replay matter even more.

| Trade-off | Single agent | Multi-agent |
|------|----------|----------|
| Latency | Low | High |
| Maintainability | Bloated prompts | Complex graph |
| Specialist quality | Mediocre | Can improve |
| Cost | Low | High |

---

## How FDEs use this in the field

The moment the customer opens with "we want multi-agent", ask first for a **sketch of the task topology** and success metrics. Anything that can be drawn as a fixed pipeline should not be built as a free-form collective.

Spell out in scope: which roles, the intermediate JSON schemas, maximum hops, cost caps, HITL points. Use this knowledge base's ADK/orchestration notes for technology selection, but pin the boundaries conceptually first.

---

## Related notes in this knowledge base

- Same directory: `07-AI-Agent与工具使用`, `15-Agent-vs-工作流-vs-单次调用`, `17-Agent轨迹评测`, `23-Agent框架与失败模式`, `26-A2A智能体互操作`  
- [Google ADK and multi-agent orchestration](../../03-ai-in-production/google-adk-and-multi-agent-orchestration.md)  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)

---

## Communication contract

Passing only prose between agents is forbidden. The minimal contract:

```text
goal, constraints, evidence[], claims[], open_questions[],
risk_level, needs_hitl: boolean
```

Reviewer output must be a machine-checkable structure (a list of risks); otherwise you cannot make assertions on traces.

## Cost governance

Set `max_llm_calls` and `max_cost_usd` for the whole graph. Cap the number of parallel specialists. Demos can show off; production needs circuit breakers.

---

## Practice and self-check

After reading this note, try answering with your own project:

1. If you don't build this capability, what are the failure modes?  
2. What components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency interact?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking articles.

---


## Going deeper: sub-agents and recipes in open-source harnesses (addendum)

Production coding agents realize "multiple roles" as **separate processes/sessions + explicit handoff variables**, not one shared, bloated context:

| Pattern | Meaning | Typical implementation |
|------|------|----------|
| **single** | One delegation, one answer back | Pi `subagent` |
| **parallel** | One fan-out of several tasks, then join | Pi (cap around 8) |
| **chain** | Pipeline-style, passing `{previous}` | `implement`: scout→planner→worker |

**The boundary choice determines what is accessible**: Pi uses separate OS processes; Hermes same-process threads (isolation must be done by hand); Codex sub-sessions; Claude Code can be configured with a separate worktree. Same-address-space designs must additionally shrink permissions.

Role files (YAML + Markdown) define `tools` / `model`; the parent process **receives only the result**, keeping exploration costs inside the child process.

For the full comparison table (concurrency, nesting, timeouts, surviving restarts), see [32 — open-source harness practices compared](./32-agent-harness-open-source-comparison.md).


### Sub-process boundaries and where definitions live

![Where sub-processes run: the isolation boundaries of Pi/Hermes/Codex/Claude Code](../../../../docs/assets/agent-harness/gen-20-where-subagents-run.png)

*Where sub-processes run: the isolation boundaries of Pi/Hermes/Codex/Claude Code*

![Where sub-processes run (a variant on the same theme as gen-20)](../../../../docs/assets/agent-harness/gen-25.png)

*Where sub-processes run (a variant on the same theme as gen-20)*

![Where sub-process definitions live: Pi YAML / Hermes enum / Codex config layer / Claude's large frontmatter](../../../../docs/assets/agent-harness/gen-26.png)

*Where sub-process definitions live: Pi YAML / Hermes enum / Codex config layer / Claude's large frontmatter*

![Pi keeps delegation out of the core: subagent is only a sample extension](../../../../docs/assets/agent-harness/gen-29.png)

*Pi keeps delegation out of the core: subagent is only a sample extension*

### The three modes, blocking vs. background

![Three modes of the sub-agent tool: single / parallel / chain](../../../../docs/assets/agent-harness/gen-21.png)

*Three modes of the sub-agent tool: single / parallel / chain*

![Three modes of the sub-agent tool (a variant on the same theme as gen-21)](../../../../docs/assets/agent-harness/gen-22.png)

*Three modes of the sub-agent tool (a variant on the same theme as gen-21)*

![Blocking or background: Pi/Codex wait blocking vs. Hermes/Claude Code in the background](../../../../docs/assets/agent-harness/gen-27.png)

*Blocking or background: Pi/Codex wait blocking vs. Hermes/Claude Code in the background*

![Blocking or background (a variant on the same theme as gen-27)](../../../../docs/assets/agent-harness/gen-28.png)

*Blocking or background (a variant on the same theme as gen-27)*

### Roles, recipes, and scaling up

When a task outgrows one agent: the child process returns only the answer, the handoff carries only the goal, or an experimental orchestrator fleet. The answer-return seam is worth guarding.

![Role files become isolated sub-processes: the parent receives only results](../../../../docs/assets/agent-harness/gen-23.png)

*Role files become isolated sub-processes: the parent receives only results*

![The implement preset: scout→plan→execute (separate processes, passing {previous})](../../../../docs/assets/agent-harness/gen-24.png)

*The implement preset: scout→plan→execute (separate processes, passing {previous})*

![Three answers when a task is too big: sub-agents / relay / an orchestrator fleet](../../../../docs/assets/agent-harness/gen-19.png)

*Three answers when a task is too big: sub-agents / relay / an orchestrator fleet*

![Three scaling answers for oversized tasks: sub-processes / handoffs / an orchestrator cluster](../../../../docs/assets/agent-harness/gen-33.png)

*Three scaling answers for oversized tasks: sub-processes / handoffs / an orchestrator cluster*

![An orchestrator driving N Pi instances (experimental): 1 orchestrator to N targets](../../../../docs/assets/agent-harness/gen-31.png)

*An orchestrator driving N Pi instances (experimental): 1 orchestrator to N targets*

![The answer-return seam: a guarded boundary between sub-agent output and the parent context](../../../../docs/assets/agent-harness/gen-30.png)

*The answer-return seam: a guarded boundary between sub-agent output and the parent context*

---

## References and sources

- Original synthesis: multi-agent topology selection and enterprise defaults (this note)  
- Orchestration framework documentation (LangGraph, ADK, etc.) as implementation reference  
- The production and evaluation notes in this knowledge base  
- Addendum: Pi / Hermes / Codex / Claude Code sub-agent diagrams
