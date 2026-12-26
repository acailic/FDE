<!-- en-source: docs/10-概念课程/02-检索与Agent/14-MCP模型上下文协议.md sha256:0667b357182a01324d6e7d9fb5bfb6d1b80d85a415f6d2207e6de4195e5ab542 -->
# 14 · The Model Context Protocol (MCP)

## One-line intuition

**Give LLM applications a "USB-C-style" set of sockets for tools and resources** — hosts and tool servers talk over one standard protocol instead of a private plugin format per model.

---

## Intuition

MCP (Model Context Protocol) is an open protocol that standardizes how AI applications (hosts) connect to external sources of context (tools, resources, prompt templates). The intuition: on the model side there is no need to hard-code a private function format for every SaaS; on the tool side you build an MCP Server once and reuse it across many hosts.

Core concepts (just grasp each one's responsibility):

| Concept | Meaning | Example |
|------|------|------|
| Host | The application that orchestrates the LLM | IDE, desktop assistant, enterprise gateway |
| Client | The connector inside the host that connects to a Server | The MCP client within a session |
| Server | A process/service exposing capabilities | Read-only database access, ticketing, cloud drive |
| Tools | Callable actions | `create_issue` |
| Resources | Readable resources | `doc://policies/hr` |
| Prompts | Reusable prompt templates | A review checklist |

```mermaid
flowchart LR
  Host[Host application + LLM] --> Client[MCP Client]
  Client --> S1[MCP Server A ticketing]
  Client --> S2[MCP Server B knowledge base]
  Client --> S3[MCP Server C calendar]
```

MCP **does not automatically solve permissions and compliance**: what it standardizes is connection and description; the enterprise still has to handle authentication, auditing, HITL, and data-export assessments. Treat it as "a better plug," not "a pass that exempts you from security checks."

---

## Worked example

**Scenario**: an FDE builds an internal assistant for a customer that needs Jira + Confluence + an in-house permission store.

- Wrap the in-house permission retrieval as an MCP Server (resources + retrieval tools)  
- For Jira use an official/community MCP Server, but swap tokens through the enterprise gateway  
- The host records audit logs uniformly: server, tool, args summary, user_id, latency  

**Compared with "pure private function calling"**: private schemas can do the job too; MCP's value lies in **ecosystem reuse and host switchability**. If the customer is locked into a single LLM gateway and has few tools, pushing MCP hard may be over-engineering.

**Failure modes**: vague Server tool descriptions cause calls to go wrong; high-risk write operations exposed directly; local stdio Servers are hard to scale in production — enterprises prefer remote SSE/HTTP Servers + a gateway.

---

## Trade-offs interviewers ask about

**Q: How does MCP relate to function calling?**  
A: Function calling is a model-runtime capability; MCP is a protocol for the runtime-to-tool-ecosystem side. The two usually work together: the host translates MCP tools into the list of tools visible to the model.

**Q: How is it different from LangChain Tool?**  
A: Framework tools are abstractions inside one library; MCP emphasizes a standard across hosts. They can coexist.

**Q: Should every enterprise tool be turned into MCP?**  
A: It depends on reuse and multi-host needs. Core high-risk paths can start as gateway APIs and be wrapped in MCP step by step.

| Trade-off | Private tools | MCP |
|------|----------|-----|
| Go-live speed | Fast | Depends on ready-made Servers |
| Reuse | Low | High |
| Governance | Build your own | You still need your own gateway |

---

## How FDEs use this in the field

Assess whether the customer already has an MCP ecosystem (IDE plugins, internal Servers). On architecture, hold the line that "behind an MCP Server there is still a least-privilege API." For a demo a local Server is fine; for production you must discuss authentication, network segmentation, keys, and auditing.

Write up "adopt MCP or not" as an architecture decision record (ADR): is the context multi-host reuse or a single application?

---

## Related notes in this knowledge base

- Same directory: `08-工具与函数调用`, `26-A2A智能体互操作`, `28-AG-UI协议`  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)

---

## Enterprise deployment shapes

| Shape | Description |
|------|------|
| Local stdio Server | Friendly on dev machines, hard to govern in production |
| Remote Server + gateway | Recommended: authentication, auditing, and rate limiting centralized |
| Internal marketplace | Multiple teams publish Servers; needs review and tiering |

## Description quality is security

If an MCP tool description is written as "you can do anything," the model takes it at face value. Descriptions and annotations should carry permission and side-effect declarations; the gateway then enforces them once more.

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

## References and sources

- Original synthesis: MCP's place and limits in enterprise integration (this note)  
- The official Model Context Protocol specification and documentation (concepts defer to the official docs)  
- MCP integration notes for each host (IDEs/assistants)
