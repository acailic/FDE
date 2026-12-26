<!-- en-source: docs/10-概念课程/02-检索与Agent/15-Agent-vs-工作流-vs-单次调用.md sha256:06cf2ea156cf1545406c61c3bf6615aceb86773cb3e48c24cf3a8c313007755f -->
# 15 · Agent vs workflow vs single call

## One-line intuition

**Choose the shape by "step determinism" and "side-effect risk"** — if one call can do it, don't take a detour; if you can draw it as a flowchart, don't let it run loose.

---

## Intuition

This is the watershed question of FDE architecture interviews. Three shapes:

1. **Single call (one-shot)**: one model inference (with at most one tool call, or none); the output is the end  
2. **Workflow**: predefined nodes and transition conditions; the model does the work inside nodes, and the flow is driven by code/rules  
3. **Agent (autonomous loop)**: the model decides the next step again and again from its observations, until it stops or is circuit-broken  

```mermaid
flowchart TB
  T[Task] --> Q1{Doable in one step?}
  Q1 -->|Yes| One[Single call]
  Q1 -->|No| Q2{Steps can be pre-modeled and are stable?}
  Q2 -->|Yes| WF[Workflow]
  Q2 -->|No| Q3{Actions reversible or with HITL?}
  Q3 -->|Yes| Ag[Bounded agent]
  Q3 -->|No| HF[Manual process / strong workflow]
```

| Dimension | Single call | Workflow | Agent |
|------|------|--------|-------|
| Predictable latency | High | High | Low |
| Long-tail coverage | Low | Medium | High |
| Auditing | Easy | Easy | Needs trajectory |
| Cost tail | Thin | Medium | Fat |
| Typical uses | Classification, summarization, one-shot retrieval QA | Account opening, first-pass claims review, ticket filing | Research, multi-source troubleshooting |

Hybrids are common: **single-call nodes embedded in a workflow, with short agent loops inside a few nodes**.

---

## Worked example

**Case comparison**:

| Request as stated | Better shape | Why |
|----------|----------|------|
| "Classify this complaint email" | Single call | No external dependencies |
| "Answer policy questions and cite sources" | Workflow: authorize → retrieve → generate → verify | Stable steps |
| "Find the root cause from monitoring and tickets, then file one" | Mostly workflow, with a short loop for the troubleshooting sub-steps | Write operations need checkpoints |
| "Find citable competitive arguments across ten sites" | Bounded agent | Many branches, read-only |

**Cost comparison (illustrative)**: single call \$0.01; a 3-node workflow \$0.03; a run-loose agent averages \$0.15 with P95 \$0.80. Write cost caps and circuit breakers into the contract.

---

## Trade-offs interviewers ask about

**Q: What if the customer insists on the agent brand story?**  
A: Externally you can call it an intelligent assistant; internally the architecture still follows the table above. Let POC metrics do the talking.

**Q: Isn't a workflow too rigid?**  
A: Rigidity is the feature. Add elasticity with "manual rerouting," "rule toggles," and "small dynamic subgraphs."

**Q: How do you explain it clearly in 2 minutes in an interview?**  
A: First draw the two dimensions of determinism vs risk, then land it with one enterprise example.

| Trade-off | Lean agent | Lean workflow |
|------|----------|----------|
| Innovation demo | Flashy | Plain |
| Production incident surface | Large | Small |
| Testability | Hard | Easy |

---

## How FDEs use this in the field

In kickoff reviews, make the "shape choice" field and the veto items mandatory. In discovery interviews, collect: whether the steps are stable, the level of write operations, and the acceptable human touchpoints. Write the conclusions into the decision memo template.

---

## Related notes in this knowledge base

- Same directory: `07-AI-Agent与工具使用`, `09-多Agent编排`, `16-ReAct循环`, `20-有界自主与人在回路`, `23-Agent框架与失败模式`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- [Architecture decision tree](../../03-ai-in-production/architecture-decision-tree.md)  
- Interview: `19.反对使用智能体理由.md`

---

## Decision talking-points template

> Are this task's steps stable? How high is the write-operation risk? Is failure reversible? If the answers are "stable / high-risk / irreversible," choose workflow + HITL; only when steps change drastically with each observation and the work is read-only should you evaluate a short agent loop.

Drill this script until it is second nature — it sounds more like an FDE than reciting framework names.

## Anti-patterns

- Wrapping what is really a fixed ETL in an agent  
- Forcing a multi-step transaction through a single call  
- Removing approvals for the sake of a demo of autonomy

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency constrain one another?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking the article.

---

## References and sources

- Original synthesis: the decision tree of the three shapes and the enterprise defaults (this note)  
- The architecture decision tree and agent productionization notes in this knowledge base  
- Industry incident cases (public reporting), cited as cautionary counterexamples
