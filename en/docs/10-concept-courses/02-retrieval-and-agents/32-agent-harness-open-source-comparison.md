<!-- en-source: docs/10-概念课程/02-检索与Agent/32-Agent-Harness开源实践对照.md sha256:c01f2a8a479977e3d528cd0ac39244b3186d8fcb86cace524cb55a570d609817 -->
# 32 · Agent Harness open-source practices compared (Pi / Hermes / OpenClaw / Codex / Claude Code)

## One-sentence intuition

**A harness is not yet another "agent framework demo"** — it is the engineering shell that welds "the model loop + tool execution + context compression + safety boundaries + sub-agent orchestration" into an operable system. Open-source projects such as Pi / Hermes / OpenClaw use middle layers of different thickness to answer the same set of production questions.

> The diagrams have been distributed by topic into the bodies of the concept notes (loop → 07, tools → 08, window → 13, multi-agent → 09, memory → 11, sandbox → 16, reliability → 23); this note keeps only the **master comparison table and the open-source research text**. Asset directory: [`docs/assets/agent-harness/`](../../../../docs/assets/agent-harness/).

---

## Intuition: what an Agent Harness is

Every modern Agent Harness has roughly only two kinds of tools:

| Category | Meaning |
|------|------|
| **Prebuilt tools** | Ship with the harness: read files, bash, grep, editing, etc. |
| **External tools** | Attached by the user or via MCP at design time / runtime; shaped to match the prebuilt tools |

To the model, a tool is just a "job posting": `name` / `label` / `description` / a parameter schema. The real implementation always stays behind the curtain.

**The core abstraction**: collapse "run bash / read and write files" into one uniform slot (like Pi's `BashOperations`). One set of tool definitions, pluggable into a local subprocess, an SSH remote, or an OS jail — the agent loop on top doesn't change.

Diagrams and detail: [AI agents and tool use](./07-ai-agents-and-tool-use.md) (the loop), [Tools and function calling](./08-tools-and-function-calling.md) (job postings / the toolbox / the three run locations).

---

## Must-have comparison table: sub-agent implementations (Pi / Hermes / Codex / Claude Code)

> **This table is the hard deliverable of this note**: memorize it first for interviews and tool selection. The diagrams are in [Multi-agent orchestration](./09-multi-agent-orchestration.md).

| Aspect compared | Pi | Hermes | Codex | Claude Code |
|--------|----|--------|-------|-------------|
| **Tools the model can call** | `subagent` (single / parallel / chained) | `delegate_task` | `spawn_agent`, `wait_agent`, `send_message`, `followup_task`, `list_agents`, `interrupt_agent` | `Agent` (formerly `Task`) + `SendMessage` / `TaskStop` |
| **Core feature?** | No, an example extension (brought in via symlink) | Yes | Yes | Yes |
| **Nature of the subprocess** | **Separate OS process** | **Threads** inside the same process + `ContextVar` isolation | In-process **sub-sessions** | Agents with independent context; optionally an independent **git worktree** |
| **Where definitions live** | `~/.pi/agent/agents/*.md`, `.pi/agents/*.md` | No files to write; a `leaf` / `orchestrator` enum | The `[agents.<name>]` config layer | `.claude/agents/*.md` (long frontmatter) |
| **Loaded at startup** | Empty context + role prompt | Empty context + auto-generated brief | Empty context, or fork the last N turns | Empty context + `CLAUDE.md` + a git snapshot |
| **Fewer tools for the child?** | Yes (the role file's `tools:`) | No (inherits the parent; only a five-tool deny list is subtracted) | No (same as the parent) | Yes (`tools` / `disallowedTools`) |
| **Concurrency** | 4 at a time, at most 8 per call | 3 | 4 per session | 20, at most 200 per session |
| **Nesting depth** | No cap in this extension | 1 | v1=1; v2 bounded by slots | 3 |
| **Default posture** | **Blocks** the parent's tool call | **Background** | The parent waits via `wait_agent` | **Background** |
| **Timeout** | None | None by default; expiry via heartbeat | Waits 30s by default, at most 1h | Not documented |
| **Survives a restart** | No | Yes (a SQLite delivery table) | Yes (rehydrated from the rollout) | Resumable by `agentId` |
| **How to observe** | Streams into the parent's tool card | `tail -f` the sub-agent's log | Event forwarding | The Agent view |

**Terminology**: leaf / orchestrator; git worktree; rehydrated; slot-bounded.

---

## Open-source project research notes

### 1. Pi (coding-agent / pi-mono)

- **Positioning**: a relatively thin coding agent harness; about **7 built-in verbs** at the core, with MCP attached as a peer plugin.  
- **The loop**: `runLoop`, about **~120 lines**.  
- **Context**: a fixed reservation of **16,384**; leans toward "recover after overflow"; roughly the last **20k** tokens kept verbatim.  
- **Token estimation**: the provider's exact usage + trailing characters/4 (deliberately too high → compacts early).  
- **Context files**: `AGENTS.md` / `CLAUDE.md`, global + walking up from the cwd; the nearest one takes effect last.  
- **Sub-agents**: `subagent` is **not core** (an example extension); single / parallel / chain.  
- **Checkpoint**: no shadow git / no undo.  
- **Persistence**: one **JSONL** per session.  

Diagrams: [08](./08-tools-and-function-calling.md), [13](./13-fde-agent-context-window-management.md), [09](./09-multi-agent-orchestration.md).

### 2. Hermes

- **Positioning**: a thicker conversation runtime; `run_conversation` can reach thousands of lines.  
- **Compression**: budget checked before the call; micro-compaction; four cheap steps centered on "summarize the middle"; summaries fixed at **11 paragraphs**; failures allowed, loops forbidden.  
- **Memory**: `MEMORY.md` + `USER.md`; a background review after each turn that doesn't touch the prompt cache.  
- **Checkpoint**: shadow Git + `/rollback`.  
- **Persistence**: `state.db`; sub-agents can survive restarts via a SQLite delivery table.  

Diagrams: [13](./13-fde-agent-context-window-management.md), [11](./11-agent-memory.md).

### 3. OpenClaw

- **Positioning**: a self-hosted assistant gateway (MIT); it owns sessions/policies/channels/state; **the harness is a replaceable plugin**.  
- **Harness**: the low-level executor for one prepared agent turn (not the model provider, not a channel). The built-in runtime is `openclaw` (the historical alias `pi` has been normalized away); Codex and others can register plugin harnesses.  
- **Memory**: more layered than Pi/Hermes (daily notes / `DREAMS.md` and more); the agent writes and background scans retain — **the strongest recall, and the most in need of tuning**.  

References: [openclaw/openclaw](https://github.com/openclaw/openclaw), [Agent harness plugins](https://docs.openclaw.ai/plugins/sdk-agent-harness). Diagrams: [11](./11-agent-memory.md).

### 4. Codex / Claude Code (comparison anchors)

- **Codex**: sub-sessions; compression leans toward pre-call budget checks; file undo has been removed.  
- **Claude Code**: a checkpoint per prompt; bash and sub-agent edits often go untracked.  

Diagrams: [09](./09-multi-agent-orchestration.md), [23](./23-agent-frameworks-and-failure-modes.md).

---

## Topic guide (diagrams live in the corresponding notes)

| Topic | Where to read (with diagrams) |
|------|----------------|
| The agent loop, SKILL, on-demand loading | [AI agents and tool use](./07-ai-agents-and-tool-use.md) |
| Tool schemas, the toolbox, local/SSH/sandbox slots | [Tools and function calling](./08-tools-and-function-calling.md) |
| Loop compaction, token estimation, prompt assembly | [FDE agent context window management](./13-fde-agent-context-window-management.md) |
| Sub-agents / recipes / fleets | [Multi-agent orchestration](./09-multi-agent-orchestration.md) |
| MEMORY/USER, write authority, pruning | [Agent memory](./11-agent-memory.md) |
| Gate + Jail + permission sets | [Agent sandbox and execution isolation](../08-ai-security-privacy-and-governance/16-agent-sandboxing-and-execution-isolation.md) |
| coat-check, disk persistence | [Agent frameworks and failure modes](./23-agent-frameworks-and-failure-modes.md) |

---

## Context compression essentials (text)

```python
effective_window = context_length - (max_tokens or 0)
# Hermes: threshold ≈50%, floor 64k; small windows ≥75%; 85% when they conflict
```

The sound bite: **compression keeps the summary, handoffs keep the goal, sub-agents keep only the answer.** Detail and diagrams in [13](./13-fde-agent-context-window-management.md).

---

## Security essentials (text)

| Layer | Responsibility |
|----|------|
| Permission Gate | Lowers the **probability** of dangerous events |
| OS Jail | Bounds the **blast radius** of whatever slips through |
| Path Jail | `realpath` blocks directory traversal |

The sound bite: the gate decides what gets through, the sandbox decides how bad it can get. Detail and diagrams in [16](../08-ai-security-privacy-and-governance/16-agent-sandboxing-and-execution-isolation.md).

---

## How FDEs use this in the field

1. **Selection**: need OS isolation → Pi-style subprocesses; need persistent background work → Hermes/Claude; hooking into the OpenClaw gateway → the harness as a plugin.  
2. **Security**: write Gate + Jail into the SOW.  
3. **Window**: decide first what to keep — summary / goal / answer — then talk thresholds.  
4. **Multi-agent**: sketch the recipe first; the parent only collects results.  
5. **Reliability**: persist each tool call and its result to disk as a pair.  

### The 60-second interview answer

"A harness is the engineering shell around the loop, tool slots, compression, safety, and sub-agents. Pi: a thin loop + fixed reservation + subagent as an example extension; Hermes: a thick middle layer + micro-compaction + shadow checkpoints; OpenClaw treats the harness as a pluggable runtime. The subprocess boundary decides what can be reached."

---

## Related notes in this knowledge base

- See the topic guide table above  
- In practice: [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md) · **[Agent development engineering lessons](../../03-ai-in-production/agent-development-experience.md)** (a text-only engineering handbook organized around what the diagrams convey)  
- Original notes: [`pictures/notes.md`](../../../../pictures/notes.md)

---

## References and sources

- User notes: `pictures/notes.md`  
- Diagram assets: [`docs/assets/agent-harness/`](../../../../docs/assets/agent-harness/) (`catalog.json` maps the original file names)  
- Pi: `BashOperations` / `AGENTS.md`; OpenClaw's official harness / runtime docs  
- Reminder: open source iterates fast; the table emphasizes transferable trade-offs and is not anchored to frozen line counts
