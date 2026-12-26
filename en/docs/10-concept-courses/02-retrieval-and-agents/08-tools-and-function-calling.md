<!-- en-source: docs/10-概念课程/02-检索与Agent/08-工具与函数调用.md sha256:feb07b9c1293d4aded948853eaa19b21dfd867575b2697987c197505c1597eed -->
# 08 · Tools and function calling

## One-line intuition

**Have the model output the function name and arguments to call, and let your runtime actually execute them** — the model chooses, the system lands it safely.

---

## Intuition

Function calling (tool use) is the standard interface between the model and the outside world: you register a set of tools with the model as JSON Schemas (names, descriptions, parameter types and constraints), and the model returns structured call requests when needed instead of pretending it has "already looked it up in the database".

The key layering:

| Layer | Responsibility | Never delegate to the model |
|----|------|----------------|
| Model | Choose tools, fill arguments, interpret results | Holding production keys and doing as it pleases |
| Tool gateway | Authentication, authorization, rate limiting, schema validation | — |
| Business API | The real reads and writes | — |

```mermaid
sequenceDiagram
  participant U as User
  participant M as Model
  participant G as Tool gateway
  participant A as Business API
  U->>M: Question
  M->>G: tool_call(name,args)
  G->>G: Auth / validate / rate-limit
  G->>A: Execute
  A->>G: Result
  G->>M: tool_result
  M->>U: Final answer
```

A good tool description is prompt engineering in itself: state clearly when to use it, when not to, the units of each parameter, and what is returned on failure. Bad descriptions make the model call the wrong tool or miss the right one.

Failure modes (frequent): wrong parameter types, missing required fields, hallucinated tools that don't exist, ignoring tool errors and fabricating onward, truncated JSON. Countermeasures: strict schemas, repairable retries, returning error messages to the model **in structured form**, and escalating to a human after N attempts.

---

## Worked example

**Example tool definitions (conceptual)**:

- `get_order(order_id: string)` — read-only; `order_id` matches `^ORD-\d{8}$`  
- `create_draft_ticket(title, body)` — L1 write; returns draft_id  
- `refund(order_id, amount)` — L2; the gateway ignores model-initiated direct execution and accepts only an "approved token"  

**A successful trace**: the user asks about an order's shipping → the model calls `get_order` → the gateway verifies identity so the user can only see their own orders → the JSON comes back → the model summarizes in natural language and gives the tracking number.

**A failed trace**: the model fills `amount` with the string `"fifty"` → the gateway returns 400 with `error_code=INVALID_TYPE` → the model fixes the argument and retries, or asks the user.

**Parallel calls**: independent read-only tools can run in parallel to shorten a turn; dependent ones must be serial (check the balance before paying).

---

## Trade-offs interviewers ask about

**Q: Are more tools always better?**  
A: No. Too many tools invite wrong selections; bundle them by scenario, or let a router pick the tool set first.

**Q: Should you let the model write SQL or scripts?**  
A: By default, do not open arbitrary code execution. Text-to-SQL needs a read-only account, table allowlists, row-level permissions, and auditing (see note 30).

**Q: How do you do function calling with streaming output?**  
A: Buffer tool calls until they are complete, then execute; you can send the user a "looking up your order…" status first so a half-finished JSON never shows.

| Trade-off | Loose | Tight |
|------|----|----|
| Parameter validation | Trust the model | Gateway JSON Schema |
| Write operations | Automatic | HITL + idempotency key |
| Errors | Swallowed | Fed back to the model, structured |

---

## How FDEs use this in the field

In the field, review the "tool list" as product surface area: every tool gets a clear tier, idempotency, timeout, and audit fields. Demo-only super-tools are banned from mainline code.

Align with the security team: token delegation on behalf of the user (user identity flows downstream), secrets only in the gateway, outbound allowlists. The eval set must include three classes: "should not have called a tool", "missing arguments", "downstream 500".

---

## Related notes in this knowledge base

- Same directory: `07-AI-Agent与工具使用`, `14-MCP模型上下文协议`, `18-权限感知RAG`, `30-Text-to-SQL`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interviews: `17.工具调用失败.md`, `18.JSON破坏模式问题.md`

---

## Schema design checklist

- Stable names, clear verbs: `get_order` beats `do_it`  
- Enumerate parameters; as few free-form strings as possible  
- Put counter-examples in the description: "Do not use this tool to look up other users' orders"  
- Response bodies include `error_code` and a recovery suggestion  
- Paginate large results with `page_token` so one response can't blow up the context window  

## Idempotency and retries

Write tools must support idempotency keys (generated by the client). Gateway retries are allowed only for explicitly idempotent or read-only calls. On the model side, an unconstrained "if it failed, call again" produces duplicate tickets and duplicate refunds.

---

## Practice and self-check

After reading this note, try answering with your own project:

1. If you don't build this capability, what are the failure modes?  
2. What components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency interact?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking articles.

---

---

## Going deeper: a tool is a job posting to the model (harness diagrams)

The model only sees name / description / schema; the implementation stays behind the curtain. Built-in tools and MCP external tools should share one shape. Execution locations (local / SSH / sandbox) plug in and out through an operations slot, and the upper loop doesn't change.


### Tool shape and where it runs

![A tool is a job posting: the model only sees the schema, the code stays behind the curtain](../../../../docs/assets/agent-harness/draw-05-tool-as-job-posting.png)

*A tool is a job posting: the model only sees the schema, the code stays behind the curtain*

![Pi's native toolbox: seven built-in verbs + MCP as a peer](../../../../docs/assets/agent-harness/draw-04-pi-native-toolbox.png)

*Pi's native toolbox: seven built-in verbs + MCP as a peer*

![The same tool in three execution locations: local / SSH / sandbox (the operations-slot abstraction)](../../../../docs/assets/agent-harness/draw-07.png)

*The same tool in three execution locations: local / SSH / sandbox (the operations-slot abstraction)*

For the security side — permission gates and sandboxing — see [agent sandboxing and execution isolation (note 16)](../08-ai-security-privacy-and-governance/16-agent-sandboxing-and-execution-isolation.md).


## References and sources

- Original synthesis: the layered responsibilities of function calling and enterprise failure modes (this note)  
- Official tool-use documentation from OpenAI, Anthropic, and other vendors  
- For the dedicated MCP note, see `14-MCP模型上下文协议`
