<!-- en-source: docs/10-概念课程/02-检索与Agent/28-AG-UI协议.md sha256:1f531b50197e1981bfab9157d4c206ac25e5359262378e37318c37d10c162726 -->
# 28 · The AG-UI protocol (Agent–User Interaction)

## One-sentence intuition

**The agent ↔ user interface needs a dedicated event protocol** — streamed text is only one of the events; tool progress, HITL approvals, sub-agents, interrupts, and usage all have to reach the frontend in typed, debuggable form.

---

## Intuition

Request/response REST chat APIs assume 'one question, one answer'. Real agents are **long-running, partially complete, interruptible**: they may call three tools first, ask you midway to approve a refund, then stream out an explanation of the policy. Without a standard event layer, every project hand-rolls its own WebSocket JSON; the frontend can't reuse it, and production incidents are hard to reconstruct.

**AG-UI (Agent–User Interaction Protocol)** is an open, event-driven-oriented specification (driven by the CopilotKit team, with integrations for several agent frameworks): it connects 'any agent backend' to 'any user-facing application'. Transport can be SSE / WebSocket / webhooks and more; the core is a **typed event stream**, not a binding to any one UI.

The division of labor with adjacent protocols (memorize this for interviews):

| Layer | Protocol | What it solves |
|----|------|----------|
| Agent ↔ tools/data | **MCP** | Reaching down to tools and resources |
| Agent ↔ Agent | **A2A** | Lateral collaboration, cross-organization delegation |
| Agent ↔ user application | **AG-UI** | Pushing state and interaction up to the UI |
| Generative UI widgets | **A2UI** (don't confuse with AG-UI) | The agent delivers renderable component descriptions |

AG-UI 1.0 (public materials) emphasizes: a stable event spec anchored on JSON Schema, multi-SDK generation, sub-agents, metadata, multimodal tool results, **interrupt**, token usage, and more, while keeping bidirectional compatibility with 0.x.

Typical event families (conceptual; names evolve with the spec):

| Category | Examples | What the user perceives |
|------|------|----------|
| Lifecycle | run started / finished | Whether the session is running |
| Text stream | text delta | Lower perceived latency |
| Tools | tool call / result | 'Looking up your order' |
| HITL | interrupt / approval | Approval card, adjust parameters |
| State | state snapshot / delta | Form drafts can be restored |
| Observability | usage / error | Cost and troubleshooting |

```mermaid
sequenceDiagram
  participant UI as User app
  participant C as AG-UI Client
  participant AG as Agent runtime
  UI->>C: RunAgentInput
  C->>AG: start run
  AG-->>C: tool_call / text_delta
  C-->>UI: render timeline and streamed text
  AG-->>C: interrupt(approval)
  UI->>C: user approves
  C->>AG: continue
  AG-->>C: run_finished + usage
```

---

## Worked example

**Scenario: enterprise refund agent (React + any backend)**

1. The frontend submits `RunAgentInput` (messages, tool definitions, session id) through an AG-UI-compatible client 
2. Receiving `tool_call:get_order` → skeleton screen + tool timeline  
3. Streaming the policy explanation (`text_delta`)  
4. An `interrupt` pops up an approval card with the amount/risk summary (not asking the user to type 'yes' into the chat)  
5. Continue after approval; `usage` is written to the audit trail; on failure it can go `cancelled` with a replayable snapshot preserved  

**Failure mode to compare against**: pushing only the final Markdown — 30 seconds of silence, approvals via natural language, and a frontend that can't tell 'thinking' from 'dead'.

**Security**: redact tool parameters inside events; approval cards show only the fields a human should see; HITL decisions go to the audit trail, not into the injectable free-text history as the single source of truth.

---

## Trade-offs interviewers ask about

**Q: How is this different from 'opening an SSE and pushing tokens'?**  
A: SSE is transport; AG-UI is a **semantic event model** (tools, interrupts, state, usage). You can roll a lightweight schema yourself, but in the interview you must lay out the event families, not just say 'we stream too'.

**Q: Do you have to adopt CopilotKit?**  
A: No. The protocol is open; CopilotKit is a first-class client. If the customer already has a design system, adopt just the event contract and build your own components.

**Q: How do you present it when MCP/A2A show up at the same time?**  
A: Draw the three-layer table: MCP down, A2A sideways, AG-UI up. In FDE delivery all three often appear in one architecture diagram.

| Trade-off | Proprietary WebSocket | AG-UI-style event protocol |
|------|----------------|------------------|
| Go-live speed (single project) | Fast | Medium |
| Frontend reuse across projects | Poor | Good |
| HITL / observability | Rots easily | Can be standardized |
| Vendor lock-in | You lock yourself in | Spec is portable |

---

## How FDEs use this in the field

- At the product + frontend kickoff, lock the **event list and the HITL points** first, then pick the framework.  
- Minimum POC: streamed text + a tool timeline + one approval interrupt.  
- Wire `usage` and `run_id` into the existing observability stack (aligned with the 'AI observability' note).  
- Mobile and accessibility: approvals must not rely on hover alone; long-running tasks must be resumable to the foreground via a snapshot.  
- Don't verbally mix up AG-UI with Google's **A2UI** (generative UI descriptions) — the interviewer will follow up on it.

---

## Related notes in this knowledge base

- Same directory: [14-MCP model context protocol](./14-mcp-model-context-protocol.md), [26-A2A agent interoperability](./26-a2a-agent-interoperability.md), [20-bounded autonomy and human in the loop](./20-bounded-autonomy-and-hitl.md), [16-ReAct loop](./16-react-loop.md)  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Production: [AI system observability](../04-production-system-design/06-ai-system-observability.md)

---

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| AG-UI overview (CopilotKit Docs) | https://docs.copilotkit.ai/ag-ui/introduction | Protocol positioning and the three-layer comparison |
| AG-UI 1.0 announcement | https://www.copilotkit.ai/blog/introducing-ag-ui-1-0 | Stable spec, interrupt, usage |
| ag-ui-protocol/ag-ui | https://github.com/ag-ui-protocol/ag-ui | Entry point to the open-source implementation |
| This note | — | Original synthesis: the trade-offs of event-driven UI in FDE field work |
