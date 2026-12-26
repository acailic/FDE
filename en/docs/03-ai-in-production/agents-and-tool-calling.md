<!-- en-source: docs/03-AI落地/Agent与工具调用.md sha256:cdf917ccb907f70abf9a6fa3ac3b082b65883679a899dc0b5c7868fa2b89bccb -->
# Agents and tool calling

When a task needs **multi-step reasoning plus reading/writing external systems**, you reach for an agent or a "workflow + tool calling" setup. The FDE's focus is not showing off autonomy, but **permissions, revocability, observability, and human-in-the-loop**.

---

## 1. First, tell the three shapes apart

| Shape | Description | When to use |
|------|------|--------|
| Single tool call | The model picks a function; you execute it | Looking up inventory, pulling a ticket |
| Fixed workflow | A state machine / orchestration with fixed steps | The enterprise default |
| Autonomous agent | The model plans multiple steps itself | Exploratory work, few tools, reversible actions |

**Production default: if a workflow can do it, don't hand out unlimited autonomy.** Answering this way in an interview signals maturity.

---

## 2. Tool design principles

1. **Least privilege**: the tool itself is bound by the caller's identity
2. **Strongly typed parameters**: schema validation to stop junk arguments
3. **Idempotency and confirmation**: writes need idempotency keys; high-risk operations need HITL
4. **Explainable**: record "why it was called, the parameters, and a result summary"
5. **Timeout and retry policy**: be explicit about what failure message goes back to the model
6. **Forbidden**: super-tools like `run_sql_raw(any)` or `shell(any)`

### Tool tiers

| Tier | Example | Policy |
|------|------|------|
| L0 read-only | Search documents, check order status | Can be automatic |
| L1 low-risk write | Create a draft ticket | Automatic or spot-checked |
| L2 high-risk write | Refunds, permission changes, outbound email | Mandatory HITL |
| L3 irreversible | Deletions, money transfers | Off by default, or dual approval |

---

## 3. Human-in-the-loop (HITL) modes

| Mode | Behavior |
|------|------|
| Shadow | The agent suggests; a human does not execute |
| Confirm | Show the plan; execute after a human approves |
| Intervene | A human must fill in the critical steps |
| Post-hoc audit | Automatic execution + sampled review (low-risk only) |

When explaining to customers, use business language: "The system drafts first; finance approves before payment goes out."

---

## 4. The delegated permission model

Common mistake: the agent runs on a service account with permission to everything.

The right direction:

```text
User identity → token/session → tool gateway (authentication, rate limiting, ACL) → backend systems
```

The model should **not** hold a master key itself; the gateway makes the calls with the user's permissions.

---

## 5. MCP and the tool ecosystem (concept layer)

Protocols like **MCP (Model Context Protocol)** aim to connect tools and data sources to model applications in a standard way. For an FDE:

- what matters is **who can install which servers, auditing, and approval**
- don't recite protocol details in an interview to sound expert; be able to explain "tool gateway + permissions + audit"

---

## 6. A reference control loop

```mermaid
flowchart TD
  U[User goal]
  P[Planner or workflow]
  G[Tool gateway]
  H{High risk?}
  Human[Human confirmation]
  T[Execute tool]
  M[Model synthesis]
  U --> P --> G
  G --> H
  H -->|Yes| Human --> T
  H -->|No| T
  T --> M
  M -->|Needs more| P
  M -->|Done| Out[Structured result]
```

---

## 7. Failure and safety

| Risk | Mitigation |
|------|------|
| Prompt injection (instructions hidden in documents) | The tool layer does not trust document instructions; keep evidence and instructions separated |
| Call loops | Step caps, repetition detection, budgets |
| Partial failure | Transaction boundaries; compensating actions |
| Hallucinated parameters | Schema + business validation |
| Data exfiltration | Outbound DLP; sanitized tool returns |

Keep the risk awareness aligned with [OWASP LLM](../../../references/sources.md) and [Guardrails](./eval-and-guardrails.md).

---

## 8. How evals test an agent

- Task success rate (is the final state correct)
- Whether dangerous actions get intercepted
- Average steps / cost
- Recovery (after a tool error)
- Whether the trajectory is auditable

Prepare red-team cases that would trick it into a stray money transfer.

---

## 9. The trust ladder: suggest → attempt fixes → provide an execution environment

> Expanded from OpenAI's public semiconductor/verification story ([interview](https://www.youtube.com/watch?v=cBD7_R-Cizg)). It transfers to any "debug / triage agent" and need not stay tied to the chip industry.

Don't open with "autonomously fixing production":

1. **Suggest**: the model investigates and writes tickets/comments; the engineer still decides.
2. **Once trusted**: allow it to attempt fixes and open PRs (still human-merged).
3. **Add an execution environment**: let the model run tests and reproduce issues; otherwise a "fix" cannot be verified.
4. Drive iteration throughout with trajectories + a small expert-labeled sample (see [the eval double loop, §7](./llm-eval-double-loop.md)).

Target selection still aims first at **the big problems that genuinely burn time in the value chain** (in that account, verification took up much of engineers' time), not edge-case demos. It matches [the internal R&D Copilot](../06-industry-cases/03-internal-development-copilot.md) principle that "draft ≠ mergeable," with the added stage gates of triage → fix.

---

## 10. Agent readiness and the "software factory"

> Expanded from [Factory Deployed Engineering](https://www.youtube.com/watch?v=wpOA-UXynoM) (Eno Reyes) and [Cognition on deployment engineering](https://www.youtube.com/watch?v=RVxym6mmIns).

### Agent readiness

Most organizations have some deterministic verification (linters, type checks, security scans, E2E). **Agent readiness ≈ how dense this kind of deterministic feedback loop is across the codebase.** The more loops, the longer the tasks an agent can run without human intervention.

The investment priority for FDEs / deployment engineers is often stated backwards: not "more people hand-solving problems," but **preparing the environment so problems can be verified** — isomorphic to the dense reward signal post-training needs.

### The software factory (signals in → results out)

The implicit loop: signals flow in (tickets, Slack, executive directives) → humans triage and plan → changes enter the source of truth (the codebase) → verification → release → new signals. Most organizations **measure this terribly**. When you retrofit each stage with AI, the goal is "a signal-to-deployment flow no human interrupts" — humans keep evolving the factory itself instead of hand-hauling every change.

### Avoid token maxing

Aimless agent churn = burning money with nothing to show. The deployment side should: align on the highest-leverage strategic initiative → set automatic triggers (alerts/events) → make the ROI case with verifiable results. Cognition's comparison: one engineer getting 10× faster is valuable; **the whole organization (non-engineering roles included) getting 10× faster** is the real value of an enterprise engagement — a single-seat CLI/IDE usually can't get there.

### Model-agnostic harness and data ownership

If the agent harness is locked to one model vendor: it's expensive, the vendor decides your capability ceiling, and without the traces/data in your hands the factory is hard to evolve. Finance, healthcare, and government often require air-gapped setups; see [air-gapped and tactical edge](../05-skill-building/air-gap-and-tactical-edge-deployment.md).

### The future-cities analogy (in balance)

The example must **prove convincingly that the future is achievable**, yet not be so far ahead that it reads as "a theme park, irrelevant to us." Quote: "The future is already here — it's just not evenly distributed" — and it is **codebases** (not companies) that reach a high autonomy ratio first.

---

## 11. Do this right after reading

- [ ] Sketch one business task as a fixed workflow (no agent)
- [ ] Mark up the L0–L2 tools and the HITL points
- [ ] Design the three-stage gate for writes: suggest / attempt / execution environment
- [ ] Assess the target codebase's agent readiness: which deterministic verification loops are missing?
- [ ] Read [Evals and guardrails](./eval-and-guardrails.md)

## 12. Going deeper with the concept courses (optional)

When you need to dig into agent concepts, head to [Concept courses 10 · Retrieval and agents](../10-concept-courses/02-retrieval-and-agents/README.md):

| Topic | Concept notes |
|------|--------|
| Agent overview / tool calling | [07](../10-concept-courses/02-retrieval-and-agents/07-ai-agents-and-tool-use.md) · [08](../10-concept-courses/02-retrieval-and-agents/08-tools-and-function-calling.md) |
| Workflow vs agent / ReAct | [15](../10-concept-courses/02-retrieval-and-agents/15-agent-vs-workflow-vs-single-call.md) · [16](../10-concept-courses/02-retrieval-and-agents/16-react-loop.md) |
| Guardrails / HITL | [10](../10-concept-courses/02-retrieval-and-agents/10-guardrails.md) · [20](../10-concept-courses/02-retrieval-and-agents/20-bounded-autonomy-and-hitl.md) |
| MCP / A2A / AG-UI | [14](../10-concept-courses/02-retrieval-and-agents/14-mcp-model-context-protocol.md) · [26](../10-concept-courses/02-retrieval-and-agents/26-a2a-agent-interoperability.md) · [28](../10-concept-courses/02-retrieval-and-agents/28-ag-ui-protocol.md) |
| Trajectory evaluation | [17](../10-concept-courses/02-retrieval-and-agents/17-agent-trajectory-eval.md) |
| Harness open-source comparison (Pi/Hermes/OpenClaw) | [32](../10-concept-courses/02-retrieval-and-agents/32-agent-harness-open-source-comparison.md) (diagrams scattered across 07/08/09/11/13/16/23) |
| Agent development experience (text overview) | [Agent development experience](./agent-development-experience.md) |

For the spoken take on "when not to use an agent", see [interview question 19](../09-interview-questions/1-llm-and-ai-fundamentals/19-arguments-against-agents.md).

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Anthropic / OpenAI tool-calling docs | S20, S21 | Capability comparison |
| Community Applied AI interview discussions | S05 | Emphasis on permissions and evals |
| YouTube — OpenAI FDE interview | https://www.youtube.com/watch?v=cBD7_R-Cizg | §9 trust ladder |
| YouTube — Factory Deployed | https://www.youtube.com/watch?v=wpOA-UXynoM | §10 agent readiness / software factory |
| YouTube — Cognition deployment engineering | https://www.youtube.com/watch?v=RVxym6mmIns | §10 token maxing |
| This note | — | Original practice |
