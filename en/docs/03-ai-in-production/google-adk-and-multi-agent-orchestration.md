<!-- en-source: docs/03-AI落地/Google-ADK与多Agent编排.md sha256:bfcfb2767455f30c72b244ebdb2bc3e73ff63f211e1f12ce66d05eb8840eee54 -->
# Google ADK and multi-agent orchestration

> Compiled from Awesome FDE, "Multi-Agent Orchestration with Google ADK".  
> Product and console branding evolves (the source's common names are kept, with formerly noted); the official documentation is authoritative.

FDEs are the bridge between "frontier research" and "production-grade deployment". Google's **Agent Development Kit (ADK)** is an open-source, code-first multi-agent framework that treats agent development as **software engineering**: modular, hierarchical, deterministically controllable.

---

## 1. ADK core primitives

| Concept | Meaning |
|------|------|
| **Multi-agent by design** | Hierarchically compose specialized agents (e.g., a Manager delegating to a Researcher / Coder) |
| **The A2A (Agent2Agent) protocol** | An open standard: agents discover and talk to each other over a consistent HTTP interface |
| **Model-agnostic** | Optimized for Gemini, and can also reach GPT / Claude / Mistral and more via LiteLLM |
| **Deployment** | Integrates with the Gemini Enterprise Agent Platform / Agent Runtime (formerly Vertex AI Agent Engine and friends) for managed scaling |

Repos and docs: https://github.com/google/adk-docs , https://github.com/google/adk-python  

For the production default, borrow this knowledge base's principle: if a fixed workflow can handle it, hold back the unlimited autonomy — see [Agents and tool calling](./agents-and-tool-calling.md).

---

## 2. The Agents CLI (a lifecycle tool)

The Awesome write-up records: **Agents CLI** (Alpha), released at Google Cloud Next '26 (around 2026-04-22), aimed at the ADK-on-GCP lifecycle: scaffold → eval → deploy → publish → observability.

It does **not** replace coding tools such as Cursor or Claude Code; it is a set of **skills** that a coding agent discovers automatically, turning it into an "ADK expert". It can also run standalone in a terminal.

| Skill (conceptual name) | Coverage |
|-----------------|------|
| workflow | Lifecycle orchestration, upholding code rules, model selection |
| scaffold | create/enhance/upgrade; DESIGN_SPEC, tests, and eval sets |
| adk-code | API patterns for agents, tools, callbacks, state, and orchestration |
| eval | Datasets, LLM-as-judge, tool-trajectory scoring |
| deploy | Agent Runtime / Cloud Run / GKE; accounts, secrets, rollback |
| publish | Register with Gemini Enterprise / Agent Registry |
| observability | Cloud Trace, prompt logs, BigQuery analytics, third-party APM |

**Value for FDEs**: it closes the "local prototype → cloud production" gap that used to be bridged by hand-assembling `gcloud` + Terraform + CI.

Example commands (defer to the official Getting Started; versions will change):

```bash
uvx google-agents-cli setup
agents-cli create finance-agent -y --deployment-target agent_runtime
cd finance-agent
agents-cli eval run
agents-cli deploy
agents-cli publish gemini-enterprise
```

Requirements at a glance: Python 3.11+, `uv`, Node (to install the skills); gcloud / Terraform optional for deployment; platforms macOS/Linux/WSL2.

Documentation entry points:

- https://google.github.io/agents-cli/guide/getting-started/  
- https://github.com/google/agents-cli  
- Launch post (cited by Awesome): https://developers.googleblog.com/agents-cli-in-agent-platform-create-to-production-in-one-cli/  

---

## 3. The enterprise RAG blueprint (through a GCP lens)

1. **Ingestion**: parse complex PDFs/tables with LlamaParse and friends  
2. **Grounding / managed retrieval**: managed RAG such as Agent Search (formerly the Vertex AI Search product line and friends)  
3. **Vector indexing**: the platform's Vector Search  
4. **Hybrid retrieval**: vectors + BM25, to cover industry-specific terminology  

For general methodology, this knowledge base's [RAG practice essentials](./rag-practice-essentials.md) remains the reference (permissions, citations, refusals).

---

## 4. When to use ADK / multi-agent (a decision table)

| Scenario | Recommendation |
|------|------|
| Single RAG Q&A | No multi-agent needed; see [RAG](./rag-practice-essentials.md) |
| Clear stages: research → draft → review | Manager + specialized subagents; a **fixed workflow** is steadier |
| Heterogeneous tools, strong isolation required | Multi-agent + clear tool boundaries |
| The customer wants "full autonomy" | Default no; use a testable state machine and defer autonomy |

Principle: what deterministic orchestration can solve, don't hand to unlimited planning. Compare [Agents and tool calling](./agents-and-tool-calling.md).

---

## 5. FDE implementation checklist

- [ ] Each agent's responsibilities and **non-responsibilities** written clearly on one page  
- [ ] Tools go through a gateway; identity and ACLs never ride on prompts  
- [ ] Evals: task success + tool trajectories + over-privilege cases  
- [ ] Observability: sessions, delegations, and cost broken down per agent  
- [ ] Deployment target (Runtime / Cloud Run / GKE) and rollback  
- [ ] The customer narrative is consistent: not an "all-knowing brain", but an operable system  

---

## 6. Choosing between ADK, LangGraph, and in-house orchestration

| Dimension | ADK leans | Other frameworks / in-house |
|------|----------|----------------|
| Already deep on GCP | Short integration and CLI path | Still workable; you write more glue |
| Want strong A2A / the Gemini ecosystem | Follow the official evolution | Evaluate protocol-interoperability costs |
| Already have mature graph orchestration | No need to rewrite | Keep it; add evals/permissions |
| Air-gapped / non-GCP | Be cautious with tightly bound paths | Prefer open source you can self-host |

**Interview answer**: state the problem and constraints first, then the framework; the framework is an implementation detail.

---

## 7. Common pitfalls

| Pitfall | Mitigation |
|----|------|
| Too many agents with overlapping duties | Merge them; use a state machine |
| Demo only, no eval | Agents CLI `eval` or a self-built golden set |
| Subagents sharing an oversized context | Pass only the minimum necessary |
| Treating the CLI as the only proof of competence | You still need permissions, cost, HITL |

---

## 8. Key resources at a glance

| Resource | Link |
|------|------|
| ADK Python | https://github.com/google/adk-python |
| Agent Starter Pack | https://github.com/GoogleCloudPlatform/agent-starter-pack |
| Pinecone RAG Learning Center | https://www.pinecone.io/learn/series/rag/ |
| Codelab: Agents CLI → Production | https://codelabs.developers.google.com/agents-cli-agent-platform/agents-cli-agent-platform |

---

## 9. Do this right after reading

- [ ] Say in one sentence whether your current project needs multi-agent (yes/no + why)  
- [ ] If yes: sketch the responsibility diagram for the Manager and ≤3 subagents  
- [ ] List 5 tool-trajectory eval cases  

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Awesome FDE — ADK / Agents CLI / RAG | Digest | Compiled and expanded |
| Google ADK / Agents CLI official | Above | Authoritative details |
