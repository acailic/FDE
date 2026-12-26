<!-- en-source: docs/00-导读/如何使用本仓库.md sha256:6c26010934639137cf05a2f27472a3071ff06ea70eea979fa871d3ee7571638d -->
# How to use this repository

This repository is a Chinese-language knowledge base for the **FDE (Forward Deployed Engineer, the engineer who deploys AI at the customer's front line)**. The goal is not to "get through a pile of concepts"; it is: **after finishing the core modules you can deliver, you can interview, and you can get to work**.

## 1. First, pick your reader path

| Profile | Path | Estimated effort |
|------|------|----------|
| Backend/full-stack experience, preparing to move into FDE or interview | [Learning path: career changers](./learning-path-career-changers.md) | 4–8 weeks (1–2 hours a day) |
| Weak at programming, want to build the big picture first | [Learning path: beginners](./learning-path-beginners.md) | 2–4 weeks of catch-up first, then merge into the career-changer path |
| Interview in two weeks | [Interview mastery](../04-interviews/interview-overview-and-company-comparison.md) + [interview prep plan](../04-interviews/4-6-week-interview-prep-plan.md) + [09 Interview questions](../09-interview-questions/README.md) | An intensive 2–4 weeks |
| Already on the job | [Delivery methodology](../02-delivery-methodology/discover-design-deploy-review.md) + [Toolbox](../08-toolbox-and-checklists/README.md) | Consult as your project pace requires |

Not sure whether FDE is for you? Start with the [who it suits and who it doesn't](../01-understanding-the-role/who-fits-and-who-doesnt.md) self-assessment.

## 2. Recommended reading order (Phase 1 core)

```text
00 Getting started (this article + the glossary)
  → 01 The role (know what you want to become)
  → 02 Delivery methodology (know how the field work gets done)
  → 03 AI in production (know how to choose a solution and get it live)
  → 04 Interview mastery (turn capability into interview performance)
  → 08 Toolbox (copy templates into real projects)
```

`05–07` were filled in during Phase 2: the deep-skill areas, industry cases, and close readings of English-language sources (including the [FDEInterviews public site map](../../../docs/07-外文精读/10-FDEInterviews公开站点地图.md)). The spoken-answer questions are in [09 Interview questions](../09-interview-questions/README.md); **systematic coverage of 171 concepts** is in [10 concept course](../../../docs/10-概念课程/README.md) (an original Chinese-language course mapped against the ten tracks of the public course). Suggested flow: **build intuition with the concept course → learn go-live from the production notes → drill spoken answers with the interview questions**. Finish the four core modules first, then go into 10 by weak spot, so you don't get lost at the start.

## 3. How to read a "core must-read"

Plan **30–45 minutes** per article:

1. **Scan the headings and checklists**: look at the in-article checklists / decision trees first to build a map
2. **Read the steps and examples closely**: especially the dialogue examples and failure modes
3. **Do one hands-on pass**: complete the end-of-article actions (write a one-page discovery note, sketch an architecture, practice one Decomposition)
4. **Track sources**: for viewpoints from English-language sources, go by "References and sources"; open the original when you need details

## 4. Document conventions

- **Chinese is the primary language**; proper nouns stay in English (FDE, RAG, Eval, Decomposition)
- **"References and sources" at the end of each article**: links and how to use them (synthesis / close-reading points)
- **Templates**: explained in the `08` toolbox folder; copy-ready bodies live in `docs/templates/`
- **Terminology**: the [Glossary](./glossary.md) is always the authority

## 5. Learning artifacts (build your own folder)

After Phase 1, your personal notes should ideally contain:

| Artifact | Source section |
|--------|----------|
| Career-change self-assessment + shortlist of target companies | 01 |
| A Discover note for a fictional client | 02 |
| A RAG/Agent decision path with a simple sketch | 03 |
| 5 STAR stories + recordings of 3 Decomposition questions | 04 |
| A filled-in POC acceptance form / go-live checklist | 08 |

Having these artifacts puts you closer to a working state than "having collected lots of links" does.

## 6. Phases and updates

| Phase | What you can use today |
|------|----------------|
| Phase 1 | Skeleton + role / methodology / AI in production / interviews + tool templates |
| Phase 2 (complete) | Industry cases ×6, English-source close readings ×7, deep-skill areas (data stack / SSO / networking / change management / productization) |

See [CONTRIBUTING.md](../../../CONTRIBUTING.md) in the repository root for how to contribute.

## 7. Site and local preview

- Online: see the repository README / GitHub Pages address  
- Local: open `index.html` with Docsify as described in the root README  
- Sidebar: `_sidebar.md`; if you can't find a document, search file names first, then titles  

---

## 8. Common usage mistakes

| Mistake | Correction |
|------|------|
| Reading from 00 to 08 in directory order without producing anything | Complete at least one end-of-article action per chapter |
| Only bookmarking the English-source close readings | Turn each close reading into a spoken case answer or a guardrails checklist |
| Copying templates without filling them in | Fill one out with a fictional client — far more useful than an empty template |
| Skipping 02 and going straight to grinding interview questions | Without delivery vocabulary, your behavioral interview comes up empty |

---

## 9. Do this right after reading

- [ ] Pick your reader path and put it on your calendar  
- [ ] Create a private "artifacts" folder (see §5)  
- [ ] Open the glossary and mark 10 unfamiliar terms  

## References and sources

This article is an original getting-started note.
