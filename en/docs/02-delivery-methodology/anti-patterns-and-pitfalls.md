<!-- en-source: docs/02-交付方法论/反模式与踩坑.md sha256:2ade466e31b46f57402ff4368a9f4097be68d178289b6ed2b3b5c438ab3e33a0 -->
# Anti-patterns and pitfalls

A collection of high-frequency failure modes in FDE / enterprise AI delivery. Print the "symptom → root cause → correction" table and hang it next to the project weekly report.

---

## 1. Problem definition

| Anti-pattern | Symptom | Correction |
|--------|------|------|
| Solution first | Picking a model/framework before anything else | Write the problem statement and metrics first |
| Universal chatbot | An open-domain bot that answers everything | Narrow the task and the knowledge boundary |
| Metric drift | Redefining success every week | Freeze the pilot metrics |
| Only listening to management | The frontline doesn't use it | Make frontline interviews and shadowing mandatory |
| Ignoring non-goals | Unbounded scope | Non-goals in writing |

---

## 2. Technical and AI

| Anti-pattern | Symptom | Correction |
|--------|------|------|
| Demo-driven development | Only the demo path gets optimized | The eval set includes hard cases and safety cases |
| A "knowledge base" without retrieval | Hallucinations presented as fact | RAG + mandatory citations + refusing to answer |
| Agents with unlimited tools | Over-privileged, uncontrollable | Least privilege, HITL, allowlists |
| Ignoring cost | The bill explodes | Budgets, caching, model tiering |
| Fine-tuning worship | Training before trying prompt/RAG | Follow the decision tree |
| Logs running naked | PII flowing to third parties | De-identification, a retention policy, evaluate private deployment |
| Truth by single prompt | Complex workflows run on vibes | Split into workflows + validators |

See [03 AI in production](../03-ai-in-production/enterprise-ai-in-production-overview.md) for details.

---

## 3. Organizational and delivery

| Anti-pattern | Symptom | Correction |
|--------|------|------|
| Permanent PoC | A special-case environment | Gates require the target environment |
| Hero delivery | Only you know how | Runbook and pairing |
| Bypassing security | "Ship first, ask later" | Align early; give security options |
| No customer owner | You leave, it stops | RACI |
| Meetings instead of progress | Busy, no artifacts | Timebox the artifacts |
| Sales over-promising | Engineering takes the blame | Approval for the external messaging |

See [POC to production](./poc-to-production.md) for details.

---

## 4. Personal rhythm

| Anti-pattern | Symptom | Correction |
|--------|------|------|
| Drowning in meetings | No deep-work blocks | Moat your calendar |
| Hiding risks | A weekly report that's all green | Write risks down and escalate early |
| Perfectionism | Never ships | Ship in shadow mode first |
| Tool fetishist | Swaps frameworks, not metrics | Keep the metric; the tool can change |

---

## 5. Case studies (synthetic)

### Case A: fully automatic customer support crashes in three weeks

- **What happened**: leadership watched a competitor demo and demanded full automation in three weeks. After launch, the system produced wrong refund suggestions.
- **Root cause**: no gates, no HITL, no eval, scope = everything.
- **Correction**: fall back to agent assist; build a golden set; escalate errors to humans; renegotiate the external messaging.

### Case B: the knowledge base's "90% accuracy" cannot be reproduced

- **What happened**: the reported accuracy came from 10 hand-picked questions.
- **Root cause**: no fixed test set; train/test contamination.
- **Correction**: freeze a stratified set of 100 items; report by category; show failure cases.

### Case C: permissions via a super account

- **What happened**: the pilot went fast; production got stuck at the security audit.
- **Root cause**: document-level ACLs were never designed.
- **Correction**: inject user-identity filters at the retrieval layer; add audit logging; delayed, but able to pass review.

---

## 6. Personal anti-pitfall checklist (every Friday)

- [ ] Did this week's update cover risks, not just progress?
- [ ] Did the eval regress after the changes?
- [ ] Is there scope creep that hasn't been written down?
- [ ] Is there a critical step that only I know?
- [ ] Have cost and latency been looked at?

---

## 7. "It's only temporary" and premature generalization

> Supplemented from field talks and public statements in OpenAI FDE interviews (links at the end).

### Every hack ends up in production

A script can put out a fire, but it cannot replace product judgment. Before delivering, ask yourself:

1. Will this get me paged at 2 a.m. six months from now?  
2. Is this right for the product as a whole, or just pleasing this one customer?  
3. Who takes it over when I leave? Who is accountable when it breaks?  

**The most dangerous sentence: "This is only temporary."** If it truly solves the problem, it will stay — deliver it as if it will run for 18 months. A Solutions Architect can own "the customer's success right now"; an FDE is also accountable for **whether the work becomes leverage**.

### Premature generalization

Starting from ChatGPT-style "general capability" and hunting for an enterprise problem usually becomes a high-concept deployment with no clear pain point, and zero-to-one never materializes. The opposite works: **go super deep on one concrete problem**, and the generalizable part almost always emerges. The maxim, contrasted: do things that don't scale first (in the Paul Graham sense), then talk about a platform.

### Treating the FDE as an extension of marketing

If an early-stage company treats it as "just sending a few more people to accompany customers", with nothing flowing back into the product, it becomes expensive outsourcing. See [What is an FDE §8](../01-understanding-the-role/what-is-fde.md), [solution productization](../05-skill-building/solution-productization.md).

---

## 8. Services revenue, customer addiction, and "dilution" discipline

> Supplemented from [the SPC FDE session](https://www.youtube.com/watch?v=hWuoH-ODDNc), [Factory](https://www.youtube.com/watch?v=wpOA-UXynoM), [Cognition](https://www.youtube.com/watch?v=RVxym6mmIns).

| Anti-pattern | Symptom | Correction |
|--------|------|------|
| Services revenue like a drug | Ever larger custom builds get sold; the consultancy-style FDE fails | The center of power stays in product/research; ask "recurring value vs one-off labor" |
| Customers get addicted to the FDE | Pull the person out and you're fired; you're treated as staff augmentation | Sell outcomes / lasting value, not "a person on site"; make the rotation window explicit (some use a 6-week rule) |
| One person bolted to a single customer | Attention is drowned by demands; no cross-customer comparison | The RAMP approach: one person, several customers; "dilution" creates the right incentives |
| Value engineering fails | Cut heads and the customer leaves | Check: people shouldn't be the carrier of delivered value; the system should keep delivering as headcount drops |
| Token maxing | KPI = burning tokens / running agents with no direction | Measure verifiable outcomes instead (engineering hours, cycle compression, PR quality, etc.) |
| Pure professional services disguised as FDE | "What's the consulting quote — can you just finish it for us" | Factory: decline; the goal is the product's spearhead and automated assembly, not transferring person-days |

**ROI accounting compared (same discussion, pick per company culture):**

- RAMP style: enterprise revenue ÷ people cost; while at it, push for roadmap features rather than custom forks  
- OpenAI style: bet on problems worth saving hundreds of millions; fewer customers, deeper; what makes money long term is usually **product-shaped** engagement  
- Dataland style: revenue ÷ headcount; the key is whether the value is **recurring**  
- Cognition style: derive productive engineering hours from sessions/trajectories; beware "a 10x individual" ≠ "a 10x organization"

The sweet spot (Nominal): the customer treats you as a **thought partner**, values the product, and gives candid feedback — rather than treating you as outsourced headcount.

---

## 9. Do this right after reading

- [ ] Mark the 3 anti-patterns you are most likely to commit
- [ ] Add an "anti-pattern watch" column to the next project weekly report
- [ ] List the scripts in the repo that call themselves "temporary" yet are still running, and decide whether to retire or productize them
- [ ] Check your current customer: once you're gone, is the value carried by the system or by "you the person"?
- [ ] Go on to [03 AI in production](../03-ai-in-production/enterprise-ai-in-production-overview.md)

## References and sources

| Source | Link | Used in this piece |
|------|------|----------|
| This piece | — | Original pitfall collection |
| OWASP LLM Top 10 | [sources.md](../../../references/sources.md) S23 | Security risk awareness |
| YouTube — the origin of the FDE | https://www.youtube.com/watch?v=1OMHGsUZiqA | "temporary" code entering production |
| YouTube — OpenAI FDE interview (Colin Jarvis) | https://www.youtube.com/watch?v=cBD7_R-Cizg | premature generalization |
| YouTube — the SPC FDE session | https://www.youtube.com/watch?v=hWuoH-ODDNc | §8 addiction / ROI |
| YouTube — Factory Deployed | https://www.youtube.com/watch?v=wpOA-UXynoM | §8 declining professional services |
| YouTube — Cognition on deployed engineering | https://www.youtube.com/watch?v=RVxym6mmIns | §8 token maxing |
