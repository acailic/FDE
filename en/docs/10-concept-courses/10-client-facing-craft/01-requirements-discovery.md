<!-- en-source: docs/10-概念课程/10-客户面手艺/01-需求发现Requirements-Discovery.md sha256:a8cdcb5087f4465d64e02f0a7caf4b6657b01ea416fe86990743140a7d801513 -->
# 01 · Requirements discovery

One-line intuition: what the client opens with is usually a solution ("we want a chatbot"); the job of requirements discovery is to dig down to **verifiable user outcomes and constraints**, and only then decide whether AI is needed.

## Intuition

**Requirements discovery** is not sitting in meetings writing a wish list. Through interviews and on-site observation it converges a vague ask into:

1. Who needs what outcome, in which scenario  
2. How it is done today, and what failure costs  
3. Hard constraints on data / permissions / compliance  
4. A measurable definition of what counts as "better"  

An FDE's discovery is isomorphic to the [Decomposition](../../04-interviews/decomposition-interview.md) interview: problem parts first, model and architecture later.

```mermaid
flowchart LR
  Ask[Surface solution request] --> Why[Keep asking why]
  Why --> Flow[Shadow one real task]
  Flow --> Metric[Success metrics]
  Metric --> Constraint[Data and risk constraints]
  Constraint --> Problem[Problem statement]
  Problem --> Next[Falsifiable next step]
```

Red flag: "build a demo first, requirements later" — that can work, but the assumptions must be labeled, or the demo becomes a scope prison.

## Worked example (numbers/scenarios)

**Scenario A: "We want a customer-service GPT"**

The surface ask: a chatbot. Two hours shadowing the desk reveal:

- The real time sink is "checking three systems to piece together the order timeline"  
- What agents fear is a wrong refund, not scripts that lack polish  
- The success metrics are AHT (average handle time) and repeat-contact rate, not thumbs-up  

Problem rewrite: retrieve order events within permissions and generate a **citable** summary; the refund action keeps human confirmation. The AI shape moves from "chit-chat" to "tool-style assistant".

**Scenario B: six discovery-interview questions (condensed)**

| Question | What it uncovers |
|----|--------|
| Who does what, step by step, today? | The real workflow |
| What does "done well" mean? Who watches which number? | Metrics |
| What did the most recent failure cost? | Risk |
| Where is the data, and can it leave the network? | Constraints |
| Why now? | Motivation / politics |
| If you could improve only 20%, which would you pick? | Priorities |

The full outline is in the requirements discovery note in the delivery methodology section and the interview checklist in the toolbox.

**Scenario C: political requirements**

The business wants automation; security wants to ban all outbound data. During discovery, pull both sides onto the same "constraints table", or you end up as the filling in the sandwich.

## Trade-offs interviewers ask about

1. **Asking a lot vs looking clueless**  
   - Good business detail is professionalism; bluffing and jumping straight to building is the risk.  
   - Use "walk me through one real order" instead of abstract discussion.

2. **Solution first vs problem first**  
   - In a Decomposition interview: decompose the problem first.  
   - The client urgently wants a demo: give a Walking Skeleton, but lock the assumptions in writing.

3. **What if the metric can't be agreed**  
   - Settle proxy metrics first (escalation rate, edit rate) plus human spot checks, then negotiate the perfect business KPI.

4. **Requirements will change**  
   - Discovery produces "the hardest current constraints + falsifiable hypotheses", not an eternal PRD.

## How FDEs use this in the field

- **Week-1 deliverables**: a one-page problem statement + a constraints table + a sample-data list + a falsifiable experiment for the following week.  
- **Forbidden**: promising "95% accuracy" before shadowing the work.  
- **Align with sales / solutions**: translate "chatbot" into outcome language, so the contract doesn't hard-code the wrong shape.  
- **Keep a record**: the assumption log — every assumption carries a verification date.

## Related notes in this knowledge base

- Same track: [02 Scoping vague problems](./02-scoping-vague-problems.md), [03 Pilot acceptance criteria](./03-pilot-acceptance-criteria.md), [07 Stakeholder management](./07-stakeholder-management.md)  
- Delivery: [Requirement discovery and problem decomposition](../../02-delivery-methodology/discovery-and-problem-decomposition.md), [Discover-Design-Deploy-Review](../../02-delivery-methodology/discover-design-deploy-review.md), [Consulting mindset and the soft skills stack](../../02-delivery-methodology/consulting-mindset-and-soft-skills-stack.md)  
- Interviews: [Decomposition interview](../../04-interviews/decomposition-interview.md), [Client simulation drills](../../04-interviews/customer-simulation-drills.md), [Behavioral STAR question bank](../../04-interviews/behavioral-interview-star-question-bank.md)

## Going deeper: problem statement template

```text
[user] needs [outcome] in [scenario];
today it is done via [the current approach], and the main pain is [pain];
when this succeeds, [metric] improves by [assumed magnitude];
hard constraints: [data residency / permissions / latency / budget];
explicitly out of scope: [non-goals].
```

### Discovery workshop 90-minute agenda (example)

| Minute | Content |
|------|------|
| 0–15 | Goals and non-goals |
| 15–40 | Follow the story: the most recent real case |
| 40–60 | Metrics and the cost of failure |
| 60–80 | Constraints and the system map |
| 80–90 | Assumption list and next week's experiment |

### Anti-patterns

- Treating a stakeholder's job title as the requirement ("the CTO wants an Agent").  
- Interviewing only the champion users who already support AI.  
- Collecting 30 wishes with no ranking principle.

## Recap

Requirements discovery turns you from a "model installer" into an "owner of outcomes". The next note locks the discovery output into a scope, so the pilot doesn't swallow an entire enterprise transformation.

## References and sources

- Original synthesis: FDE requirements discovery and the problem statement (this note)  
- In this knowledge base: "Requirements discovery and problem decomposition", "Decomposition interview", "Client simulation drills"  
- An expansion of the "Client-facing craft: requirements discovery" entry in the public concept map
