<!-- en-source: docs/10-概念课程/10-客户面手艺/07-干系人管理Stakeholder.md sha256:3338ef0e03a77fd89734127e3b077aa00d132d3aa64d9cd96879680e96368196 -->
# 07 · Stakeholder management

One-sentence intuition: projects die from unmanaged people, not from untuned hyperparameters — stakeholder management means continuously mapping **influence × interest**, designing communication cadence and objection handling, and turning opponents into constraint sources you can work with.

## Intuition

**Stakeholders**: people or organizations that can influence the project or are affected by it. Managing them is not relationship politics; it is:

1. Map: who holds veto power, who gets hurt, who is indifferent but blocks you when it matters  
2. Strategy: manage closely / keep satisfied / keep informed / monitor (the classic influence-interest quadrants)  
3. Cadence: what you sync and how often, matched to their decision power  
4. Objections: acknowledge the legitimate concern first, then offer an evidence path  

```mermaid
flowchart TB
  Map[Stakeholder map] --> Strat[Communication strategy]
  Strat --> Cadence[Cadence and channels]
  Cadence --> Issue[Objections and escalation]
  Issue --> Update[Update the map]
```

Key roles FDEs commonly run into: the business champion, the skeptical expert, security, the platform team, front-line user representatives, procurement. Ignoring the front line while courting only the top → zero adoption at go-live.

## Worked example (numbers / scenarios)

**Scenario A: the skeptical expert**

A respected leader among the senior agents says publicly that "AI will hurt people". The mistake: avoidance. The right moves:

- Acknowledge that their history of bad demo experiences is real  
- Invite them into designing the acceptance rubric (ownership of the standard)  
- Build the small "retrieval + citation" capability first; no auto-send  

Often they go from veto-holder to quality gatekeeper.

**Scenario B: conflicting sponsors**

Marketing wants speed; risk wants to go slow. Use the decision-rights note's table to make the conflict public; the FDE does not quietly pick a side — only lays out the options and their consequences.

**Scenario C: the invisible stakeholder**

The shared service desk changes the API version without notifying anyone → the pilot is down for a week. The map should include "change managers of the systems you depend on", brought into C/I.

## Trade-offs interviewers ask about

1. **Treat skeptics as enemies?**  
   - Fail. Acknowledge the real risks inside their concerns first (a high-frequency behavioral question).  

2. **Reporting upward while ignoring downward**  
   - Adoption happens at the front line; both directions need representation.  

3. **Over-communicating**  
   - Executives want decision summaries; experts want detail appendices. Same meeting, different materials.  

4. **Assigning blame for failures**  
   - Reviews are about the work; for people, speak of "role gaps" rather than humiliation — the same applies to the "failed project" interview question.

## How FDEs use this in the field

- **Kickoff**: draw the map and pin it in the project space.  
- **Weekly**: update "attitude changes" and "open objections".  
- **One-on-ones**: a fixed cadence for veto-power roles; don't just send group updates.  
- **Documentation**: an objection register (concern → evidence → status).  

## Related notes in this knowledge base

- Same track: [01 Requirements discovery](./01-requirements-discovery.md), [05 Deployment decision rights](./05-deployment-decision-rights.md), [08 Live demo rescue](./08-live-demo-rescue.md)  
- Delivery: [Customer communication and resistance handling](../../02-delivery-methodology/customer-communication-and-resistance-handling.md), [Consulting mindset and the soft skills stack](../../02-delivery-methodology/consulting-mindset-and-soft-skills-stack.md)  
- Interviews: [Behavioral STAR question bank](../../04-interviews/behavioral-interview-star-question-bank.md), [Client simulation drills](../../04-interviews/customer-simulation-drills.md), [Values and hiring manager drills](../../04-interviews/values-and-hiring-manager-drills.md)

## Going deeper: the map and strategy table

| Stakeholder | Interest | Influence | Strategy | Channel | Frequency |
|--------|------|------|------|------|------|
| Sponsor | Outcomes | High | Manage closely | 30-min decision meeting | Biweekly |
| Security | Risk | High | Manage closely | Architecture review | At gates |
| Front-line lead | Workload | Med-high | Keep satisfied | Shadowing / trial | Weekly |
| Regular users | Experience | Low | Keep informed | Newsletter | Milestones |
| Peripheral IT | Tickets | Medium | Monitor | Ticket CC | On changes |

### Four steps for turning a skeptic into a champion

1. Restate their concerns until they nod
2. Write the concerns into acceptance criteria / guardrails
3. Run one bad-case post-mortem together
4. Publicly credit their quality standard

### Anti-patterns

- Cultivating only one champion; the champion goes on vacation and the project stalls.  
- Using jargon to shame non-technical opponents.  
- Resolving conflict by "running the demo once more" (decision rights are what should be used).

## Recap

The stakeholder map is a living document. The next note (closing out this track) handles the highest-pressure moment: how to rescue a demo that crashes live.

## Sample weekly communication cadence

| Audience | Format | Content |
|------|------|------|
| Sponsor | 25 min | Decision items + red/yellow/green |
| Security | At gates | Evidence pack, no idle chat about architecture dreams |
| Front-line lead | Shadowing / trial debrief | Bad cases and workload |
| All stakeholders | Email newsletter | Milestones and explicit non-goals |

A cadence written into the project plan looks far more like a deliverable professional service than "we'll talk when something comes up".

## Stakeholder health quick check

- Is there a single-point-of-failure champion?
- Has any veto-power role gone more than two weeks without a sync?
- Do front-line voices only surface at the complaining stage?
- Does the objection register have items left open past SLA?


Make this a mantra: "Who signed off on the decision?" predicts the delivery date better than "Is the architecture pretty?"

## References and sources

- Original synthesis: the FDE stakeholder map, objections, and working with skeptics (this note)  
- This knowledge base's client communication and handling resistance, behavioral STAR, client simulation  
- Field adaptations of general management frameworks such as influence-interest analysis
