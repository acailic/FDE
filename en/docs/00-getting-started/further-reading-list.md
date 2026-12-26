<!-- en-source: docs/00-导读/扩展阅读清单.md sha256:c4414a0b38479a1261314a1905094b9181b34993d3aeb476c4692978fc90f4c2 -->
# Further reading list

> Compiled from the Awesome FDE Comprehensive Reading List. It helps you move from "can write code" to "systems architect + strategist."  
> For the dedicated close-reading notes see [07 close readings](../../../docs/07-外文精读/README.md).

---

## 1. The FDE canon (books)

| Book | Why it matters |
|----|----------|
| [Designing Data-Intensive Applications](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) (Kleppmann) | The "bible" of data systems |
| [The Trusted Advisor](https://trustedadvisor.com/books/the-trusted-advisor) (Maister) | Trust, more than code, decides success or failure |
| [The Pyramid Principle](https://www.amazon.com/Pyramid-Principle-Logic-Writing-Thinking/dp/0273710516) (Minto) | The standard for executive communication |
| [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) (Hohpe) | The glue for legacy systems |
| [Staff Engineer](https://staffeng.com/book) (Larson) | Field leadership at Staff+ scope |

---

## 2. Foundational papers

| Paper | Link | Relevance |
|------|------|------|
| The Google File System (2003) | https://research.google.com/archive/gfs-sosp2003.pdf | Object storage lineage |
| Bigtable (2006) | https://research.google.com/archive/bigtable-osdi06.pdf | NoSQL lineage |
| Attention Is All You Need (2017) | https://arxiv.org/abs/1706.03762 | Transformer |
| ReAct (2022/23) | https://arxiv.org/abs/2210.03629 | Agent reasoning + action |

---

## 3. Podcasts / newsletters / blogs (high signal)

**Podcasts:** Latent Space, The Cognitive Revolution, Software Engineering Daily, Data Engineering Podcast  

**Newsletters:** Import AI, GCP Weekly, Interconnects, The Pragmatic Engineer, The AI Engineer (Paolo Perrone)  

**Blogs:** The Morning Paper archive, Eugene Yan, [Keeping-Learning](https://github.com/pierpaolo28/Keeping-Learning)  

---

## 4. Industry "gold standard" articles (must-read entry points)

| Article | Link |
|----|------|
| The public FDEInterviews catalog (question-bank tracks / course syllabus / must-do question titles) | https://fdeinterviews.com/essentials ; cross-referenced in this repo as [close reading 10](../../../docs/07-外文精读/10-FDEInterviews公开站点地图.md) |
| Palantir: Dev vs Delta | https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87 |
| OpenAI Customer Stories | https://openai.com/customer-stories |
| Google Cloud Architecture | https://cloud.google.com/architecture |
| Anthropic: Evaluating AI Agents | https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents |

---

## 5. How to read (avoid bookmark-style learning)

| Material type | How to read | Output |
|----------|------|------|
| Books (DDIA etc.) | Pick chapters by your current project's sticking points; no need to finish in a year | One page of "the 5 points relevant to my field work" |
| Papers | Read the problem and the assumptions; don't memorize formulas | A one-sentence analogy you can use in interviews |
| Podcasts | Listen on your commute; note 1 idea worth trying | One experiment for next week |
| Customer stories | Look for constraints and adoption, not architecture diagrams to copy | Fill in the case-notes template |

**Rule:** after finishing each piece, you must leave a note that can be linked to a project or an interview; otherwise it doesn't count as read.

---

## 6. A 12-week reading rhythm (illustrative)

| Weeks | Focus |
|----|------|
| 1–2 | Dev vs Delta + selected chapters of The Trusted Advisor |
| 3–4 | DDIA: the storage and retrieval chapters |
| 5–6 | Anthropic Evals + cross-reading this repo's Eval notes |
| 7–8 | A skim of the EIP patterns + mapping them onto your own project's integrations |
| 9–10 | Every public Customer Story from one target company |
| 11–12 | Selected chapters of Staff Engineer + a review of your reading notes |

---

## 7. Do this right after reading

- [ ] Pick 1 book from §1 and set the 2 chapters to read this month  
- [ ] Pick 1 customer story from §4 and take three-line notes: "constraints → architecture → adoption"  
- [ ] Delete 3 "read later" links you have never opened  

## References and sources

Awesome FDE — Comprehensive Reading List (Chinese-language compilation); the original curator is covered in the [close-readings overview](../../../docs/07-外文精读/08-Awesome-FDE课程体系总览.md). §5–7 are original extensions.
