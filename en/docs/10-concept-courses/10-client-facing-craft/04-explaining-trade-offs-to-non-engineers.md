<!-- en-source: docs/10-概念课程/10-客户面手艺/04-向非工程师讲清取舍.md sha256:d54c656efc4c9e8c4734765639b6ec39979f08f6b9596de4960b05e4ab2e2714 -->
# 04 · Explaining trade-offs to non-engineers

One-line intuition: non-engineers don't need Transformer internals; they need to understand **in their units** — risk, money, time, control. A trade-off is a comparison of options, not an exhibition of jargon.

## Intuition

**Explaining trade-offs** = translating a technical decision into business consequences: with option A, what you gain, what you pay, what you give up. Recommended structure:

1. Background and goal (in their words)  
2. 2–3 real options (including "not doing it now")  
3. Per option: benefit / cost / risk / reversibility  
4. Your recommendation and the points where they must make the call  

Avoid: stack diagrams, acronym bombardment, false precision ("the accuracy is probably pretty high").

```mermaid
flowchart LR
  Tech[Technical options] --> Biz[Business consequences]
  Biz --> Trade[Explicit exchange]
  Trade --> Decision[Decision-ready question]
```

Unit conversion examples:

| Technical phrasing | Business phrasing |
|----------|----------|
| Raise recall | Fewer missed policy documents, possibly more noise |
| Human in the loop | Wrong answers don't reach the customer directly; a human adds 30 seconds |
| Air-gapped deployment | Data never leaves the campus, model iteration lags one release train |
| Prompt caching | Same prefix, cheaper and faster; changing the template needs care |

## Worked example (numbers/scenarios)

**Scenario A: self-hosted open source vs API**

For the CFO / risk:

- API: pay per use, fast frontier capability; data crossing the boundary needs contracts and legal.  
- Self-hosted: strong control, but it costs people, GPUs, on-call; total cost of ownership is often higher than "the token price it seems to be".  
Recommendation: regulated data goes VPC / self-hosted, general writing goes API — a **hybrid**, with a three-year cost band instead of a single point.

**Scenario B: latency complaint**

Don't start with the KV cache. Start with:

- Today P95=8s, users perceive it as "stuck"  
- Options: shorter answers / stream the first token / shrink retrieval / switch to a faster model  
- Each option's impact on "completeness, cost, engineering weeks"  
Then drill into the technology on demand.

**Scenario C: client simulation in an interview**

"What's the cost?" → answer in their risk unit: "the liability of one wrong answer vs hiring one more reviewer" — see the scoring rubric in the client simulation drills.

## Trade-offs interviewers ask about

1. **Is simplifying the same as lying?**  
   - Simplification is layering; list the assumptions underneath. Integrity is being able to drill down when pressed.  

2. **Stakeholders speak different languages**  
   - Same trade-off table, different covers: security reads residency, the business reads adoption, finance reads unit economics.  

3. **Pushed to pick "the best"**  
   - Response: under constraint X the optimum is Y; if the constraint changes, the conclusion changes.  

4. **They don't understand but nod along**  
   - Have them restate the decision in their own words; if they can't restate it, you haven't explained it yet.

## How FDEs use this in the field

- **Before the meeting**: one one-page option table, no long decks.  
- **During the meeting**: the decision question first, the technical appendix after.  
- **After the meeting**: minutes record only "what was chosen, what was given up, who owns it".  
- **Taboo**: using a confident tone to cover uncertainty; write uncertainty as ranges plus a validation plan.

## Related notes in this knowledge base

- Same track: [05 Deployment decision rights](./05-deployment-decision-rights.md), [06 AI benefits realization](./06-ai-benefits-realization.md), [07 Stakeholder management](./07-stakeholder-management.md)  
- Delivery: [Customer communication and resistance handling](../../02-delivery-methodology/customer-communication-and-resistance-handling.md), [Consulting mindset and the soft skills stack](../../02-delivery-methodology/consulting-mindset-and-soft-skills-stack.md)  
- Concepts: [Enterprise deployment model selection](../01-llm-and-genai-fundamentals/29-enterprise-deployment-model-selection.md), [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md), [Deployment models: SaaS, BYOC, on-prem, air-gapped](../04-production-system-design/18-deployment-models-saas-byoc-onprem-air-gapped.md)  
- Interviews: [Client simulation drills](../../04-interviews/customer-simulation-drills.md), [Values and hiring manager drills](../../04-interviews/values-and-hiring-manager-drills.md)

## Going deeper: one-page trade-off table template

| Option | Business benefit | Cost | Risk | Reversibility | Timeline |
|------|----------|------|------|--------|------|
| A | | | | | |
| B | | | | | |
| Do nothing | Keep the status-quo baseline | 0 engineering | Competition / staffing | — | — |

### Rules for using metaphors

- Good metaphor: maps one relationship (error budget ≈ quota).  
- Bad metaphor: turns a serious risk into entertainment ("AI is like magic").  
- Right after a metaphor, return to numbers and owners.

### The 30-second structure (interview)

"The goal is…; the options are…; I recommend… because of risk/cost…; what I need you to decide is…."

## Recap

Trade-off communication is the FDE's product surface. The next note makes "who can decide the deployment shape" explicit — decision rights determine the timeline more than architecture diagrams do.

## One decision, three audiences

**Should the deployment be air-gapped?** (same facts, three covers):

- For security: attack surface, residency, audited egress  
- For the business: iteration speed, feature lag, whether the pilot shows results this quarter  
- For finance: hardware / staffing TCO vs a three-year band of cloud API costs  

Never give three meetings three mutually contradictory "optimums"; where they conflict, escalate to D on the decision rights table.

### Check whether you made it clear

- Can they restate the options and what was given up?  
- Can the decision question be read aloud in one sentence?  
- Do the numbers carry a source date?

## References and sources

- Original synthesis: translating technical trade-offs into business language, and the one-page table (this note)  
- In this knowledge base: client communication, unit economics, deployment models, client simulation  
- Practice material for behavioral questions of the "explain limitations to non-technical stakeholders" type
