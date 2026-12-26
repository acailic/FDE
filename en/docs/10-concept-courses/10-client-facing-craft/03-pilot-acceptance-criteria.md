<!-- en-source: docs/10-概念课程/10-客户面手艺/03-试点验收标准Pilot-Acceptance.md sha256:8342393d319817924712472ccc6bfc1c7e703423344df9d1b3badf97e4f789c5 -->
# 03 · Pilot acceptance criteria

One-line intuition: without acceptance criteria written down beforehand, a pilot can only end on "it felt impressive" — a sales victory, an engineering liability. Acceptance criteria turn impressive into a **repeatable gate**.

## Intuition

**Pilot acceptance** is a measurable commitment layered on the scope: on the agreed data, users and timeline, which metrics count as passing, and how to exit or remediate when they don't. It connects discovery/scope to productionization and keeps the POC from becoming eternal.

Good acceptance follows a SMART variant:

| Dimension | Requirement |
|------|------|
| Metrics | Computable (accuracy, latency, adoption, cost) |
| Dataset | Golden set / sampling protocol written down |
| Users | Who uses it, how many people, how many weeks |
| Environment | Differences from production listed explicitly |
| Decision | Pass / fail / conditional pass → next step |

```mermaid
flowchart LR
  Scope[Scope] --> Metrics[Metrics and thresholds]
  Metrics --> Protocol[Eval protocol]
  Protocol --> Run[Pilot run]
  Run --> Gate{Gate}
  Gate -->|pass| ProdPlan[Production plan]
  Gate -->|fail| Exit[Exit or narrow scope]
```

Quality metrics must be split: **retrieval / faithfulness / task success / human edit rate**. Never report a single vague "accuracy".

## Worked example (numbers/scenarios)

**Scenario A: policy Q&A pilot acceptance (example numbers)**

- Golden set of 120 questions (labeled by business experts), offline:  
  - Faithfulness spot check ≥ 90% (human rubric)  
  - Refusal accuracy: refuses every case that warrants refusal, ≥ 95%  
- Online, 4 weeks, 30 users:  
  - Weekly active ≥ 60%  
  - Median edit rate ≤ 25% (share of answers agents heavily rewrite)  
  - P95 end-to-end < 5s  
- Cost: < \$X per successful session  
- Safety: zero unauthorized-citation incidents (audit sampling, zero tolerance)

**Scenario B: acceptance done wrong**

"Leadership tried it and was satisfied." The problem: change the people or the questions and it's no longer reproducible; it cannot guard against regressions.

**Scenario C: conditional pass**

Latency on target, faithfulness 85% (target 90%). Condition: 2 more weeks doing only bad-case fixes and retesting, no widening the user base — written into the minutes.

## Trade-offs interviewers ask about

1. **High offline scores vs low online adoption**  
   - Acceptance must include both quality and adoption; passing on one side alone doesn't count.  

2. **Can LLM-as-judge serve as acceptance?**  
   - It can be a proxy, but the critical gates need calibration against a human rubric (the evaluation track).  

3. **Who sets the thresholds?**  
   - The business decides "is the pain reduced"; engineering decides "is it measurable / can we be on call for it". Both sign.  

4. **Does missing the bar mean failure?**  
   - A failure exit is a healthy outcome; more professional than stretching the scope to tough it out.

## How FDEs use this in the field

- **Kickoff day**: draft the acceptance criteria; freeze the version before the pilot ends.  
- **Weekly dashboard**: the gap between each metric and its threshold, not just feature burn-down.  
- **Demo day**: show the acceptance form first, then the demo — it anchors the evaluation scale.  
- **Going to production**: attach the acceptance evidence to the production proposal; without evidence, no talk of a 99.9% SLA.

## Related notes in this knowledge base

- Same track: [02 Scoping vague problems](./02-scoping-vague-problems.md), [06 AI benefits realization](./06-ai-benefits-realization.md), [08 Live demo rescue](./08-live-demo-rescue.md)  
- Evaluation: [Golden datasets and eval sets](../03-evaluation-and-ml-fundamentals/06-golden-set-and-eval-set.md), [Evaluating RAG systems](../03-evaluation-and-ml-fundamentals/09-evaluating-rag-systems.md), [Faithfulness vs answer relevance](../03-evaluation-and-ml-fundamentals/24-faithfulness-vs-answer-relevance.md)  
- Delivery: [From POC to production](../../02-delivery-methodology/poc-to-production.md), [Customer outcomes methodology](../../02-delivery-methodology/customer-outcome-methodology.md)  
- Interviews: [Client mock exercise](../../04-interviews/customer-simulation-drills.md), [Take-home and presentation](../../04-interviews/take-home-and-demo.md)

## Going deeper: how to write an acceptance protocol that prevents arguments

### Minimal sections

1. Target users and excluded users  
2. Metric definitions (numerator and denominator)  
3. Data and labeling process  
4. Environment-difference checklist  
5. Who decides pass / conditional pass / fail  
6. Timeline and freeze rules  

### Example metric breakdown table

| Metric | Definition | Threshold | Evidence |
|------|------|------|------|
| Task success | Agent resolves it in one pass | ≥ baseline +10pt | Ticket labels |
| Faithful | No key facts beyond the evidence | ≥ 90% | Two-person spot check |
| Latency | First token / full answer P95 | < 2s / < 5s | APM |
| Adoption | Weekly actives / eligible users | ≥ 60% | Product analytics |

### Anti-patterns

- Acceptance lives only in a slide deck.  
- The developers write the golden-set questions and answer them themselves.  
- The pilot environment runs on "clean data"; production is all dirty PDFs.

## Recap

Acceptance is the pilot's product spec. The next note is a practice in explaining technical trade-offs to non-engineers, so the gate numbers become decidable.

## Arbitration rules for acceptance disputes (recommend writing them into the minutes)

1. Metric definition conflicts → the Kickoff frozen version wins; new definitions go into the next pilot box.  
2. Sampling disputes → blind review by two people; a third breaks the tie.  
3. Failure caused by environment differences → first rule on whether it's an "environment assumption" problem, then rule on product failure.  
4. The sponsor verbally says "I think it passed" but the numbers miss the bar → record it as a "business waiver"; do not rewrite the engineering gate history.

Acceptance without arbitration rules ends up as the impression score of whoever ranks highest.

## References and sources

- Original synthesis: pilot acceptance gates and evidence (this note)  
- In this knowledge base: From POC to production, Customer outcomes, the RAG evaluation notes  
- The client simulation and demo documents in the interview section
