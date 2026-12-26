<!-- en-source: docs/08-工具箱与清单/现场勘察与范围文档.md sha256:cb1d010e8626a370c5f2ac62b3542e00bd99dfcfe13672ef5b8b342acf57b898 -->
# Site survey and scope documents

> The template bodies are in `docs/templates/`. Compiled and expanded from Awesome FDE Artifact Templates.

Field documents are not about "writing prettily" — they **define reality, manage expectations, and leave evidence**. The three below cover discovery → scope contract → executive sync.

| Document | Copyable template | When to use |
|------|------------|--------|
| Site survey | [SiteSurvey.md](../../../docs/templates/现场勘察SiteSurvey.md) | Week 1, before writing code |
| Technical scope / PRD | [PRD.md](../../../docs/templates/技术范围PRD.md) | Before entering the Pilot, as the "contract" |
| Executive weekly report WES | [WES.md](../../../docs/templates/高管周报WES.md) | Weekly/biweekly to the sponsor |

Also: for architecture sketches, draw your own Mermaid following the templates' approach; for day-to-day decisions use the [decision memo](../../../docs/templates/决策备忘录.md); for defining the problem use the [problem statement](../../../docs/templates/问题陈述.md).

---

## 1. Site survey

**Purpose**: nail down the "messy reality" before you start building — data, security, deltas, quick wins.

**Signs of a good survey**

- It names the System of Record and its data-quality issues, not "we have a lot of data"  
- It states connectivity and identity constraints, not "it should be able to connect"  
- It names product gaps and the proposed glue  
- It has a small win that can be verified in Week 2  

For the detailed items, see the template; for interview questions, see [Discovery interview outline](./discovery-interview-outline.md).

---

## 2. Technical scope / PRD

**Purpose**: define success that can be measured, phases that can be cut, and a fenced scope.

**Must include**

1. Users and actions  
2. Eval pass bar (retrieval/latency/grounding, etc.)  
3. Phases (MVP → Scale)  
4. **Out of Scope**  

A PRD without Out of Scope is an open invitation to scope creep.

---

## 3. Executive weekly report WES

**Purpose**: prove with value and risk that the contract deserves renewal — not pile up hours.

Structure: value (metrics) → risks and what you need from the sponsor → the Day 30 horizon.  
Relation to the everyday [Weekly report template](./weekly-report-template.md): the WES is shorter and more decision-oriented; engineering details go in links.

---

## 4. Suggested cadence

| Week | Documents |
|----|------|
| 1 | Site survey + problem statement |
| 2–3 | Technical scope PRD + POC acceptance checklist |
| Ongoing | Weekly report / WES |
| Gate | POC acceptance / Go-live |

---

## 5. "Definition of done" for the three documents

| Document | Definition of done |
|------|----------|
| Site survey | The customer's technical owner has read it; open questions have owners; the quick win can be demoed |
| Technical scope | Eval bar and Out of Scope in writing; confirmed by signature or email from both sides |
| WES | The sponsor can read it in 3 minutes and knows whether to act |

---

## 6. Do this right after reading

- [ ] Copy the three templates into your project folder  
- [ ] Fill in the Site Survey's "Delta" and "Quick Win" sections first  
- [ ] Write a WES for a fictional customer and have a friend play the sponsor and poke holes  

## References and sources

Awesome FDE — Artifact Templates (compiled and expanded in Chinese).
