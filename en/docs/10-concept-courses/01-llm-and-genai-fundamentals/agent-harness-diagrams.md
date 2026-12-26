<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/agent-harness图册.md sha256:9827a9179fb20d932027c7d119ed16fbdd975353f5785d2b43401e0f19dc9574 -->
# 33 · Agent Harness diagram catalog (complete)

> This page collects all **62** Agent Harness diagrams, stored in [`docs/assets/agent-harness/`](../../../../docs/assets/agent-harness/) (URL-safe slugs).
> Original Chinese file names are noted under each diagram, and also in [`catalog.json`](https://github.com/VanGong1999/FDE/blob/main/docs/assets/agent-harness/catalog.json) in the same directory.

Companion text: [Agent Harness open-source practice comparison](../../../../docs/10-概念课程/01-LLM与GenAI基础/32-Agent-Harness开源实践对照.md)

---

## 1. The agent loop and message memory

### gen-03-hermes-compression-failure.png

**Hermes compression failure handling: failure is allowed, looping never is**

![Hermes compression failure handling: failure is allowed, looping never is](../../../../docs/assets/agent-harness/gen-03-hermes-compression-failure.png)

<small>Original file name: `生成图片及翻译 (3).png`</small>

---

### gen-08-pi-estimate-no-usage.png

**How Pi estimates a message with no usage data (chars/4, tools, images 4800)**

![How Pi estimates a message with no usage data (chars/4, tools, images 4800)](../../../../docs/assets/agent-harness/gen-08-pi-estimate-no-usage.png)

<small>Original file name: `生成图片及翻译 (8).png`</small>

---

### gen-36.png

**One loop, four names: Pi runLoop / Hermes run_conversation / Codex run_turn / Claude query**

![One loop, four names: Pi runLoop / Hermes run_conversation / Codex run_turn / Claude query](../../../../docs/assets/agent-harness/gen-36.png)

<small>Original file name: `生成图片及翻译 (36).png`</small>

---

### gen-38.png

**One lap of the RunLoop: stream → tool calls → execute → append → repeat**

![One lap of the RunLoop: stream → tool calls → execute → append → repeat](../../../../docs/assets/agent-harness/gen-38.png)

<small>Original file name: `生成图片及翻译 (38).png`</small>

---

### draw-00-agent-loop-reasoning.png

**Deriving the loop: call the model → tools? → execute → append → loop again**

![Deriving the loop: call the model → tools? → execute → append → loop again](../../../../docs/assets/agent-harness/draw-00-agent-loop-reasoning.png)

<small>Original file name: `绘制图片.png`</small>

---

### draw-02-three-roles-growing-list.png

**Three roles, one growing list = the agent's entire memory**

![Three roles, one growing list = the agent's entire memory](../../../../docs/assets/agent-harness/draw-02-three-roles-growing-list.png)

<small>Original file name: `绘制图片 (2).png`</small>

---

### draw-03-call-exec-append-quadratic.png

**One turn = call + execute + append; turn N replays all prior history → cost grows quadratically**

![One turn = call + execute + append; turn N replays all prior history → cost grows quadratically](../../../../docs/assets/agent-harness/draw-03-call-exec-append-quadratic.png)

<small>Original file name: `绘制图片 (3).png`</small>

---

### draw-04-pi-native-toolbox.png

**Pi's native toolbox: seven built-in verbs + MCP as a peer**

![Pi's native toolbox: seven built-in verbs + MCP as a peer](../../../../docs/assets/agent-harness/draw-04-pi-native-toolbox.png)

<small>Original file name: `绘制图片 (4).png`</small>

---

### draw-05-tool-as-job-posting.png

**A tool is a job posting: the model sees only the schema, the code stays behind the curtain**

![A tool is a job posting: the model sees only the schema, the code stays behind the curtain](../../../../docs/assets/agent-harness/draw-05-tool-as-job-posting.png)

<small>Original file name: `绘制图片 (5).png`</small>

---

### draw-09-permission-gate-in-loop.png

**A permission gate wired into the loop: safe tools run free, dangerous tools knock first**

![A permission gate wired into the loop: safe tools run free, dangerous tools knock first](../../../../docs/assets/agent-harness/draw-09-permission-gate-in-loop.png)

<small>Original file name: `绘制图片 (9).png`</small>

---

### draw-21.png

**Two questions about the same message: can it be truncated vs. does it start a turn**

![Two questions about the same message: can it be truncated vs. does it start a turn](../../../../docs/assets/agent-harness/draw-21.png)

<small>Original file name: `绘制图片 (21).png`</small>

---

## 2. Context loop compression

### gen-01-hermes-summary-11-sections.png

**The 11 fixed sections a Hermes summary always contains**

![The 11 fixed sections a Hermes summary always contains](../../../../docs/assets/agent-harness/gen-01-hermes-summary-11-sections.png)

<small>Original file name: `生成图片及翻译 (1).png`</small>

---

### gen-00-hermes-e2e-compression.png

**Hermes end-to-end compression: four cheap steps around one expensive step**

![Hermes end-to-end compression: four cheap steps around one expensive step](../../../../docs/assets/agent-harness/gen-00-hermes-e2e-compression.png)

<small>Original file name: `生成图片及翻译.png`</small>

---

### gen-02-micro-compression-cursor.png

**A single micro-compression: rolling summary + cursor — paying the bill in installments instead of one big pause**

![A single micro-compression: rolling summary + cursor — paying the bill in installments instead of one big pause](../../../../docs/assets/agent-harness/gen-02-micro-compression-cursor.png)

<small>Original file name: `生成图片及翻译 (2).png`</small>

---

### gen-04-pi-vs-hermes-reserve.png

**Two decision timings: Pi reserves a fixed 16384; Hermes reserves proportionally**

![Two decision timings: Pi reserves a fixed 16384; Hermes reserves proportionally](../../../../docs/assets/agent-harness/gen-04-pi-vs-hermes-reserve.png)

<small>Original file name: `生成图片及翻译 (4).png`</small>

---

### gen-06-two-rhythms.png

**Two rhythms: one long pause vs. many short pauses (micro-compression)**

![Two rhythms: one long pause vs. many short pauses (micro-compression)](../../../../docs/assets/agent-harness/gen-06-two-rhythms.png)

<small>Original file name: `生成图片及翻译 (6).png`</small>

---

### gen-07-hermes-trust-provider-tokens.png

**Hermes trusts the real token counts returned by the provider over its own guesses**

![Hermes trusts the real token counts returned by the provider over its own guesses](../../../../docs/assets/agent-harness/gen-07-hermes-trust-provider-tokens.png)

<small>Original file name: `生成图片及翻译 (7).png`</small>

---

### gen-09-pi-token-sources.png

**Where Pi gets its token counts: exact values + tail estimation**

![Where Pi gets its token counts: exact values + tail estimation](../../../../docs/assets/agent-harness/gen-09-pi-token-sources.png)

<small>Original file name: `生成图片及翻译 (9).png`</small>

---

### gen-32.png

**Three answers to a finite context: compression keeps a summary / handoff keeps the goal / subagents keep only the answer**

![Three answers to a finite context: compression keeps a summary / handoff keeps the goal / subagents keep only the answer](../../../../docs/assets/agent-harness/gen-32.png)

<small>Original file name: `生成图片及翻译 (32).png`</small>

---

### gen-37.png

**When to compress: Hermes/Codex check before the call vs. Pi recovers after overflow**

![When to compress: Hermes/Codex check before the call vs. Pi recovers after overflow](../../../../docs/assets/agent-harness/gen-37.png)

<small>Original file name: `生成图片及翻译 (37).png`</small>

---

### draw-19.png

**When Pi compresses: contextTokens > window - 16384**

![When Pi compresses: contextTokens > window - 16384](../../../../docs/assets/agent-harness/draw-19.png)

<small>Original file name: `绘制图片 (19).png`</small>

---

### draw-20.png

**Finding the truncation point backwards: walk back from the newest, accumulating up to keepRecentTokens=20000**

![Finding the truncation point backwards: walk back from the newest, accumulating up to keepRecentTokens=20000](../../../../docs/assets/agent-harness/draw-20.png)

<small>Original file name: `绘制图片 (20).png`</small>

---

### draw-22.png

**Head-middle-tail compression: protect head and tail, summarize only the middle; the tail is roughly 20% of the content at trigger time**

![Head-middle-tail compression: protect head and tail, summarize only the middle; the tail is roughly 20% of the content at trigger time](../../../../docs/assets/agent-harness/draw-22.png)

<small>Original file name: `绘制图片 (22).png`</small>

---

## 3. Memory shapes: Pi / Hermes / OpenClaw

### gen-05-two-memory-forms.png

**Two memory shapes: Pi's 6 sections vs. Hermes's 11 sections**

![Two memory shapes: Pi's 6 sections vs. Hermes's 11 sections](../../../../docs/assets/agent-harness/gen-05-two-memory-forms.png)

<small>Original file name: `生成图片及翻译 (5).png`</small>

---

### gen-10-hermes-memory-user-files.png

**Hermes's two agent-written storage files: MEMORY.md and USER.md**

![Hermes's two agent-written storage files: MEMORY.md and USER.md](../../../../docs/assets/agent-harness/gen-10-hermes-memory-user-files.png)

<small>Original file name: `生成图片及翻译 (10).png`</small>

---

### gen-11-memory-tool-crud.png

**The memory tool does three things: add / replace / delete (short substring matching)**

![The memory tool does three things: add / replace / delete (short substring matching)](../../../../docs/assets/agent-harness/gen-11-memory-tool-crud.png)

<small>Original file name: `生成图片及翻译 (11).png`</small>

---

### gen-12-hermes-post-turn-review.png

**Hermes reviews its own turns: a background fork that never touches the conversation cache**

![Hermes reviews its own turns: a background fork that never touches the conversation cache](../../../../docs/assets/agent-harness/gen-12-hermes-post-turn-review.png)

<small>Original file name: `生成图片及翻译 (12).png`</small>

---

### gen-13.png

**Turn what just happened into a skill: /learn → a new SKILL.md (description ≤60 characters)**

![Turn what just happened into a skill: /learn → a new SKILL.md (description ≤60 characters)](../../../../docs/assets/agent-harness/gen-13.png)

<small>Original file name: `生成图片及翻译 (13).png`</small>

---

### gen-15-notes-lifecycle-prune.png

**Old notes get periodic grooming: 7 days review / 30 days stale / 90 days archived**

![Old notes get periodic grooming: 7 days review / 30 days stale / 90 days archived](../../../../docs/assets/agent-harness/gen-15-notes-lifecycle-prune.png)

<small>Original file name: `生成图片及翻译 (15).png`</small>

---

### gen-16.png

**Who writes memory: Pi manual / Hermes automatic review / OpenClaw background scanning**

![Who writes memory: Pi manual / Hermes automatic review / OpenClaw background scanning](../../../../docs/assets/agent-harness/gen-16.png)

<small>Original file name: `生成图片及翻译 (16).png`</small>

---

### gen-17.png

**One idea at three levels: Pi→Hermes→OpenClaw (recall ↑, complexity ↑)**

![One idea at three levels: Pi→Hermes→OpenClaw (recall ↑, complexity ↑)](../../../../docs/assets/agent-harness/gen-17.png)

<small>Original file name: `生成图片及翻译 (17).png`</small>

---

### gen-18-three-memory-shapes.png

**Three shapes of memory: Pi / Hermes / OpenClaw**

![Three shapes of memory: Pi / Hermes / OpenClaw](../../../../docs/assets/agent-harness/gen-18-three-memory-shapes.png)

<small>Original file name: `生成图片及翻译 (18).png`</small>

---

## 4. Sub-agent orchestration and comparison

### gen-19.png

**Three answers when a task is too big: subagents / relay / an orchestrator fleet**

![Three answers when a task is too big: subagents / relay / an orchestrator fleet](../../../../docs/assets/agent-harness/gen-19.png)

<small>Original file name: `生成图片及翻译 (19).png`</small>

---

### gen-20-where-subagents-run.png

**Where child processes run: the isolation boundaries of Pi/Hermes/Codex/Claude Code**

![Where child processes run: the isolation boundaries of Pi/Hermes/Codex/Claude Code](../../../../docs/assets/agent-harness/gen-20-where-subagents-run.png)

<small>Original file name: `生成图片及翻译 (20).png`</small>

---

### gen-21.png

**Three modes of the subagent tool: single / parallel / chain**

![Three modes of the subagent tool: single / parallel / chain](../../../../docs/assets/agent-harness/gen-21.png)

<small>Original file name: `生成图片及翻译 (21).png`</small>

---

### gen-22.png

**Three modes of the subagent tool (variant on the same theme as gen-21)**

![Three modes of the subagent tool (variant on the same theme as gen-21)](../../../../docs/assets/agent-harness/gen-22.png)

<small>Original file name: `生成图片及翻译 (22).png`</small>

---

### gen-23.png

**A persona file becomes an isolated child process: the parent receives only the result**

![A persona file becomes an isolated child process: the parent receives only the result](../../../../docs/assets/agent-harness/gen-23.png)

<small>Original file name: `生成图片及翻译 (23).png`</small>

---

### gen-24.png

**The implement preset: scout → plan → execute (separate processes, {previous} handed along)**

![The implement preset: scout → plan → execute (separate processes, {previous} handed along)](../../../../docs/assets/agent-harness/gen-24.png)

<small>Original file name: `生成图片及翻译 (24).png`</small>

---

### gen-25.png

**Where child processes run (variant on the same theme as gen-20)**

![Where child processes run (variant on the same theme as gen-20)](../../../../docs/assets/agent-harness/gen-25.png)

<small>Original file name: `生成图片及翻译 (25).png`</small>

---

### gen-26.png

**Where child-process definitions live: Pi YAML / Hermes enum / Codex config layer / Claude's large frontmatter**

![Where child-process definitions live: Pi YAML / Hermes enum / Codex config layer / Claude's large frontmatter](../../../../docs/assets/agent-harness/gen-26.png)

<small>Original file name: `生成图片及翻译 (26).png`</small>

---

### gen-27.png

**Blocking or background: Pi/Codex block and wait vs. Hermes/Claude Code in the background**

![Blocking or background: Pi/Codex block and wait vs. Hermes/Claude Code in the background](../../../../docs/assets/agent-harness/gen-27.png)

<small>Original file name: `生成图片及翻译 (27).png`</small>

---

### gen-28.png

**Blocking or background (variant on the same theme as gen-27)**

![Blocking or background (variant on the same theme as gen-27)](../../../../docs/assets/agent-harness/gen-28.png)

<small>Original file name: `生成图片及翻译 (28).png`</small>

---

### gen-29.png

**Pi keeps delegation out of the core: subagent is only a sample extension**

![Pi keeps delegation out of the core: subagent is only a sample extension](../../../../docs/assets/agent-harness/gen-29.png)

<small>Original file name: `生成图片及翻译 (29).png`</small>

---

### gen-30.png

**The seam where answers come back: a guarded boundary from subagent output into the parent's context**

![The seam where answers come back: a guarded boundary from subagent output into the parent's context](../../../../docs/assets/agent-harness/gen-30.png)

<small>Original file name: `生成图片及翻译 (30).png`</small>

---

### gen-31.png

**An orchestrator driving N Pi instances (experimental): 1 orchestrator to N targets**

![An orchestrator driving N Pi instances (experimental): 1 orchestrator to N targets](../../../../docs/assets/agent-harness/gen-31.png)

<small>Original file name: `生成图片及翻译 (31).png`</small>

---

### gen-33.png

**Three scale-out answers for an oversized task: child processes / handoff / an orchestrator fleet**

![Three scale-out answers for an oversized task: child processes / handoff / an orchestrator fleet](../../../../docs/assets/agent-harness/gen-33.png)

<small>Original file name: `生成图片及翻译 (33).png`</small>

---

## 5. Permission gates, sandboxes, and permission sets

### gen-39.png

**A tool call is allowed only where four sets intersect: user permissions × capability list × policy × ACL**

![A tool call is allowed only where four sets intersect: user permissions × capability list × policy × ACL](../../../../docs/assets/agent-harness/gen-39.png)

<small>Original file name: `生成图片及翻译 (39).png`</small>

---

### draw-06.png

**The permission gate: three outcomes — Allow / Ask / Deny**

![The permission gate: three outcomes — Allow / Ask / Deny](../../../../docs/assets/agent-harness/draw-06.png)

<small>Original file name: `绘制图片 (6).png`</small>

---

### draw-07.png

**The same tool in three run locations: local / SSH / sandbox (the operation-slot abstraction)**

![The same tool in three run locations: local / SSH / sandbox (the operation-slot abstraction)](../../../../docs/assets/agent-harness/draw-07.png)

<small>Original file name: `绘制图片 (7).png`</small>

---

### draw-08.png

**Two layers of defense: the permission gate lowers the odds of trouble + the sandbox limits the blast radius**

![Two layers of defense: the permission gate lowers the odds of trouble + the sandbox limits the blast radius](../../../../docs/assets/agent-harness/draw-08.png)

<small>Original file name: `绘制图片 (8).png`</small>

---

### draw-13.png

**How much freedom to grant: a narrow bridge with exact scripts vs. an open field with a goal**

![How much freedom to grant: a narrow bridge with exact scripts vs. an open field with a goal](../../../../docs/assets/agent-harness/draw-13.png)

<small>Original file name: `绘制图片 (13).png`</small>

---

## 6. SKILL, prompt assembly, and the verification loop

### gen-14.png

**Turn what just happened into a skill (variant on the same theme as gen-13)**

![Turn what just happened into a skill (variant on the same theme as gen-13)](../../../../docs/assets/agent-harness/gen-14.png)

<small>Original file name: `生成图片及翻译 (14).png`</small>

---

### draw-10.png

**buildSystemPrompt() assembles five pieces in order**

![buildSystemPrompt() assembles five pieces in order](../../../../docs/assets/agent-harness/draw-10.png)

<small>Original file name: `绘制图片 (10).png`</small>

---

### draw-11.png

**AGENTS.md lookup walks upward: global first, the closest file takes effect last**

![AGENTS.md lookup walks upward: global first, the closest file takes effect last](../../../../docs/assets/agent-harness/draw-11.png)

<small>Original file name: `绘制图片 (11).png`</small>

---

### draw-12.png

**Skills are paid for in three installments: name and description always loaded → body when triggered → attached files when opened**

![Skills are paid for in three installments: name and description always loaded → body when triggered → attached files when opened](../../../../docs/assets/agent-harness/draw-12.png)

<small>Original file name: `绘制图片 (12).png`</small>

---

### draw-14.png

**Let the skill check its own output: modify → verify → fix; continue only when it passes**

![Let the skill check its own output: modify → verify → fix; continue only when it passes](../../../../docs/assets/agent-harness/draw-14.png)

<small>Original file name: `绘制图片 (14).png`</small>

---

### draw-15-what-is-skill-file.png

**What a skill file is: frontmatter always loaded, body loaded on demand**

![What a skill file is: frontmatter always loaded, body loaded on demand](../../../../docs/assets/agent-harness/draw-15-what-is-skill-file.png)

<small>Original file name: `绘制图片 (15).png`</small>

---

### draw-16.png

**One template, three assembled results: the date/context/skills change**

![One template, three assembled results: the date/context/skills change](../../../../docs/assets/agent-harness/draw-16.png)

<small>Original file name: `绘制图片 (16).png`</small>

---

### draw-17.png

**Assembled, not hard-coded: a tiny fixed identity + dynamic AGENTS.md/date/cwd**

![Assembled, not hard-coded: a tiny fixed identity + dynamic AGENTS.md/date/cwd](../../../../docs/assets/agent-harness/draw-17.png)

<small>Original file name: `绘制图片 (17).png`</small>

---

### draw-18.png

**Assembled, not hard-coded (variant on the same theme as draw-17)**

![Assembled, not hard-coded (variant on the same theme as draw-17)](../../../../docs/assets/agent-harness/draw-18.png)

<small>Original file name: `绘制图片 (18).png`</small>

---

## 7. Persistence, rollback, and reliability

### gen-34.png

**What the process leaves on disk when it ends: Pi JSONL / Hermes state.db / Codex files+cache / Claude JSONL**

![What the process leaves on disk when it ends: Pi JSONL / Hermes state.db / Codex files+cache / Claude JSONL](../../../../docs/assets/agent-harness/gen-34.png)

<small>Original file name: `生成图片及翻译 (34).png`</small>

---

### gen-35.png

**The ticket nobody redeems: a coat-check style crash leaves an invalid session**

![The ticket nobody redeems: a coat-check style crash leaves an invalid session](../../../../docs/assets/agent-harness/gen-35.png)

<small>Original file name: `生成图片及翻译 (35).png`</small>

---
