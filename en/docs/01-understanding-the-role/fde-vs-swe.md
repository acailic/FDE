<!-- en-source: docs/01-角色认知/FDE与SWE对比.md sha256:921979c701d85fc3e90a565e5e9ba3edb420c10cbf733743d247aa3e904d0f65 -->
# FDE vs SWE

> Original source: The Forward Deployed (https://www.theforwarddeployed.io/), the "FDE vs Software Engineer" section, translated in full and adapted.
>
> How it complements the existing files: [What is an FDE](./what-is-fde.md) covers what the role is and what it does / doesn't do, and [Who fits and who doesn't](./who-fits-and-who-doesnt.md) offers a self-assessment checklist; this piece focuses on a dimension-by-dimension comparison of FDE vs SWE and adjacent roles, how to choose, and how to vet the quality of a given position. Together the three form a closed loop: awareness → self-assessment → choice.

---

## 1. The short answer

Software engineers usually maintain one reusable product or platform for a broad set of users. A Forward Deployed Engineer (FDE) owns a customer outcome end to end, often deep inside that customer's systems, and writes the code needed to make the product work there. Both are engineering roles; the difference lies in the operating environment and the definition of success.

---

## 2. The differences in practice

| Dimension | Forward Deployed Engineer | Software Engineer |
|------|---------------------------|-------------------|
| Primary customer | An assigned customer or a small portfolio of them | The product's broader user base |
| Work input | Ambiguous business problems | Product roadmap, platform requirements, or technical plans |
| Coding | Integrations, prototypes, workflows, production fixes | Product features, services, platforms, infrastructure |
| Success criteria | Adoption, operational outcomes, availability, scale | Product metrics, reliability, delivery, maintainability |
| Environment | Customer data, permissions, politics, legacy systems | The company's own stack and engineering organization |
| Travel | Sometimes heavy, and role-dependent | Usually limited |
| Feedback loop | Immediate and customer-specific | Aggregated through product, research, support, and telemetry |

---

## 3. The incremental value of the FDE

The core increment the FDE brings is not expressive power but accountability for the messy gap between "a product that works in a demo" and "a system the customer can rely on". The Pragmatic Engineer's role analysis describes the FDE as a hands-on engineer writing code on customer infrastructure, in contrast to advisory roles that stop at recommendations. That means data access, integration, scoping, adoption, and handoff are part of the engineering work itself, not dependencies owned by someone else. See The Pragmatic Engineer's FDE analysis.

---

## 4. Which role fits you

Pick the FDE path if you enjoy incomplete specs, direct accountability to a customer, short feedback loops, and switching between code, architecture, and stakeholder judgment. Pick the traditional SWE path if you prefer deep ownership of a reusable codebase, a more stable technical surface, and measuring impact through leverage across many users. Neither is inherently more "technical" than the other. A weak FDE role can degrade into support or consulting under an engineer's title; a strong FDE role gives you real production-grade ownership.

---

## 5. How interviews differ

A standard SWE interview usually centers on coding, system design, and behavioral evidence. FDE interviews keep those as the baseline but additionally probe decomposition under ambiguity, handling customer pushback, integration judgment, trade-offs in production AI, and the ability to narrate your work out loud while doing it. Use the FDE Interview Guide for a map of the interview rounds, and Are You Ready? as a readiness self-check.

---

## 6. The simplest litmus test

Ask three questions: Does the role own production code in the customer's environment? Is it primarily pre-sales or post-sales? Is success measured by quota and technology adoption, or by delivered operational outcomes? The title is far less reliable than the answers.

---

## 7. Role comparison

| Role | Typical stage | Production code ownership | Primary measures |
|------|----------|----------------|--------------|
| Forward Deployed Engineer | Mostly post-sales, sometimes late in pre-sales | High | Customer outcomes, adoption, availability |
| Solutions Engineer / Sales Engineer | Pre-sales | Usually demos, proofs of concept, and technical validation | Revenue support, win rate, quota impact |
| Solutions Architect | Pre-sales or post-sales design | Usually advisory or reconfiguration | Architectural fit, successful implementation |
| Implementation Engineer | Post-sales | Depends; often integrations and configuration | Time to go-live, completeness, stability |
| Consultant | Project-based | Depends on the contract | Deliverables, utilization, customer satisfaction |

---

## 8. Where the boundaries blur

Companies often use the same title for different jobs. The Pragmatic Engineer offers the most useful distinction: a solutions architect is usually advisory, while an FDE is expected to write code directly on customer infrastructure and operate under greater ambiguity. Some startups call their deeply technical pre-sales roles FDE; others call their genuine deployment roles solutions engineering. Look at responsibilities, compensation, and success metrics, not just the title. Source.

---

## 9. Questions to ask before accepting the title

- What fraction of the week goes to hands-on coding, integration, customer meetings, and internal coordination?
- Who owns the code after go-live? Does it flow into the core product, or stay customer-specific?
- Does the role carry a quota, commission, utilization targets, on-call duties, or adoption targets?
- How many customers does one engineer support at a time? How much travel was there last quarter?
- What did the last successful engagement actually change for the customer? And how was that measured?

---

## 10. Career implications

When the role includes real ownership, FDE experience compounds toward technical leadership, product, startups, applied AI, and customer-facing engineering. Solutions-type roles compound toward go-to-market architecture, enterprise sales leadership, and partner and customer strategy. The best choice is the work you will actually be doing, not the prestige attached to a title.

---

## 11. Career-change decision matrix (for yourself)

Score each statement 1–5 (5 = very true of me):

| Statement | Score |
|------|-----|
| I am willing to be on the hook for a single customer's outcome | |
| I enjoy finding a way through legacy systems | |
| I can turn conflict into a decision memo | |
| The reusable platform excites me more than this one customer | |
| I want my weeks to be mostly code review, with few customer meetings | |

Interpretation: high on the first three and low on the last two → lean FDE; the reverse → lean product SWE; high on both → check the specific JD's customer share versus coding share.

---

## 12. Resume and narrative differences

| Material | SWE emphasis | FDE emphasis |
|------|----------|----------|
| Project description | Scale, performance, abstraction | Customer problems, constraints, adoption metrics |
| Tech list | Deep stack | Stack + integrations / permissions / evals |
| Results | QPS, latency, coverage | Go-lives, adoption rate, incidents avoided, reusable contributions back |
| Stories | Elegant design | Pushing back on scope, hostile stakeholders, HITL decisions |

The same experience can be rewritten into either narrative — use the lens of whichever one you are applying to.

---

## 13. Do this right after reading

- [ ] Apply the three questions from section 6 to the 2 JDs you are looking at  
- [ ] Fill in the matrix from section 11  
- [ ] Rewrite an old project story through the FDE lens (metrics + constraints + outcome)  

## References and sources

| Source | Link | How this piece uses it |
|------|------|----------|
| The Forward Deployed | https://www.theforwarddeployed.io/ | Full translation and adaptation |
| This article §11–13 | — | Original extension |
