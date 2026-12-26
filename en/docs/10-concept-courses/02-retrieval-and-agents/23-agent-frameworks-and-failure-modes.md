<!-- en-source: docs/10-概念课程/02-检索与Agent/23-Agent框架与失败模式.md sha256:8e77279e366e72040f30f130db134f8bd2a48f0060b5c43b1ad3ce04f134ab9d -->
# 23 · Agent frameworks and failure modes

## One-sentence intuition

**A framework can speed up the build — and speed up the crash** — learn the failure modes first, then pick a brand.

---

## Intuition

The market has all kinds of agent frameworks (orchestration graphs, tool registries, memory, tracing). FDE selection should look at observability, HITL support, permission hooks, timeout circuit breakers, and integration with the customer's stack — not at how flashy the demo is.

Catalog of high-frequency failure modes:

| Mode | Symptom | Mitigation |
|------|---------|------------|
| Infinite loop | Repeats the same tool over and over | Circuit breaker on step count / repetition detection |
| Hallucinated tool | Calls an API that does not exist | Strict schemas, validation |
| Silent failure | Ignores tool errors | Force the error branch to be observed |
| Permission drift | Oversized service account | Pass the user's identity downstream |
| Prompt bloat | Conflicting system prompts | Modularization and testing |
| Fake async | Blocking external calls | Timeouts and queuing |
| Framework magic | Hidden control flow, hard to audit | Pick a framework that can export trajectories |
| Over-splitting | Too many agents passing the buck | Fewer roles, hard-coded orchestration |

```mermaid
flowchart TB
  Start[task] --> Loop[framework loop]
  Loop --> Guard{circuit-breaker condition?}
  Guard -->|steps/cost/repeats| Stop[stop and escalate]
  Guard -->|no| Step[Thought/Act]
  Step --> Loop
```

Principle: **the framework is an implementation detail; the architecture principles (bounded, HITL, trajectories, permissions) must not be frameworked away.**

---

## Worked example

**Case**: a framework's default "on failure, automatically switch tools and retry" hammered a downstream rate limit, triggering a cascade of 429s.  
**Fix**: move retry policy into the gateway; idempotency keys; no blind retries on write operations.

**Case**: the demo used in-memory memory; with multiple replicas in production, sessions "lost their memory" or crosstalked.  
**Fix**: external session storage, keyed on `tenant+user+session`.

**Selection table (illustrative dimensions)**: locally debuggable? human-in-the-loop nodes supported? OTLP tracing? SAC hooks? license?

---

## Trade-offs interviewers ask about

**Q: Should you build your own framework?**  
A: Default to no. Fill missing capabilities with thin wrappers; a homegrown orchestration kernel turns into an undocumented black hole very easily.

**Q: How do you talk about frameworks in an interview?**  
A: Talk failure modes and control points first, then name the libraries you have used — it shows judgment.

**Q: Are open-source frameworks safe?**  
A: The dependency supply chain and the default example configs are often too permissive; audit the defaults.

| Trade-off | Heavy framework | Thin homegrown glue + workflow |
|-----------|-----------------|-------------------------------|
| Speed | Fast start | Medium start |
| Control | Up to the framework | Strong |
| Lock-in | High | Low |

---

## How FDEs use this in the field

Architecture reviews walk through the failure-mode checklist. A POC may use a framework for fast validation; before production, run a "control-point check": circuit breakers, HITL, and auditing must actually work — not merely work according to the README.

---

## Related notes in this knowledge base

- Same directory: `09-多Agent编排`, `16-ReAct循环`, `17-Agent轨迹评测`, `20-有界自主与人在回路`  
- [Google ADK and multi-agent orchestration](../../03-ai-in-production/google-adk-and-multi-agent-orchestration.md)  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interview: `17.工具调用失败.md`, `19.反对使用智能体理由.md`

---

## Framework adoption gate

- Can it export complete trajectories?  
- Can it insert HITL nodes?  
- Do the default retries threaten write operations?  
- Do secrets appear in the examples?  
- Is the license compatible with delivery?  

If any item is "no" and cannot be patched short-term, keep it off the mainline.

## Thin-wrapper advice

Business code depends on your own `ToolGateway` and `PolicyEngine` interfaces; the framework lives only in the adapter layer. Switching frameworks never means flipping the table.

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


## Going deeper: failure modes and reliability in harnesses (added)

Beyond the catalog above, open-source harnesses also trip over these at high frequency:

1. **Coat-check crash**  
   Every tool call must have exactly one result. If the process crashes between "issuing the call" and "writing the result", the conversation ends with an **unredeemed ticket** → validation rejects the whole session → a naive resume fails on its first request. The persistence protocol must guarantee call/result pairing.

2. **Middle layer too thick or too thin**  
   The same loop can be called `runLoop` / `run_conversation` / `run_turn` / `query()`; the difference in line count reflects "how much policy stays in the middle layer". Thick means full capabilities but hard to audit; thin means clarity but missing enterprise features.

3. **Compaction may fail, but must not spin forever**  
   Hermes-style: floor / two strikes / cooldown / fallback; failed compaction must degrade, never deadlock the main loop (see the diagram in [13-context window management](./13-fde-agent-context-window-management.md)).

4. **Checkpoint boundaries**  
   Shadow Git (Hermes) ≠ Claude's pre-prompt snapshot ≠ the ghost snapshot Codex has removed. Be explicit: **bash-side effects and subagent edits** are usually outside undo scope.


### Crash tickets and disk persistence

![Unredeemed ticket: a coat-check crash leaves an invalid session](../../../../docs/assets/agent-harness/gen-35.png)

*Unredeemed ticket: a coat-check crash leaves an invalid session*

![What is left on disk when the process ends: Pi JSONL / Hermes state.db / Codex files+cache / Claude JSONL](../../../../docs/assets/agent-harness/gen-34.png)

*What is left on disk when the process ends: Pi JSONL / Hermes state.db / Codex files+cache / Claude JSONL*

The full selection table is in [32-Agent-Harness open-source practice comparison](./32-agent-harness-open-source-comparison.md).

---

## References and sources

- Original synthesis: an agent-framework selection lens and a failure-mode catalog (this note)  
- Official documentation of the major frameworks (implementation reference)  
- Orchestration and evaluation notes in this knowledge base  
- Added: coat-check and persistence diagrams
