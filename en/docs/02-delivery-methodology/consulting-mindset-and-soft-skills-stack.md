<!-- en-source: docs/02-交付方法论/咨询思维与软技能栈.md sha256:de81e2c80e98676d5aa5fe5a839774085704b9fbf272c169252e136cda81b928 -->
# Consulting mindset and the soft skills stack

> Compiled from Awesome FDE Phase 3 and "Soft Stack".  
> The FDE is a "technical diplomat": until the people problems are solved, the technical solution never reaches production.  
> Pairs with [client communication](./customer-communication-and-resistance-handling.md) and [requirements discovery](./discovery-and-problem-decomposition.md).

---

## 1. Core mental models

| Framework | How to use it |
|------|------|
| **MECE** | Mutually exclusive and collectively exhaustive: split "the AI strategy" into non-overlapping technical workstreams |
| **Pyramid Principle / BLUF** | Conclusion first; executives want the "so what" before the "how" |
| **80/20 scope** | Find the 20% of features that solve 80% of the pain; avoid gold-plating |
| **Five whys** | Find the root cause, not the surface feature |
| **Requirements translation** | "We want to be more efficient" → an actionable technical PRD / tickets |

**The Delta (gap) concept** (Palantir usage): the gap between the product's out-of-the-box capability and the customer's mission success — the FDE's glue engineering is built right in that gap.

---

## 2. Three diagnostic questions (when the customer asks for a feature)

1. **Where is the authoritative source?** If it's an Excel on someone's desktop, the project is already high-risk  
2. **What does inaction cost?** That defines priority and the strength of sponsorship  
3. **Who runs it on Day 2?** With no internal owner, the project dies after you leave  

---

## 3. Frontline discovery checklist (before writing code)

### Administration and politics

- [ ] Who is the champion (the internal driver)?  
- [ ] Who is the most likely blocker (IT/legal, etc.)?  
- [ ] Is success lower latency, higher accuracy, or fewer heads?  

### Data and security

- [ ] Classification: PII / PHI / Secret?  
- [ ] Ingestion: streaming or batch?  
- [ ] Do we need VPC SC / DLP?  

### Infrastructure

- [ ] Are the cloud project roles sufficient?  
- [ ] Private cluster / VPN / Interconnect?  
- [ ] Is the GPU quota enough?  

The full template is in [the site survey template guide](../08-toolbox-and-checklists/site-survey-and-scope-document.md).

---

## 4. The trust formula (Trusted Advisor)

\[
Trust = \frac{Credibility + Reliability + Intimacy}{Self\text{-}Orientation}
\]

Lower "self-orientation": focus on the customer winning, not on stacking up a list of product features.

---

## 5. Key deliverables

| Deliverable | What it does |
|------|------|
| **SOW** | Guardrails against scope creep |
| **MVA (minimum viable architecture)** | The simplest cloud architecture that proves value within 30 days |
| **Value-narrative demo** | Not a feature theme park, but the story of dirty legacy → clean insight |
| **ADR** | Records "why this design was chosen" |

---

## 6. Red flags (escalate immediately during discovery)

1. "The data will be ready in two weeks" (almost never)  
2. "We don't need a project manager on our side" (focus drifts easily)  
3. "Let's just casually run it on-prem first" (often masks a deep distrust of the cloud, and jams up later)  

---

## 7. Recommended reading

| Book/article | Link |
|------|------|
| The Trusted Advisor | https://trustedadvisor.com/books/the-trusted-advisor |
| Pyramid Principle summary | https://medium.com/lessons-from-mckinsey/the-pyramid-principle-f0885dd3c5c7 |
| The McKinsey Way | In print |
| Good Strategy / Bad Strategy | In print |
| Architecture Decision Records | https://github.com/joelparkerhenderson/architecture-decision-record |
| How to Win Friends… | Still useful when handling resistant IT |

## References and sources

| Source | Link | Used in this piece |
|------|------|----------|
| Awesome FDE — Consulting / Soft Stack | Compiled notes | Chinese-language compilation |
| Palantir Dev vs Delta | https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87 | Delta concept comparison |
