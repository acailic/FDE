<!-- en-source: docs/01-角色认知/如何成为FDE.md sha256:eeb4422e073e694d90b7f7f8500eed23b101f65e7b41d96e354e7260845b9066 -->
# How to become an FDE

> Original source: The Forward Deployed (https://www.theforwarddeployed.io/), the "How to Become an FDE" and "Companies hiring FDEs" sections, translated in full and adapted.
>
> How it complements the existing files: [Capability model and growth path](./capability-model-and-growth-path.md) covers what the capabilities look like and how to self-assess, and [Company map and role differences](./company-map-and-role-differences.md) covers employer types and interview differences; this piece focuses on the career-change path, resume rules, and where to look for jobs — it turns the other two into action.

---

## 1. The hiring thesis

An FDE is hired to make a valuable system run under the customer's real constraints. Your roadmap therefore needs to supply evidence on three columns: engineering depth, customer judgment, and production ownership. Courses can only fill a vocabulary gap; only genuinely delivered work fills the evidence column.

---

## 2. Pick the gap to fill based on your background

| Starting point | Likely strengths | Gaps to fill |
|------|------------|--------------|
| Software engineer | Production code and system design | Customer discovery, ROI, scoping under ambiguity |
| ML/AI engineer | Models, data, evaluation | Enterprise integration and stakeholder ownership |
| Data engineer | Integrations, pipelines, messy systems | Product judgment and user adoption |
| Solutions engineer / architect | Customer communication and architecture | Sustained ownership of production code |
| Consultant | Ambiguity, executive communication, delivery | Hands-on engineering depth |
| New graduate | Learning speed and flexibility | Production experience and credible customer evidence |

---

## 3. The four-step roadmap

### 3.1 Clear the engineering baseline

You should be able to build and debug a small service, work in an unfamiliar codebase, design an integration, use SQL, reason about APIs and data flows, and explain reliability trade-offs. For AI-adjacent roles, add retrieval, tool calling, evaluation, guardrails, observability, cost, and deployment. Start with AI Systems.

### 3.2 Learn the customer lifecycle

Practice turning a feature request into: one user, one workflow, one constraint, one measurable outcome, one first release, one adoption plan, and one handoff. The Customer Outcomes section teaches the full arc.

### 3.3 Create production evidence

Add one real user, one real constraint, one quality metric, and one operational responsibility to work that is already underway. A simple integration used by a real team beats a polished demo nobody depends on. Use Build the Evidence to plan the work and keep a decision log.

### 3.4 Prepare for real interview loops

Clear the coding baseline first, then focus on decomposition, customer pushback, unfamiliar code, production system design, and company-specific motivation. The Interview Guide maps the signals, and the practice sections provide timed training.

---

## 4. What current employers signal

Employers differ. OpenAI's public FDE description emphasizes end-to-end ownership from discovery and scoping through building and production go-live; Anthropic's Applied AI roles emphasize customer embedding, ambiguity, and production artifacts within the customer's ecosystem. Re-check the latest postings, since titles, experience bands, and team structures all change. OpenAI careers · Anthropic careers.

---

## 5. Resume rules

Lead with a customer or user outcome, name the system and constraints, state what you personally owned, and show how it was measured. Keywords get you found; evidence wins interviews.

### 5.1 Bullet structure

Use this order: an owned action + a hard environment + an engineering decision + a measurable result. Example: "Led the deployment of a retrieval assistant across 18 support teams; built permission-aware data ingestion and a 240-question regression set, cutting median response time by 38% while keeping groundedness above the launch threshold." That one sentence shows ownership, integration, evaluation, adoption, and a business outcome — without ever claiming to be forward deployed.

### 5.2 What to present

- Client-facing discovery, technical scoping, solution design, and expectation management.
- Production code, integrations, data pipelines, APIs, deployments, monitoring, and incident response.
- AI evaluations, guardrails, retrieval quality, model trade-offs, cost, latency, and human review.
- Adoption, time saved, revenue generated, risk reduced, availability, quality, or any other measure the customer owns.
- One decision you made under ambiguity, and the option you turned down.

### 5.3 Before and after

| Weak | Stronger |
|----|------|
| Built a RAG chatbot with Python and a vector database | Delivered a permission-aware research assistant for 60 analysts; created retrieval evals and reduced failed searches by 31% |
| Worked with the customer to gather requirements | Restructured a customer-requested dashboard into an anomaly workflow, piloted it with two operators, and cut manual review time by 22% |
| Improved application performance | Introduced caching and model routing within a fixed budget, cutting p95 latency by 41% and the cost per completed task by 28% |

### 5.4 What to cut

Cut unsupported adjectives, sprawling tool lists, coursework that crowds out delivered work, and bullets where the team is the only actor. Keep a tool when it explains a decision or satisfies a job requirement. If your strongest story is still a side project, improve the evidence first and polish the wording second; Build the Evidence shows how.

---

## 6. The salary guide (temporarily offline)

This site's "salary guide" section is temporarily offline: the original consists of a single note saying it is on hold pending source verification and the upcoming release of the site's data use and privacy policies, and that it will return with the same public, dated, source-by-source data. For current salary ranges, go straight to the employer's own job postings — US pay transparency laws require the listing itself to contain a salary range.

---

## 7. Companies hiring FDEs

### 7.1 Freshness policy

This page links to official job searches instead of copying openings that may expire tomorrow. Companies listed here have publicly used the FDE title or a close deployment-style title; a link does not mean every location has openings today.

### 7.2 Where to search

| Company/family | Titles to search | Official source |
|-----------|--------------|----------|
| Palantir | Forward Deployed Software Engineer, Deployment Strategist | Palantir careers |
| OpenAI | Forward Deployed Engineer, Solutions Architect, deployment roles | OpenAI careers search |
| Anthropic | Forward Deployed Engineer, Applied AI, Solutions Architect | Anthropic careers |
| Google Cloud | Forward Deployed Engineer, Customer Engineer, Applied AI | Google careers |
| AI and data startups | Forward Deployed Engineer, Applied AI Engineer, Field Engineer | Use the company's own careers page |

### 7.3 Search for near-equivalent titles

The same work shows up under titles like Applied AI Engineer, AI Deployment Engineer, Field Engineer, Resident Engineer, Solutions Architect, Implementation Engineer, Customer Engineer, and Deployment Strategist. Filter by responsibilities: direct customer work, production code, integration, discovery, go-live, adoption, and feedback flowing back into the product. Exclude purely supportive or quota-carrying roles — unless that is exactly the career you want.

### 7.4 Evaluate a posting

- Does it explicitly require delivering production code, or only demos and advice?
- Is the role pre-sales, post-sales, or responsible for the whole customer lifecycle?
- How much travel is expected, how many customers at a time, and which locations are covered?
- What experience band, AI depth, security knowledge, and domain expertise does it actually require?
- How are adoption, availability, delivery, revenue expansion, and product feedback weighted?

### 7.5 Keep your research fresh

When you apply, save the posting as a PDF, record the date, and prepare against the responsibilities in that version. Company structures and interview loops change faster than "evergreen" career guides. Use Company Differences for background, then verify everything against the latest posting.

---

## 8. A 90-day action checklist (added by this knowledge base)

| Phase | Action |
|------|------|
| Day 1–30 | Self-assessment + a shortlist of target types; settle the problem statement with an internal/side project |
| Day 31–60 | Deliver a demonstrable slice (including an eval); write 5 STAR stories |
| Day 61–90 | Drill the rounds your target companies use; rework your resume around the JD's 10 keywords before applying |

For a detailed week-by-week calendar: [learning path for career changers](../00-getting-started/learning-path-career-changers.md). If the evidence is thin, build projects first and mass-apply later.

---

## 9. Do this right after reading

- [ ] Use §5 to rewrite your resume's strongest bullet as an outcome sentence  
- [ ] Save 2 target JD PDFs and date them  
- [ ] Check off where you currently stand on the 90-day checklist  

## References and sources

| Source | Link | How this piece uses it |
|------|------|----------|
| The Forward Deployed | https://www.theforwarddeployed.io/ | Full translation and adaptation |
| This article §8–9 | — | Original addition |
