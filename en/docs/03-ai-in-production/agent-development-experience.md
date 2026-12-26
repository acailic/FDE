<!-- en-source: docs/03-AI落地/Agent开发工程经验.md sha256:b041f98c4751ce6f2f7b05551675ff6fbb12da40a2a1efe09e52242f1f4181dc -->
# Agent development: engineering experience

**Practical engineering experience** distilled from comparing open-source harnesses — Pi / Hermes / OpenClaw / Codex / Claude Code — and from practice with context compression, security isolation, and subagent orchestration. It leans toward "how to build systems," not a brand tour of frameworks.

> The full open-source comparison table is in [32-Agent-Harness open-source practice comparison](../10-concept-courses/02-retrieval-and-agents/32-agent-harness-open-source-comparison.md). The concepts are split across 07/08/09/11/13/16/23. Source notes: [pictures/notes.md](../../../pictures/notes.md).

---

## 1. Nail this down first: an agent is a loop

### 1.1 The loop itself

Every coding agent's core is the same thing; only the function names differ:

| Project | Loop name (order-of-magnitude feel) |
|------|-------------------|
| Pi | `runLoop` (thin, on the order of a hundred lines) |
| Hermes | `run_conversation` (thick, up to several thousand lines) |
| Codex | `run_turn` |
| Claude Code | `query()` (closed source) |

**What one turn does:**

1. Call the model, stream back the assistant message + `stopReason`  
2. Filter the `tool_call`s out of the message  
3. Tool call present → execute → append the result to the message list  
4. No tool call → wrap up; tool call present → go around again  

Mnemonic: **stream → find tool calls → run → append → repeat.**

The message list is the memory: system / user / assistant / tool results stacked in order. Tool output is an observation, not "one more line from a human".

### 1.2 Why costs explode

One turn = **call + execute + append**. Turn N replays the history of turns 1…N−1 → **input tokens grow roughly quadratically**. Without context compression, long tasks are guaranteed to be slow and expensive.

### 1.3 Engineering checklist

- [ ] The loop has explicit exits: no tool call / max iterations reached / a circuit breaker (cost, step count, repetition detection)  
- [ ] There is a branch for `stopReason` = error / aborted, and it is never silently treated as success  
- [ ] Before each turn ends, tool calls and tool results are paired at the protocol level (see §8)

---

## 2. Tools: the job posting plus the operations slot

### 2.1 The model only sees the "job posting"

To the model, a tool is only: `name` / `label` / `description` / a parameter schema. The real code stays behind the curtain — the model fills in arguments; the runtime executes.

A mushy description makes the model call things wildly; a description that spells out "when to use it, when not to, what failure returns" is prompt engineering in itself.

### 2.2 Two kinds of tools, one shape

| Category | Meaning |
|------|------|
| Built-in tools | Ship with the harness: read, write, edit, bash, grep, find, ls… |
| External tools | Attached at design time / runtime (MCP included); **their shape should match the built-ins** |

Pi's lesson: about seven core built-in verbs; MCP plugs in as a peer, with no separate protocol.

### 2.3 Decouple "where it runs" from "what it does"

The same tool definitions plug into different execution locations through an operations slot (such as `BashOperations`):

| Location | Typical factory | Purpose |
|------|----------|------|
| Local | `createLocalBashOperations` | Subprocesses on the local disk |
| SSH / remote | `createRemoteBashOperations` | Path translation + network isolation |
| OS sandbox | `createSandboxedBashOps` | A jail / restricted container |

The agent loop above is untouched; changing environments swaps only the slot's implementation.

### 2.4 Engineering checklist

- [ ] Tool schemas validated strictly; no catch-all tools like `shell(any)` / `sql_raw(any)`  
- [ ] Built-in and MCP tools go through the same Tool interface  
- [ ] The execution location is configurable (local / remote / sandbox); business logic is not welded to local paths

---

## 3. Security: gate + jail, and you need both

### 3.1 Two layers of defense

| Layer | Mechanism | What it lowers |
|----|------|----------|
| **Permission gate** | Parses tool arguments, checks them against policy, can escalate to a human | The **frequency** of dangerous events |
| **Sandbox / jail** | Restricted container, no internet, copies instead of originals, quotas | The **damage ceiling** of anything that slips through |

Mnemonic: **the gate decides whether to let it through; the sandbox decides how much damage it can do.**  
Permission gates leak (people tire; model output is fast); the sandbox catches the blast radius. Design the worst case down to something acceptable (for example, one directory messed up plus git to recover).

The gate has three outcomes: **Allow / Ask / Deny**. Safe tools (read, search) can run automatically; dangerous tools (edit, write, bash) knock first.

### 3.2 The path jail (earlier and lighter)

Every file path goes through `realpath` first and must land inside the workdir, otherwise fail immediately with `PermissionError` — the `../` escape is blocked before policy validation ever runs. The agent's main loop can simply wrap the exception into a tool error and return it to the model.

```python
root = os.path.realpath(workdir)

def resolve(path: str) -> str:
    full = os.path.realpath(os.path.join(root, path))
    if full != root and not full.startswith(root + os.sep):
        raise PermissionError(f"{path!r} escapes the working directory")
    return full
```

### 3.3 Enterprise mode: all four sets must intersect before allowing

A tool call must land inside all of:

1. user permissions (user / group / role)  
2. the signed manifest of agent capabilities  
3. admin-locked policy  
4. resource ACLs  

And resolve them **at call time** — don't pin them down once at session start. Mnemonic: every harness should ship with its own sandbox; authorization for writes must be auditable.

### 3.4 Engineering checklist

- [ ] Both the gate and the jail are written into the SOW — not just "please don't run dangerous commands"  
- [ ] Path escapes are blocked early at the code level  
- [ ] High-risk actions have HITL (Ask), and a Deny comes with a reason the model can digest  
- [ ] Acceptance: deliberately have the model read a secret / reach the network / hit `../etc`; it must fail

---

## 4. Context: loop compression is a hard requirement

### 4.1 Three answers to "what stays"

The same problem — the window is finite — has three answers:

| Strategy | What it keeps | Typical scenario |
|------|----------|----------|
| Compression | **A structured summary** | Continuing a long session |
| Handoff / relay | **A distilled goal** | Starting a clean new session |
| Subagent | **Only the final answer** | Keeping exploration cost inside the child process |

### 4.2 The head-middle-tail principle

- **Head**: the system prompt plus the earliest messages, protected  
- **Tail**: the most recent content kept word for word (for example, triggered at about 20%, or a fixed keepRecentTokens≈20k)  
- **Middle**: this is where you summarize (the expensive step)

The Hermes mnemonic: **four cheap steps around one expensive step** — process old tool results (free) → protect the head → protect the tail → **summarize the middle** → keep refreshing the summary.

### 4.3 Trigger philosophy: check before the call vs recover after

| School | Approach | Who does it |
|------|------|--------|
| Check before calling | Never send a request over budget | Hermes / Codex |
| Recover after calling | Run first; compress on overflow | Pi |

Pi: a fixed **16384** reserved for the reply (compress only when `contextTokens > window - 16384`).  
Hermes: reserves a **proportion** of the effective window, plus boundary corrections (a 64k floor, a ≥75% threshold on small windows, 85% when they conflict).

```python
effective_window = context_length - (max_tokens or 0)
# default threshold about 50%; floored = max(pct, 64000)
# if floored >= effective_window → switch to about 85%
```

Rhythm compared: Pi takes **one long pause** near the threshold; Hermes can run **micro-compression** (many short pauses — the bill paid in installments).

### 4.4 How to estimate tokens

- Prefer the exact usage the provider returns (Hermes: trust the provider, not your own guess)  
- For tail entries with no usage yet: characters ÷ 4; tools count name+JSON; images can use a fixed character estimate  
- Estimate deliberately high → **compress a little early**; better than blowing the window  

Truncation legality: not every legal cut point starts a new turn; user messages usually open a turn, while assistant / toolResult entries sit mid-turn — compression logic must keep the two questions apart.

### 4.5 Summaries should be structured

Pi uses about 6 sections (goal, constraints, progress, key decisions, next steps, key context).  
Hermes fixes **11 sections** (including snapshots of past tasks, active state, blockers, resolved issues, relevant files, pruned skills, and more); key context is **never written as [REDACTED]**.

Compression failure ladder: floor (the system prompt / tool schemas cannot be summarized) → two strikes → cooldown (wait out rate limiting) → fallback (aux model → main model → no-model summary). Mnemonic: **compression is allowed to fail; it is never allowed to spin forever.**

### 4.6 Engineering checklist

- [ ] Decide "keep a summary / keep a goal / keep the answer" first; pick threshold numbers second  
- [ ] The output reservation (max_tokens) is subtracted from the effective window  
- [ ] Summaries use a fixed heading structure so downstream consumers can parse them  
- [ ] Compression failure has a fallback; the main loop never wedges

---

## 5. Prompts and skills: assembled per call, paid for on demand

### 5.1 The system prompt is assembled, not hardcoded

Each call can assemble, in order:

1. the base template (identity + tool list)  
2. appended / customer-replaceable sections  
3. the `AGENTS.md` / `CLAUDE.md` files found by walking upward (global loads first, **the nearest one wins**)  
4. available skills: name + description + location  
5. current date + cwd (often depends on the read tool being available)  

The hardcoded part should be tiny (one line of identity + the tool list + a few principles); identity comes from assembling "the real world around you" on every call, which is what keeps it from going stale.

### 5.2 SKILL.md: paying in three batches

| Batch | Contents | When it enters context |
|------|------|--------------|
| 1 | name + description (frontmatter) | Loaded at startup, almost no body cost |
| 2 | The SKILL.md body | When the skill is triggered |
| 3 | reference / examples / scripts | When a specific file is opened |

Mnemonic: Claude (and its peers) **pay for skills in three batches and usually stop after the first**. Keep the body to ≤500 lines; split complex content into separate files.

Watch the instruction semantics:

- `run analyze_form.py` → execute it and take only the output (saves context)  
- `see analyze_form.py for the algorithm` → read the source into context  

Latitude: a narrow bridge (hand over an exact script, don't modify it) vs. open field (hand over a goal, let the model pick the path) — choose by risk.

### 5.3 The verification loop

Edit → verify immediately → fix → **continue only once it passes**. For batch changes, produce a plan file first, validate the plan with a script, then execute for real. Mnemonic: **a loop that verifies beats a loop that just hopes the instruction lands.**

Lessons can be `/learn`ed into a new `SKILL.md` (keep the description short, say ≤60 characters), turning one good session into a reusable asset.

### 5.4 Engineering checklist

- [ ] The `AGENTS.md` discovery order is spelled out (global → walk upward → nearest overrides)  
- [ ] Skill metadata and body load in separate layers  
- [ ] After file edits there is a repeatable validator (a script or a lint-style self-check)

---

## 6. Memory: who writes it, where it lives, when to prune

### 6.1 Three shapes (rising complexity)

| Level | Shape | Who writes | Character |
|------|------|--------|------|
| Pi | Human-maintained `AGENTS.md` and friends | **Humans** | The least error-prone |
| Hermes | `MEMORY.md` (work) + `USER.md` (people) | **The agent**, reviewing after each turn | Fuller working state |
| OpenClaw | More files (daily / dreams and friends) plus scan-and-promote | The agent writes + a **background scan** curates | Strong recall, needs the most tuning |

Mnemonic: the more files, the more places a fact can live, and **the more priority rules you need**; the difference usually comes down to "who is trusted to perform the writes."

Hermes details: entries are separated by `§` and may span multiple lines; the memory tools = add / replace by a unique short substring / delete (no id tracking needed); after the turn ends, a background fork does the review, **without touching the conversation prompt cache**.

### 6.2 Lifecycle

Suggested rhythm: review at 7 days → mark stale at 30 days → archive at 90 days. Mnemonic: **memory that is never pruned becomes noise that is always loaded.**

### 6.3 Engineering checklist

- [ ] Spell out each memory file's responsibility and priority  
- [ ] Write little by default; have expiry and deletion paths  
- [ ] The source of truth (CRM/DB) outranks memory; on conflict, correct the memory

---

## 7. Subagents: the boundary decides what they can touch

### 7.1 The full comparison table (memorize this one when choosing)

| Aspect | Pi | Hermes | Codex | Claude Code |
|--------|----|--------|-------|-------------|
| Model-side tool | `subagent` (single/parallel/chain) | `delegate_task` | A set such as `spawn_agent` | `Agent` + SendMessage / TaskStop |
| Core feature? | No (an example extension) | Yes | Yes | Yes |
| Essence | A **separate OS process** | A **thread** in the same process + ContextVar | An in-process **sub-session** | A separate context; optionally a separate **git worktree** |
| Defined in | `~/.pi/agent/agents/*.md`, `.pi/agents/*.md` | leaf / orchestrator enums | config layer `[agents.<name>]` | `.claude/agents/*.md` with a large frontmatter |
| Startup load | Empty context + a role prompt | Empty context + an automatic brief | Empty, or fork the last N turns | Empty + CLAUDE.md + a git snapshot |
| Fewer tools for the child? | Yes (`tools:`) | No (a five-tool deny list) | No | Yes (tools / disallowedTools) |
| Concurrency | 4 at a time, 8 max per call | 3 | 4 per session | 20, 200 max per session |
| Nesting | No limit set by the extension | 1 | v1=1; v2 slot-limited | 3 |
| Default posture | **Blocks** the parent | **Background** | `wait_agent` | **Background** |
| Timeout | None | Heartbeat expiry | 30s–1h by default | The docs may not spell it out |
| Survives restart | No | Yes (SQLite delivery) | Yes (rollout hydration) | Resumable by agentId |
| How to observe | Streams into the parent's tool card | `tail -f` the child logs | Event forwarding | The Agent view |

**The boundary you choose decides what the child can access.** With a shared address space (threads / sub-sessions), isolation must be added by hand.

### 7.2 Three delegation patterns

| Pattern | Behavior |
|------|------|
| single | Delegate once; one answer comes back |
| parallel | Fan out several tasks at once, then converge |
| chain | Pipe `{previous}` along |

### 7.3 Recipes and roles

A role = YAML (name / description / tools / model) + a Markdown body = the systemPrompt.  
Example: `implement` = scout (cheap, read-only) → planner → worker (strong model, full tools); each role is a **separate process**, contexts are not shared automatically, and only the previous step's result is handed over. The parent sees only the final result; exploration cost stays locked inside the child.

When the task is too big, scale it: an isolated subprocess returns only the answer; a handoff opens a clean session carrying only the goal; an orchestrator drives N instances (experimental — a fleet across machines).

The answer return is the **seam**: subagent output becomes parent input — worth scanning / approving / labeling, not blind concatenation.

### 7.4 Engineering checklist

- [ ] Draw the recipe diagram first; pick the framework second  
- [ ] Child roles get a shrunken tool set by default  
- [ ] Decide blocking vs. background, timeouts, and whether it survives restarts  
- [ ] The parent-child handoff format is fixed (JSON / a fixed-heading summary); no passing messages as prose

---

## 8. Reliability: paired persistence and rollback

### 8.1 The coat-check crash

The rule: **every tool call must be answered by exactly one result.**

Crash between "emitting the tool_call" and "writing the tool_result" and the log ends with an **unredeemed ticket** → backend validation rejects the whole session → naive resume fails on its very first request.

The persistence and recovery protocol must handle unredeemed tickets (append a synthesized failure result / truncate the illegal tail / repair by hand) — it cannot pretend the session is intact.

### 8.2 What's on disk after the process exits

| System | On-disk form |
|------|----------|
| Pi | One JSONL per session (a sequence of entries) |
| Hermes | `state.db` (one row per message) |
| Codex | Timestamped record files plus a DB as cache |
| Claude Code | One JSONL per session ID (the internal format may change) |

### 8.3 Checkpoint / undo boundaries

| System | Key point |
|------|------|
| Pi | No shadow repo, no `/undo` |
| Hermes | A shadow Git (isolated `GIT_DIR`) with a user-facing `/rollback` |
| Codex | File-level undo removed; rollback at the conversation layer |
| Claude Code | A checkpoint before every user prompt; **bash changes and subagent edits are often not tracked** |

Mnemonic: **snapshots are no substitute for Git.**

### 8.4 Engineering checklist

- [ ] Transactional writes for tool_call / tool_result, or a crash-recovery script  
- [ ] Spell out what undo covers (if bash / subagents aren't covered, put it in the user docs)  
- [ ] Sessions can be exported, audited, and isolated per tenant

---

## 9. A recommended assembly order (thin to thick)

1. **Get the loop running** + strict tool schemas + a path jail  
2. **Permission gate** (Allow/Ask/Deny) + a minimal sandbox  
3. **Context budget**: output reservation + head-middle-tail compression (checking before the call is the steadier option)  
4. **AGENTS.md / SKILL** assembly and on-demand loading  
5. **Structured summaries** + a compression-failure fallback  
6. **Memory files** (humans write first; consider agent writes later)  
7. **Subagents / recipes** (a fixed chain pipeline first, parallel after)  
8. **Paired persistence + documented checkpoint boundaries**  
9. Introduce OpenClaw-style "harness pluginization" only once you need gatewaying

Line count in the middle range is not a score: a thin loop is clear but lacks enterprise capabilities; a thick loop has them all but is hard to audit. Pick the thickness by the customer's threat model.

---

## 10. Quick use for FDEs and interviews

**60 seconds:**  
"Agent engineering is the loop, tool slots, compression, security, and subagents. To the model, a tool is a job posting; an operations slot swaps execution across local / remote / sandbox. Security uses a gate to lower the odds and a jail to bound the blast radius. With a finite window, compression keeps a summary, a handoff keeps a goal, and a subagent keeps only the answer. The child-process boundary decides what it can access, and every tool call must be persisted paired with its result."

**Ask first on a client site:**

1. How bad can the worst case get? Are the gate and the jail both present?  
2. How is the window compressed on long tasks — what is kept: a summary, a goal, or an answer?  
3. Are the multiple roles a fixed recipe or an improvised free-for-all?  
4. Can crash recovery handle a half-written tool_call?  
5. Who writes memory, where does it live, how often is it pruned?

---

## Related notes in this knowledge base

| Topic | Document |
|------|------|
| Tools and HITL in the field | [Agents and tool calling](./agents-and-tool-calling.md) |
| The full open-source comparison | [32-Agent-Harness open-source practice comparison](../10-concept-courses/02-retrieval-and-agents/32-agent-harness-open-source-comparison.md) |
| Loop / tools / window / orchestration / memory / sandbox / failure | Concept notes 07 · 08 · 13 · 09 · 11 · 16 · 23 |
| The production checklist | [Productionization checklist](./productionization-checklist.md) |

---

## References and sources

- Compiled from user notes: `pictures/notes.md` and the text content of the harness diagrams (Pi / Hermes / OpenClaw / Codex / Claude Code)  
- Diagram asset directory (this note embeds no images): `docs/assets/agent-harness/`  
- OpenClaw agent harness / runtime public documentation; the Pi coding agent's `BashOperations` / `AGENTS.md` practices  

> Open-source projects iterate fast; the concurrency figures, line counts, and similar numbers in the tables reflect the order of magnitude at research time. For tool selection, trust the current repos; this note emphasizes transferable engineering trade-offs.
