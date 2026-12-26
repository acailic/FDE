<!-- en-source: docs/01-角色认知/公司图谱与岗位差异.md sha256:21fc9aac9efb93badd20567b25773a269b7f38c00c5f1d6843217e7abf8205cd -->
# Company map and role differences

Different companies use near-identical "FDE" titles, but their **interview loops, day-to-day mix, and tech stacks** differ a lot. Align on the type before applying, so you don't prep with the wrong strategy.

> Public information shifts with teams and years; **treat the recruiter's description as the source of truth**. What follows is a composite picture from 2025–2026 public reporting and community information.

---

## 1. A map of four employer types

```mermaid
flowchart TB
  subgraph productAI [Product-first AI companies]
    OpenAI[OpenAI FDE]
    Anthropic[Anthropic Applied AI]
  end
  subgraph platform [Platforms and data]
    Databricks[Databricks and others]
    Scale[Scale and others]
  end
  subgraph classic [Classic forward-deployed]
    Palantir[Palantir FDSE]
  end
  subgraph cn [Closest China equivalents]
    CN[Applied AI delivery / solutions engineering]
  end
```

| Type | Representative | Focus of the work | Interview emphasis |
|------|------|----------|----------|
| Classic forward-deployed | Palantir FDSE | Complex institutions, data fusion, ownership, and decomposition | Coding + Decomposition + Learning |
| Product-first AI | OpenAI FDE | Landing GPT/agents in enterprises, productionization, and customer solutions | Take-home, RAG/evals, solution design |
| Safety-oriented AI | Anthropic Applied AI | Reliable, safe deployment in regulated environments | LLM system design, evals, values |
| Platform | Databricks and the like | Customer value on the lakehouse/ML platform | Data stack + solutions + engineering |
| China-side equivalent | Applied AI at big tech, delivery at AI startups | Industry solutions, private deployment, embedded accompaniment | Deep project dives, business understanding, productionization |

---

## 2. Palantir FDSE (a portrait)

**Character of the role**: high-intensity engineering plus decomposition of ambiguous problems; "becoming useful fast inside someone else's code and data".

**Commonly reported rounds** (synthesized from The Forward Deployed and others, as of roughly 2026):

| Stage | What it tests |
|------|--------|
| Recruiter | Motivation, and whether you accept the forward-deployed pace |
| Technical screen | Practical coding (often graph/data-leaning), sometimes SQL |
| Onsite | A combination such as Decomposition / Coding / Learning / Re-engineering |
| Hiring manager | Sense of mission, ownership, open-ended questions |

**What it means for prep**: algorithms can be studied, but practice **narrating a Decomposition out loud** and **reading an unfamiliar codebase and extending it within 1 hour**. See [Decomposition](../04-interviews/decomposition-interview.md) and [Coding and Learning](../04-interviews/coding-and-learning-rounds.md).

---

## 3. OpenAI FDE (a portrait)

**Character of the role**: embedding model capability into Fortune-scale workflows; emphasizing demonstrability, evaluability, and deployability.

**Commonly reported elements**:

| Stage | What it tests |
|------|--------|
| Recruiter | Why forward-deployed |
| Take-home | A real API-based artifact + a **screen-recorded demo** |
| Technical deep dive | RAG, fine-tuning trade-offs, guardrails, evals |
| Solution design | A solution for an open-ended customer scenario |
| HM / Values | Collaboration and values |

**What it means for prep**: building a small "production-shaped" project (eval + data boundaries + cost and latency + rollout) matters more than grinding problem sets. See [Take-home and demo](../04-interviews/take-home-and-demo.md).

---

## 4. Anthropic Applied AI / FDE (a portrait)

**Character of the role**: deploying Claude into enterprise environments safely and with proper evaluation; turning one-off projects into repeatable patterns.

**What community and public discussions often emphasize**:

- LLM system design (permissions, audit, HITL, monitoring)
- "Users liked the demo" is not enough — you need evals and failure analysis
- Behavioral: failed deployments, pushing back on unrealistic requests, mission alignment

**What it means for prep**: prepare 1–2 complete answers for "regulated or high-stakes scenarios" (legal contracts, financial analysis, internal knowledge bases, etc.).

---

## 5. Platform companies and others (brief table)

| Company/type | What you might touch all day | Relative difference |
|-----------|----------------|----------|
| Databricks and the like | Lakehouse, jobs, governance, AI features | A heavier data-engineering weighting |
| Scale and the like | Data, evaluation, government/enterprise scenarios | A wide spread of project types |
| Vertical AI startups | Accompanying a few large customers end to end | More of a "general practitioner", with fewer resources |

---

## 6. How China's near-equivalent titles map over

Chinese titles may include: applied algorithm engineer (delivery-oriented), solutions engineer, AI implementation consultant, resident R&D engineer, domain expert + engineer, and others.

| Signal you see in the JD | Closest to |
|------------------|--------|
| Long-term on-site work, acceptance criteria, private deployment | FDE |
| Pre-sales demos, bidding, winning deals | SE |
| Only paper-style model metrics, never reaching production | Research / shared-platform algorithm roles |
| Only standard SaaS configuration | Implementation consultant (may lack engineering depth) |

Career-change strategy: telling your story with this knowledge base's **methodology + AI in production + one demonstrable project** works better than agonizing over English titles.

---

## 7. Decision questions when choosing targets

1. Do you want **deep engineering** or **customer + AI solutions**?
2. Can you accept **travel / on-site work** and irregular hours?
3. Do you have **customer / cross-team outcomes you can narrate**?
4. Does the target company run **heavy algorithm interviews**? (Palantir's coding is harder; some AI companies lean more applied)

Produce one table: company → fit 1–5 → gaps → the rounds to prioritize in prep.

---

## 8. Quick prep-resource links (by type)

| Type | Read first |
|------|------|
| Palantir | [Palantir interview guide](../04-interviews/palantir-fdse-interview-guide.md), [Decomposition](../04-interviews/decomposition-interview.md) |
| OpenAI-type | [OpenAI guide](../04-interviews/openai-fde-interview-guide.md), [Take-home](../04-interviews/take-home-and-demo.md) |
| Anthropic-type | [Anthropic guide](../04-interviews/anthropic-fde-interview-guide.md), [Evals/guardrails](../03-ai-in-production/eval-and-guardrails.md) |
| Startups | [AI startup guide](../04-interviews/ai-startup-interview-guide.md), [customer simulations](../04-interviews/customer-simulation-drills.md) |
| Platform/data | [Snowflake/Databricks](../05-skill-building/snowflake-and-databricks-in-the-field.md), [data engineering](../05-skill-building/data-engineering-foundations-course.md) |

For a JD-language cross-reference: [Careers close reading](../../../docs/07-外文精读/06-各公司Careers岗位描述对照.md).

---

## 9. Target-company shortlist template

| Company | Type | Fit 1–5 | Gaps | First prep round | Travel OK? |
|------|------|----------|------|------------|----------|
| | | | | | |
| | | | | | |

Keep only the 2–4 companies with fit ≥3 and acceptable travel for deep applications.

---

## 10. Same title, different mission across companies (voices from the field)

> Added from [the South Park Commons FDE panel](https://www.youtube.com/watch?v=hWuoH-ODDNc). Aligning on a "mission sentence" before applying is more accurate than looking at titles alone.

| Company | The FDE mission in public discussions (paraphrased) | What it means for prep |
|------|------------------------------|----------|
| **RAMP** | The "sword and shield" for winning upmarket enterprise customers: FDEs charge into deals while protecting the core roadmap from being dragged down by enterprise customization | Emphasizes business outcomes, restraint about changing the core codebase, one engineer across several customers |
| **Nominal** | Help customers succeed + scout the product's frontier, then pull shared infrastructure back into the core product | Emphasizes generalizable implementations, "pulling the roadmap to the left", avoiding consulting drift |
| **Dataland** | The company's lifeline: build heterogeneous agents per customer, selling a working "workforce" rather than big-platform slideware | Emphasizes recurring value, a learning flywheel, and a meta-agent accelerating the next delivery |
| **OpenAI** | The enterprise "spearhead": (1) find repeatable problems for broad adoption; (2) chew on the hardest industries to push model boundaries | Emphasizes outcomes first, then scaling (product or post-training); able to say no to what "can't scale to ARR" |
| **Factory** | Deployed engineers are the product's spearhead, **not** a professional-services team that completes migrations for customers | Emphasizes flowing back into the product, automated assembly, and writing the ROI story clearly from day one |
| **Cognition** | Maximize the overlap between "product capability ∩ customer problems"; measure outcomes, not tokens | Emphasizes embedding into the backlog and turning field challenges into product evals |
| **Sierra** | Customer accountability in an agent engineering / outcome-based pricing context | Emphasizes outcome-based, not seats or pure usage |

**OpenAI's internal follow-up questions (same discussion, transferable):** Could this just be an extension of Codex (or of your platform primitives)? If not, does it have to be a standalone product? Could the model get smart enough to just be good at this? — Very useful when kicking off field projects.

**The boundary with SE / SA (per OpenAI's telling):** solutions engineering leans toward the pre-sales scaling motion; solutions architecture leans toward the post-sales scaling motion; the FDE is often **a separate business unit** that goes deep on a few engagements at a time, running pre-sales and post-sales as one motion, and must be able to say no to problems that are interesting but can't become recurring revenue.

---

## 11. Modern variants of the Palantir-style split

| Pattern | Who does what | Modern variant |
|------|----------|----------|
| Echo + Delta | Echo: relationships/use-case discovery; Delta: coded delivery | Still common, though JDs name them differently |
| Nominal Mission Ops + Mission Dev | Ops often have domain engineering backgrounds (mechanical/electrical, etc.); Dev write code | Splitting "understanding the user's workflow" from "writing the platform" |
| Dataland's "radical ownership" | After AI lowers the cost of code, trying to have one person hold all the context | Hard to hire for, but avoids purely non-technical people making value decisions |
| OpenAI | FDE + Echo (large accounts) + a few domain experts (chip verification, life sciences) | Generalist FDEs learn from the experts; experts don't replace generalists |

**Advice:** with any company, get clear answers to — where is the boundary between the customer's lead / SE / FDE / product? Can FDEs rotate with core engineering? How many accounts per person? How long is the expected embed?

---

## 12. A short history of the FDE "year" (to understand JD inflation)

> Added from [Sierra / Natalie Mirror's talk](https://www.youtube.com/watch?v=Byv311hdoHE). Merge every job posting and you get an absurd composite: "8 years Staff + 6 years direct sales + 4 years SA + ideally has taught" — that is exactly what title inflation feels like.

| Rough era (the Palantir storyline) | Where the FDE's main work sat |
|---------------------------|--------------|
| ~2008 | Closer to DevOps: deployment, stability, putting out fires in the middle of the night |
| ~2012 | DevOps + data integration; ontology modeling made data usable |
| Slate / Foundry | Making data produce decision value; discovering that "dashboards you can't write back to decay" |
| Around 2020 | Platformization and customer enablement (e.g. Airbus Skywise), reducing the reliance on "flying people to the site" |
| 2024–2026 | Title explosion; workloads stack rather than replace; agents / outcome-based pricing become everyday |

**JD-reading trick:** ask "which year's FDE is this company hiring for?" — integration-and-ops-leaning, data-ontology-leaning, agent-productionization-leaning, or customer-enablement-leaning? Then set your prep weights.

---

## 13. Do this right after reading

- [ ] Pick 2 employer types, not 20 company names
- [ ] Open a target company's latest JD and use this article's tables to mark the "coding / decomposition / take-home / safety" weights
- [ ] Use §10 to write one "mission-aligned" sentence for the target company; if you can't write it clearly, don't apply yet
- [ ] Fill in the shortlist template
- [ ] Move on to [Capability model and growth path](./capability-model-and-growth-path.md)

## References and sources

| Source | Link | How this piece uses it |
|------|------|----------|
| Exponent FDE 2026 Guide | https://www.tryexponent.com/blog/forward-deployed-engineer-interview-the-definitive-2026-guide-fde | Multi-company comparison survey |
| The Forward Deployed — Palantir | https://www.theforwarddeployed.io/interviews/palantir | Key points from a close read of the round structure |
| The Forward Deployed — OpenAI | https://www.theforwarddeployed.io/interviews/openai | Key take-home and deep-dive points |
| Reddit — Anthropic FDE discussion | https://www.reddit.com/r/OfferEngineering/comments/1uc8ocr/anthropic_forward_deployed_engineer_fde_interview/ | Survey of the Applied AI emphasis |
| YouTube — SPC FDE panel | https://www.youtube.com/watch?v=hWuoH-ODDNc | §10–11 multi-company missions and team structures |
| YouTube — Sierra / Natalie Mirror | https://www.youtube.com/watch?v=Byv311hdoHE | §12 the short history of FDE years |
| YouTube — Factory Deployed Engineering | https://www.youtube.com/watch?v=wpOA-UXynoM | §10 Factory's positioning |
| YouTube — Cognition on deployment engineering | https://www.youtube.com/watch?v=RVxym6mmIns | §10 Cognition's positioning |
| Each company's Careers pages | See [sources.md](../../../references/sources.md) | Official title cross-reference |
