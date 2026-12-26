<!-- en-source: docs/00-导读/学习路径-转岗者.md sha256:b4db9978f87a0ea6d92fc0836afb14ab92df209ad402ec2cc4e3a3ca299e8f49 -->
# Learning path: career changers (main path)

For: readers who **already have backend or full-stack experience** and want to move into FDE / FDSE / Applied AI Engineer, or to do client-facing AI delivery at their current company.

Suggested total length: **4–8 weeks**. 7–12 hours a week will do; if you are in intensive interview prep, compress it to 4 weeks.

---

## Before you start: a 30-minute orientation

1. Read [What is an FDE](../01-understanding-the-role/what-is-fde.md)
2. Take the [who it suits and who it doesn't](../01-understanding-the-role/who-fits-and-who-doesnt.md) self-assessment
3. Skim [Company map and role differences](../01-understanding-the-role/company-map-and-role-differences.md) and pick 2–3 target types (product-led AI companies / platforms / consulting-delivery firms / applied AI at large Chinese tech companies)

Output: one page with "target role + target company type + my top three gaps."

---

## Week 1 — role awareness and the competency model

| Task | Document | Output |
|------|------|------|
| Understand the day-to-day and the boundaries | [What is an FDE](../01-understanding-the-role/what-is-fde.md) | Write "a day in the life of an FDE" in your own words |
| Company differences | [Company map and role differences](../01-understanding-the-role/company-map-and-role-differences.md) | A comparison table of target companies |
| Competency triangle | [Capability model and growth path](../01-understanding-the-role/capability-model-and-growth-path.md) | A self-assessment radar (technical / client / product) |
| Catch-up index | [05 Skill building](../05-skill-building/README.md) | List 1–2 skills to catch up on beyond this week |

**Acceptance**: you can explain to a friend why "an FDE is not a sales engineer, and not a pure backend engineer either."

---

## Week 2 — delivery methodology (how the field work gets done)

| Task | Document | Output |
|------|------|------|
| Main framework | [DDDR](../02-delivery-methodology/discover-design-deploy-review.md) | Write the four stages' entry/exit criteria from memory |
| Discovery and decomposition | [Requirement discovery and problem decomposition](../02-delivery-methodology/discovery-and-problem-decomposition.md) | One Discover note for a fictional client |
| POC → production | [POC to production](../02-delivery-methodology/poc-to-production.md) | A one-page pilot scope |
| Communication | [Customer communication and resistance handling](../02-delivery-methodology/customer-communication-and-resistance-handling.md) | Practice a "polite pushback" script once |
| Pitfalls | [Anti-patterns and pitfalls](../02-delivery-methodology/anti-patterns-and-pitfalls.md) | Flag the 3 pitfalls you are most likely to hit |
| Template | [Discovery interview outline](../08-toolbox-and-checklists/discovery-interview-outline.md) | Walk through the template once |

**Acceptance**: given "we want to build an AI customer-service bot," you ask the right questions first instead of drawing the architecture first.

---

## Week 3 — AI in production (from solution to production)

| Task | Document | Output |
|------|------|------|
| Landscape and solution choice | [Enterprise AI in production overview](../03-ai-in-production/enterprise-ai-in-production-overview.md) | 3 use cases: do / don't / do later |
| Decisions | [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md) | Draw the decision path for one use case |
| RAG | [RAG practice essentials](../03-ai-in-production/rag-practice-essentials.md) | Chunking strategy + failure-mode notes |
| Agent | [Agents and tool calling](../03-ai-in-production/agents-and-tool-calling.md) | A sketch of the permission and human-in-the-loop design |
| Eval | [Evals and guardrails](../03-ai-in-production/eval-and-guardrails.md) | Drafts of 10 golden questions |
| Production | [Productionization checklist](../03-ai-in-production/productionization-checklist.md) | Cross-check against the [go-live checklist](../08-toolbox-and-checklists/production-go-live-checklist.md) |
| Deepen concepts (by weak spot) | [10 concept course](../../../docs/10-概念课程/README.md): prioritize 01 LLM fundamentals + 02 retrieval and agents | Pick 3–5 notes per track and turn them into note cards |

**Acceptance**: you can explain where "a demo that looks good" and "something that can go live" differ (evals, permissions, observability, cost).

Optional exercise (strongly recommended): build a minimal RAG or a tool-using Agent on a stack you know well, and write a 1-page eval write-up — this feeds directly into the Week 4 take-home.

---

## Week 4 — interview mastery + internalizing the toolbox

| Task | Document | Output |
|------|------|------|
| Round map | [Interview overview and company comparison](../04-interviews/interview-overview-and-company-comparison.md) | Mark the key rounds for your target companies |
| Decomposition | [The Decomposition interview](../04-interviews/decomposition-interview.md) | Recorded practice for ≥ 3 questions |
| System design | [Technical solutions and LLM system design](../04-interviews/tech-solution-and-llm-system-design.md) | Whiteboard answer notes for 2 questions |
| Coding | [Coding and Learning rounds](../04-interviews/coding-and-learning-rounds.md) | A 1-hour extension exercise on an unfamiliar repository |
| Behavioral | [Behavioral interview STAR question bank](../04-interviews/behavioral-interview-star-question-bank.md) | Final drafts of 5 STAR stories |
| Take-home | [Take-home and demo](../04-interviews/take-home-and-demo.md) | A one-page demo outline |
| Plan | [4–6 week interview prep plan](../04-interviews/4-6-week-interview-prep-plan.md) | Schedule backwards from your interview date |
| Spoken questions | [09 Interview questions](../09-interview-questions/README.md) | Track 1 LLM (prioritize 01/02/11/20) → Track 2 RAG/Agent → Track 10 client-facing |
| Concept re-drill | The matching notes in [10 concept course](../../../docs/10-概念课程/README.md) | For questions where you get stuck speaking, go back to the concept note to rebuild intuition, then practice again |

**Acceptance**: run a mock Decomposition round and a mock behavioral round, and self-check against the scoring rubric.

---

## Weeks 5–8 (extended version: polishing and projects)

If time allows, don't rush into mass applications:

1. **Build a demonstrable project**: with evals, a permissions explanation, cost/latency notes, and a rollout plan (aligned with the scoring dimensions of OpenAI-style take-homes)
2. **Fill skill gaps**: start with [SSO and permissions](../05-skill-building/enterprise-sso-and-permission-model.md); read [Snowflake/Databricks](../05-skill-building/snowflake-and-databricks-in-the-field.md) and [change management](../05-skill-building/change-management-and-training-design.md) as needed
3. **Read the close readings**: start with [Decomposition](../../../docs/07-外文精读/02-Decomposition面试框架与操练.md) plus the pieces on your target companies ([Palantir](../../../docs/07-外文精读/03-Palantir-FDSE面试指南.md) / [OpenAI](../../../docs/07-外文精读/04-OpenAI-FDE面试指南.md) / [Anthropic](../../../docs/07-外文精读/05-Anthropic-Applied-AI面试侧重点.md)); use [Exponent](../../../docs/07-外文精读/01-Exponent-FDE面试2026指南.md) as the map
4. **Close-read 2 industry cases and speak a Decomposition**: pick the ones closest to your target role from the [06 case directory](../06-industry-cases/README.md); you can use [_case template](../06-industry-cases/_case-template.md) to write your own review

---

## Suggested weekly rhythm

| Day | Suggestion |
|----|------|
| Mon–Thu | Close-read 1 core article + produce its artifact |
| Fri | Hands-on with a tool template, or a bit of code |
| Sat | Decomposition / STAR speaking practice |
| Sun | Review the gaps, update the target-company list |

---

## How this relates to the beginners path

If coding still feels hard, run the catch-up map of [Learning path: beginners](./learning-path-beginners.md) in parallel first. **Do not skip the Week 2–3 methodology** — FDE interviews usually fail on "can't decompose problems," not on "can't write shortest path."

## References and sources

This learning path is an original design; the interview-round pacing references S01–S05 in [references/sources.md](../../../references/sources.md).
