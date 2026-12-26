<!-- en-source: docs/10-概念课程/02-检索与Agent/13-FDE-Agent上下文窗口管理.md sha256:8c426bb12f8d480bc8c64203b8705b6ce8cce011b2362ca1ffff5e6a492890ef -->
# 13 · FDE / agent context window management

## One-line intuition

**The window is a scarce attention budget** — what belongs in goes in, what should be summarized gets summarized, and what can be offloaded gets offloaded to tools and retrieval.

---

## Intuition

The context window is the token ceiling a model can swallow in one go. Agent scenarios blow the window more easily: system prompt + tool schemas + retrieved passages + trajectory history + the user's words + reserved output. Managing the window is part of an FDE's daily craft, not a peripheral detail.

Suggested budget allocation (illustrative):

| Slot | Rough share | Strategy |
|------|--------|------|
| System and safety policy | Fixed, as short as possible | Cache-friendly prefix |
| Tool descriptions | Loaded on demand | After routing, attach only the relevant tools |
| Retrieved evidence | Controllable top-k | Truncate after reranking |
| Trajectory / history | Rolling summary | Keep a state JSON |
| Current user input | Complete | Split the task first if too long |
| Output reserve | Explicit max_tokens | Prevent overflow |

```mermaid
flowchart TB
  Full[All available information] --> Decide{Can it be offloaded?}
  Decide -->|Yes| Tool[Fetch on demand from tools / DB / RAG]
  Decide -->|No| Fit{Over budget?}
  Fit -->|Yes| Comp[Summarize / truncate / divide and conquer]
  Fit -->|No| Prompt[Enter the prompt]
  Comp --> Prompt
```

Principles: **keep the source of truth external** — order status must not live in conversation memory; **evidence must be citable** — retrieved chunks carry ids; **keep the prefix stable** — it favors prompt caching; **degrade gracefully on failure** — when the window overflows, drop the least relevant evidence first instead of silently truncating the safety policy.

---

## Worked example

**Case**: debugging a 12-step agent trajectory where every step returned 2k tokens of raw tool output; even a 128k window filled up, and the early critical errors got squeezed out.

Remediation:

1. Tool returns become a summary + pointer (`result_ref`), with `get_result_slice` when needed  
2. A state checkpoint JSON every 4 steps (hypotheses, confirmed facts, next steps)  
3. At most 6 retrieved chunks; compress any chunk over 800 tokens first  
4. Monitor `context_tokens` and "truncation events"  

**Numbers**: for the same task, a rough trajectory cost 90k input tokens; after remediation it was 22k, with cost and TTFT clearly down and the success rate actually up (less noise).

---

## Trade-offs interviewers ask about

**Q: Does a longer window make RAG less necessary?**  
A: A long window fits more in, but more content doesn't guarantee it is used well, and it is expensive. RAG is still a relevance filter. See the interview question on long context vs RAG.

**Q: What is the truncation strategy?**  
A: Never truncate the safety policy or permission conclusions; truncate repeated raw tool output and old chat first.

**Q: What if summarization drops facts?**  
A: Force-retain the structured slots (order number, amount, deadline); summarization only compresses the narrative.

| Trade-off | Stuff it all in | Manage strictly |
|------|------|------|
| Implementation | Simple | Takes engineering |
| Cost | High | Low |
| Correctness | Noise interference | Usually better |

---

## How FDEs use this in the field

Add "average input tokens / truncation rate / cache hit rate" to the POC dashboard. When the customer asks why it is slow or expensive, put the window profile on the table first, and only then talk about switching models.

Align your talking points with the interview question "exceeding the context window": divide and conquer, summarize, retrieve, offload to tools — the four moves.

---

## Related notes in this knowledge base

- Same directory: `11-Agent记忆`, `19-上下文失效模式`, `01-RAG检索增强生成`  
- Interview: `1.什么是上下文窗口.md`, `12.超出上下文窗口.md`, `20.降低延迟和成本方法.md`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)

---

## Prompt-cache-friendly layout

Put the long, unchanging prefix (policies, tool overview, safety rules) at the front and the variable user question and retrieved chunks after it — this favors provider prefix caching and cuts TTFT and cost. Inserting dynamic content into the middle of the prefix "punches through" the cache.

## Divide-and-conquer pattern

Split an oversized task into: a list of sub-questions → retrieve and answer each → synthesize. More stable than cramming 100 pages into one call. The agent takes more steps, but each step gets cleaner context.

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


## Going deeper: a loop-compression comparison of open-source harnesses (appended)

Open-source coding agents (Pi, Hermes, and others) turn "window management" into a runnable compression loop you can compare against the budget table above:

| Dimension | Pi | Hermes |
|------|----|--------|
| Trigger philosophy | Check after the call, **recover from overflow** | Check before the call, **never send an over-budget request** |
| Reservation | Fixed **16,384** tokens reserved for the reply | A **proportion** of the effective window (plus 64k / 75% / 85% boundary adjustments) |
| Rhythm | One long pause when nearing the threshold | **Micro-compression** available: several short pauses — pay the bill in installments |
| Summary shape | About 6 sections (goal/constraints/progress/decisions/next steps/key context) | A fixed **11 sections** (including active state, blockers, pruned skills, and so on) |
| Head/middle/tail | Protect head and tail, summarize the middle; keep the most recent ~20k word for word | Four cheap steps around the one expensive "summarize the middle" step |

Sketch of Hermes's effective window:

```python
effective_window = context_length - (max_tokens or 0)
# threshold ≈ 50%, floor 64k; raised to 75% for small windows; 85% on conflict
```

The three "what to keep" rules of thumb: **compression keeps the summary, handoff keeps the goal, and a subagent keeps only the answer.**


### Compression timing and rhythm

![Compression timing: Hermes/Codex check before the call vs Pi recovers after overflow](../../../../docs/assets/agent-harness/gen-37.png)

*Compression timing: Hermes/Codex check before the call vs Pi recovers after overflow*

![Two decision timings: Pi reserves a fixed 16384; Hermes reserves proportionally](../../../../docs/assets/agent-harness/gen-04-pi-vs-hermes-reserve.png)

*Two decision timings: Pi reserves a fixed 16384; Hermes reserves proportionally*

![Two rhythms: one long pause vs several short pauses (micro-compression)](../../../../docs/assets/agent-harness/gen-06-two-rhythms.png)

*Two rhythms: one long pause vs several short pauses (micro-compression)*

![When Pi compresses: contextTokens > window - 16384](../../../../docs/assets/agent-harness/draw-19.png)

*When Pi compresses: contextTokens > window - 16384*

![A single micro-compression: rolling summary + cursor, paying the bill in installments instead of one large pause](../../../../docs/assets/agent-harness/gen-02-micro-compression-cursor.png)

*A single micro-compression: rolling summary + cursor, paying the bill in installments instead of one large pause*

### Hermes end-to-end and failure fallback

![Hermes end-to-end compression: four cheap steps around one expensive step](../../../../docs/assets/agent-harness/gen-00-hermes-e2e-compression.png)

*Hermes end-to-end compression: four cheap steps around one expensive step*

![The 11 fixed sections a Hermes summary always contains](../../../../docs/assets/agent-harness/gen-01-hermes-summary-11-sections.png)

*The 11 fixed sections a Hermes summary always contains*

![Hermes compression failure handling: failing is allowed, looping never is](../../../../docs/assets/agent-harness/gen-03-hermes-compression-failure.png)

*Hermes compression failure handling: failing is allowed, looping never is*

![Two memory shapes: Pi's 6 sections vs Hermes's 11](../../../../docs/assets/agent-harness/gen-05-two-memory-forms.png)

*Two memory shapes: Pi's 6 sections vs Hermes's 11*

### Token estimation and the truncation point

![Hermes trusts the provider's real token counts over its own guesses](../../../../docs/assets/agent-harness/gen-07-hermes-trust-provider-tokens.png)

*Hermes trusts the provider's real token counts over its own guesses*

![How Pi estimates messages with no usage data (chars/4, tools, 4800 per image)](../../../../docs/assets/agent-harness/gen-08-pi-estimate-no-usage.png)

*How Pi estimates messages with no usage data (chars/4, tools, 4800 per image)*

![Where Pi gets token counts: exact values + tail estimation](../../../../docs/assets/agent-harness/gen-09-pi-token-sources.png)

*Where Pi gets token counts: exact values + tail estimation*

![Finding the truncation point backwards: accumulate from the newest up to keepRecentTokens=20000](../../../../docs/assets/agent-harness/draw-20.png)

*Finding the truncation point backwards: accumulate from the newest up to keepRecentTokens=20000*

![Two questions about the same message: can it be truncated vs does it start a turn](../../../../docs/assets/agent-harness/draw-21.png)

*Two questions about the same message: can it be truncated vs does it start a turn*

![Head/middle/tail compression: protect head and tail, summarize only the middle; the tail is roughly 20% of the triggering content](../../../../docs/assets/agent-harness/draw-22.png)

*Head/middle/tail compression: protect head and tail, summarize only the middle; the tail is roughly 20% of the triggering content*

![Three answers to a finite context: compression keeps a summary / handoff keeps the goal / a subagent keeps only the answer](../../../../docs/assets/agent-harness/gen-32.png)

*Three answers to a finite context: compression keeps a summary / handoff keeps the goal / a subagent keeps only the answer*

### How the system prompt is assembled into the window

`buildSystemPrompt()` assembles in order; AGENTS.md is looked up upward, with the nearest file winning; the template is fixed but the date/skills change.

![buildSystemPrompt() assembles five pieces in order](../../../../docs/assets/agent-harness/draw-10.png)

*buildSystemPrompt() assembles five pieces in order*

![AGENTS.md lookup goes upward: global first, the nearest file wins](../../../../docs/assets/agent-harness/draw-11.png)

*AGENTS.md lookup goes upward: global first, the nearest file wins*

![One template, three assembled results: date/context/skills vary](../../../../docs/assets/agent-harness/draw-16.png)

*One template, three assembled results: date/context/skills vary*

![Assembled, not hardcoded: a tiny fixed identity + dynamic AGENTS.md/date/cwd](../../../../docs/assets/agent-harness/draw-17.png)

*Assembled, not hardcoded: a tiny fixed identity + dynamic AGENTS.md/date/cwd*

![Assembled, not hardcoded (a variant on the same theme as draw-17)](../../../../docs/assets/agent-harness/draw-18.png)

*Assembled, not hardcoded (a variant on the same theme as draw-17)*

For the project-level comparison table, see [32-Agent-Harness open-source practice comparison](./32-agent-harness-open-source-comparison.md).

---

## References and sources

- Original synthesis: context budgets and offloading principles in agent scenarios (this note)  
- Public documentation on prompt caching and KV (see the foundations course's KV-Cache note if one exists)  
- The latency and cost interview questions in this knowledge base  
- Appended: Pi/Hermes compression and prompt-assembly diagrams (`docs/assets/agent-harness/`)
