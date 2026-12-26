<!-- en-source: docs/10-概念课程/02-检索与Agent/11-Agent记忆.md sha256:a74ffd3d587bb086feae6c078011c7848d0875b59330eda67da7a7d7026661c8 -->
# 11 · Agent memory

## One-line intuition

**Remember what should be remembered, forget what should be forgotten** — memory is a tiered cache, not stuffing the entire history into the window forever.

---

## Intuition

Agent memory solves state persistence "across turns, across sessions, across user tasks". Don't equate it with "replaying the full chat log". In engineering it is usually tiered:

| Tier | Contents | Lifetime | Implementation |
|----|------|------|------|
| Working memory | The current task's trace and intermediate variables | Task-scoped | State machine / scratchpad |
| Session memory | This session's summary and preferences | Session-scoped | Rolling summaries |
| Long-term memory | User preferences, project facts | Long-lived | Vector/KV store + permissions |
| Entity memory | Accounts, assets, tickets — the source of truth | Governed by the business system | **Read the source of truth through tools** |

```mermaid
flowchart TB
  Event[New interaction] --> WM[Working memory]
  WM --> Sum[Summarize and compress]
  Sum --> LT[Write to long-term memory?]
  LT --> Gate[Permission and consent gate]
  Query[New question] --> Retrieve[Retrieve memory + RAG]
  Retrieve --> Prompt[Assemble prompt]
```

Dangerous practices: appending raw conversation to the context without limit — expensive and a trigger for "context failure" (see note 19); writing other people's unauthorized preferences into long-term memory; using memory as a substitute for the business system's source of truth (order status belongs to the order database).

Write conservatively: summarize by default; only high-value structured facts go into the store; support deletion/export (privacy compliance).

---

## Worked example

**Scenario**: an enterprise travel assistant.

- Working memory: the draft itinerary and flight numbers awaiting confirmation  
- Session summary: "the user prefers morning departures and economy class"  
- Long-term memory: home city, cost-center code (after user consent)  
- Source of truth: HR policy and the travel system's API — never guess reimbursement limits from memory  

**Rolling summarization (sketch)**: as the window nears full, compress the oldest turns into a 200-character summary, keeping the last 4 turns verbatim plus the task's JSON state. Evaluate "whether the task can still continue after summarization".

**Memory retrieval**: long-term memory needs ACLs too — sales rep A's customer preferences must not be fetchable by sales rep B's agent.

---

## Trade-offs interviewers ask about

**Q: Memory vs. RAG — what's the difference?**  
A: RAG is mostly a shared knowledge base; memory leans toward user/task-private state. Both may use vectors technically, but the product semantics and permissions differ.

**Q: Should you vectorize the entire chat history?**  
A: Be careful. High noise, heavy privacy exposure. Prefer structured state + selective summaries.

**Q: How do you evaluate memory?**  
A: Re-ask across sessions, insert distractors, probe for permission crossings, and check whether key slots survive summarization.

| Trade-off | Remember less | Remember more |
|------|------|------|
| Privacy risk | Low | High |
| Personalization | Weak | Strong |
| Cost | Low | Retrieval and storage grow |
| Error stickiness | Low | Wrong memories pollute repeatedly |

---

## How FDEs use this in the field

Confirm with legal/security the consent, retention period, and deletion rights for memory. In the product, provide "forget me" and "view what's been remembered".

Spell out in the technical scope: which fields enter long-term memory, who may write, who may read, and how entries expire. Be wary of the "vectorize the full history" demo gimmick.

---

## Related notes in this knowledge base

- Same directory: `13-FDE-Agent上下文窗口管理`, `19-上下文失效模式`, `18-权限感知RAG`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interviews: `1.什么是上下文窗口.md`, `12.超出上下文窗口.md`

---

## Memory write policy

**Don't write by default**. Write to long-term memory only when all of the following hold:

- The user explicitly says "remember" or confirms it on a settings page  
- The fact is verifiable and low-sensitivity  
- It has an expiry (say, 180 days)  
- It can be exported and deleted  

## Memory vs. the source of truth

If memory says "the address is A" and the CRM says B, the CRM wins and the memory gets corrected. State the priority in the prompt to avoid "loyalty to wrong memories".

---

## Practice and self-check

After reading this note, try answering with your own project:

1. If you don't build this capability, what are the failure modes?  
2. What components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency interact?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking articles.

---


## Going deeper: memory shapes in Pi / Hermes / OpenClaw (addendum)

Open-source assistants realize "long-term memory" as files plus write responsibilities — compare with the tiered memory above:

| Project | Shape | Who writes |
|------|------|--------|
| **Pi** | Mostly files you maintain yourself, such as `AGENTS.md` | **Humans**, by hand |
| **Hermes** | `MEMORY.md` (work) + `USER.md` (the person); `§` separates multi-line entries | **The agent**, reviewing in the background after each turn (without touching the prompt cache) |
| **OpenClaw** | More tiered: `USER.md` / `MEMORY.md` / daily notes / `DREAMS.md` and more | The agent writes, plus a **background scan** decides what to keep |

The takeaway: the more files, the more places a fact can live, and **the more priority rules you accumulate**; the difference usually lies in "who is trusted to perform the write", not the storage medium. Old notes can follow 7-day review / 30-day staleness / 90-day archive — **memory that is never pruned becomes noise that is always loaded**.


### Three shapes and write responsibilities

![Three shapes of memory: Pi / Hermes / OpenClaw](../../../../docs/assets/agent-harness/gen-18-three-memory-shapes.png)

*Three shapes of memory: Pi / Hermes / OpenClaw*

![Who writes memory: Pi manual / Hermes automatic review / OpenClaw background scan](../../../../docs/assets/agent-harness/gen-16.png)

*Who writes memory: Pi manual / Hermes automatic review / OpenClaw background scan*

![One idea at three levels of escalation: Pi→Hermes→OpenClaw (recall up, complexity up)](../../../../docs/assets/agent-harness/gen-17.png)

*One idea at three levels of escalation: Pi→Hermes→OpenClaw (recall up, complexity up)*

### Hermes memory files and tools

![Hermes's two agent-written store files: MEMORY.md and USER.md](../../../../docs/assets/agent-harness/gen-10-hermes-memory-user-files.png)

*Hermes's two agent-written store files: MEMORY.md and USER.md*

![The memory tool does three things: add / replace / delete (short-substring matching)](../../../../docs/assets/agent-harness/gen-11-memory-tool-crud.png)

*The memory tool does three things: add / replace / delete (short-substring matching)*

![Hermes reviews its own turn: a background fork that doesn't touch the conversation cache](../../../../docs/assets/agent-harness/gen-12-hermes-post-turn-review.png)

*Hermes reviews its own turn: a background fork that doesn't touch the conversation cache*

![Old notes get regular grooming: 7-day review / 30-day staleness / 90-day archive](../../../../docs/assets/agent-harness/gen-15-notes-lifecycle-prune.png)

*Old notes get regular grooming: 7-day review / 30-day staleness / 90-day archive*

---

## References and sources

- Original synthesis: agent memory tiers and enterprise compliance points (this note)  
- Public engineering practice on session summarization and memory retrieval  
- The context-window interview questions in this knowledge base  
- Addendum: Pi/Hermes/OpenClaw memory diagrams
