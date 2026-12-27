<!-- en-source: docs/10-概念课程/10-客户面手艺/06-AI价值兑现Benefits-Realization.md sha256:4cfac345b8e4f5e1405bfc8cf668b1b7bb0adbdc65961f8b7caef176a58b3b77 -->
# 06 · AI benefits realization

One-line intuition: a model going live ≠ benefits realized. Realization is a management loop of **baseline → intervention → measurement → attribution → scale/stop**, turning "impressive" into movement on the ledger and the risk account.

## Intuition

**Benefits realization** comes from outcomes management: a benefit needs an owner, a metric, a timeline and evidence. AI projects stall at the demo layer especially easily — because generated content "looks like value".

The loop:

```mermaid
flowchart LR
  Baseline[Baseline measurement] --> Hyp[Benefit hypothesis]
  Hyp --> Pilot[Pilot intervention]
  Pilot --> Measure[Measure over the same period]
  Measure --> Attribute[Attribution and counter-evidence]
  Attribute --> Scale[Scale or stop]
  Scale --> Baseline
```

Keep the benefit types separate:

| Type | Example | Evidence difficulty |
|------|----|----------|
| Efficiency | AHT ↓, drafting time ↓ | Medium (confounders must be controlled) |
| Quality | Errors ↓, compliance incidents ↓ | High (low frequency) |
| Experience | CSAT ↑ | Medium |
| Risk | Unauthorized egress / hallucinated outbound ↓ | High but critical |
| Revenue | Conversion ↑ | Needs experiment design |

Unit economics: [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md) must enter the realization table — otherwise you get "more accurate but more loss-making".

## Worked example (numbers/scenarios)

**Scenario A: agent assistant**

- Baseline: AHT 12.0 min, repeat contacts 18%  
- Hypothesis: the assistant takes AHT → 10.5, repeat contacts → 15%  
- Design: 30-person experiment group / 30-person control group, 4 weeks  
- Cost: +\$0.12 per session  
- Realization threshold: AHT down ≥ 1 min and quality spot checks not worse  
- Result: AHT ↓0.4 (not enough); edit rate shows trust is lacking → don't scale, fix retrieval and training first  

This is a healthy failure: it avoids sinking a company-wide rollout.

**Scenario B: only a "saved person-days" story**

They claim 10 FTE saved, but headcount is unchanged and ticket volume went up. Realization must be tied to **transferable capacity** or an explicit outsourcing reduction — otherwise it's a narrative.

**Scenario C: risk benefit**

What compliance wants is "hallucinated outbound incidents = 0". Even with no efficiency gain, driving risk to zero can be worth it — write "losses avoided" in the sponsor's language.

## Trade-offs interviewers ask about

1. **Attribution is hard**  
   - Acknowledge seasonality / policy changes; use controls, diff-in-diffs, staged rollouts.  

2. **Leading vs lagging indicators**  
   - Adoption and edit rate lead; the financials lag. Acceptance can be phased.  

3. **Who owns the benefit?**  
   - It must be the business sponsor; the FDE owns the measurement system and the intervention design.  

4. **Is stopping a project a loss of face?**  
   - Cutting losses on a wrong hypothesis is part of the realization system.

## How FDEs use this in the field

- **Project kickoff**: the benefit hypothesis goes into the Scope; no hypothesis, no development.  
- **Dashboard**: quality, adoption, cost and incidents on one page.  
- **Monthly realization meeting**: chaired by the sponsor, not just a technical stand-up.  
- **Scaling threshold**: in writing; unmet means no "roll it out first and see".

## Related notes in this knowledge base

- Same track: [03 Pilot acceptance criteria](./03-pilot-acceptance-criteria.md), [04 Explaining trade-offs to non-engineers](./04-explaining-trade-offs-to-non-engineers.md)  
- Delivery: [Customer outcomes methodology](../../02-delivery-methodology/customer-outcome-methodology.md), [From POC to production](../../02-delivery-methodology/poc-to-production.md)  
- Evaluation: [Offline vs online evaluation](../03-evaluation-and-ml-fundamentals/12-offline-vs-online-eval.md), [A/B, canary, shadow testing](../03-evaluation-and-ml-fundamentals/10-ab-canary-shadow-testing.md)  
- Production: [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)  
- Interviews: [Client simulation drills](../../04-interviews/customer-simulation-drills.md), [CASE framework and the Delta case](../../04-interviews/case-framework-and-delta-case-study.md)

## Going deeper: the benefit hypothesis card

```text
Benefit name:
Who benefits:
Baseline (number + date + data source):
Intervention:
Leading indicator / lagging indicator:
Confounders and controls:
Incremental cost:
Benefit owner (business):
Review date:
```

### Anti-patterns

- Substituting model benchmark scores for business benefits.  
- Measuring the baseline after go-live (not credible).  
- Success gets credited to AI, failure gets blamed on users "not knowing how to use it" — double standards kill trust.

### Relationship to pilot acceptance

Acceptance = "is it worth entering the realization period"; realization = "is it worth expanding the budget". The two thresholds may differ, but they must be explicit.

## Recap

Benefits realization makes the FDE accountable to the ledger, not only to the demo. The next note is about managing many stakeholders — the people behind the realization meeting.

## The honesty hierarchy of value narratives

1. **Realized**: control comparison done, numbers on the dashboard, headcount or spend actually adjusted  
2. **Directionally positive**: leading indicators improved, lagging indicators not in yet  
3. **Not realized**: the story reads well but the ledger doesn't move — stop embellishing, start cutting losses or revise the hypothesis  

External material may use only levels 1 and 2, with the level labeled. Packaging level 3 as level 1 is a shortcut to destroying long-term trust.

## References and sources

- Original synthesis: the benefit loop and attribution for AI projects (this note)  
- In this knowledge base: customer outcomes methodology, the A/B and cost notes  
- An AI-scenario adaptation of general benefits realization thinking
