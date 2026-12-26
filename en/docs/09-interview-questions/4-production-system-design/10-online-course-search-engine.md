<!-- en-source: docs/09-面试题/4.生产系统设计/10.为在线课程设计搜索引擎.md sha256:da58b0064e1d1263fadf5be6f59ea585e6317d86ad7a2c7a226b9e4fcb9eeab1 -->
# Design a recommendation engine for an online course (or e-commerce) catalog

> Background: new courses go live every week, and most browsing users are logged out or brand new. The most interesting difficulty in this problem is how to recommend anything when you have almost no user behavior signals. The other difficulty: you must not turn the catalog into clickbait bait content just to lift engagement.

**In one line (TL;DR)**
The system splits into two stages: a candidate generation module that blends collaborative-filtering embeddings with a content-based two-tower model, so brand-new courses and brand-new users can still be retrieved, followed by a ranking module whose objective is enrollment conversion, with course completion rate and refund rate as guardrail constraints rather than raw click optimization. Session and intent signals let logged-out, first-visit users take part in ranking; before the final list is returned, an explicit diversity control and business-rules layer is added on top.

---

## How to approach it

The core constraint is **signal sparsity**: a large share of visiting sessions are cold starts (no history), while the course catalog keeps evolving with new arrivals every week. So a purely collaborative-filtering system is precisely helpless with the new users and new items that carry the most commercial value.
Ask three things up front:

1. What share of sessions are cold starts (no history)
2. What the business objective is: enrollments, revenue, course completion, retention
3. The latency ceiling the frontend page allows

Then split **candidate generation** and **ranking** into independent stages, so retrieval recall and scoring can be optimized independently; **decide the business objective first, then choose the model**.

### Strong reference answer

The system splits into a [candidate generation] module plus a [ranking] module.
Candidate generation: shrink the full catalog of roughly 200,000 courses down to a few hundred plausible candidate courses within single-digit milliseconds; the ranking module scores those few hundred candidates with a heavier model.
Mixing the two is the classic mistake: you cannot run an expensive ranking model over the whole catalog, and traversing the full catalog with a simple retriever alone yields bland, heavily homogenized recommendations.

Candidate generation must blend multiple retrieval sources; do not depend on a single model:

- ✅ Collaborative filtering: a two-tower embedding model (user tower + item tower) trained on shared enrollments and co-browsing behavior, served with approximate nearest neighbor retrieval (HNSW / FAISS). This is the main retrieval path for established users and established courses that have history.
- ✅ Content-based retrieval: purpose-built for cold items and cold users. The item tower takes the course title, description, syllabus, instructor, category, difficulty level, and text embeddings. A course that went live an hour ago can be retrieved before anyone has interacted with it. This is the most important design decision in this problem.
- ✅ Session & co-occurrence sources: “users who viewed this course also viewed”, trending within a category, recently viewed → next likely view. For logged-out users and first-visit sessions, this retrieval path carries the highest weight.

> Original diagram converted to a Mermaid flowchart:

```mermaid
flowchart LR
    A[User + session context] --> C[Candidate generation]
    B[Catalog + content features] --> C
    C --> C1[Two-tower collaborative-filtering retrieval (ANN)]
    C --> C2[Content-based retrieval (cold start)]
    C --> C3[Session & co-occurrence retrieval]
    C1 & C2 & C3 --> D[~300 candidate courses]
    D --> E[Ranker: P(enrollment), E(completion)]
    E --> F[Diversity control + business rules layer]
    F --> G[Final recommendation list]
    G --> H[Click, enroll, refund, completion behavior logs]
    H --> C & E[Feedback for retraining]
```

The ranker can be a gradient-boosted tree model or a small deep neural network that scores each candidate course; features fall into three groups:

- User features: skill level, historical category preferences, price sensitivity, device
- Item features: rating, enrollment count, time since launch, price, completion rate
- Most important: **user-item cross features + session context** (time spent on the category page, the search query that brought the user here, courses already in the cart)
Cross features are where the real lift comes from; a model with only isolated user and item features is essentially ranking by popularity.

**Label design is the decisive point of this problem: do not train on clicks alone.**
A click only says “the cover image is attractive”; it does not mean “this course is worth buying”. Use tiered labels:

- Enrollment: strong positive
- Added to cart: weak positive
- Click: very weak positive
- Refund within the guarantee period: strong negative (even though a purchase did happen)

For the course setting, progress into the first module / course completion is an important quality signal and must enter the labels; optimize enrollment conversion alone and the model will aggressively recommend cheap, poorly reviewed, easily refunded courses.


Weight the labels by downstream value instead of assigning every interaction a flat 1.

Here is a concrete tiered label scheme (the values are tunable; **the ratios are the design core**):

- Enrollment: 1.0
- Added to cart: 0.3
- Click: 0.05
- Refund within the guarantee period: -1.0
- Completing the first module after enrolling: multiply that enrollment label by a 1.2 boost factor

The absolute values can be adjusted, but the ratios are what matter:
clicks weighted at 0.05 mean 20 clicks equal one add-to-cart, which keeps bait cover content from dominating the model's gradients; refunds marked at -1.0 mean the “enroll + refund” combination nets out to a zero total label, so such courses contribute no positive signal to the model.
Explaining the reasoning behind every weight ratio to the interviewer matters far more than naming a fancy ranking loss function — the loss function is, at bottom, just optimizing the business objective these numbers define.

Choose the optimization target deliberately:

- Engagement metrics (clicks, dwell time): easy to lift, but easily faked and gamed
- Conversion metrics (enrollments, revenue): the core business metrics, but samples are sparse; they can tempt the model into recommending low-quality, high-refund items
- Completion / retention: long-term value metrics, but the feedback loop is very slow

✅ The scheme: **the primary objective is predicting enrollment probability**, with completion rate and refund rate as guardrail constraints. This stops the model from inflating enrollments by pushing bad courses.
State it explicitly: **Primary metric: enrollments per session; guardrail metrics: refund rate, 30-day completion rate; launch bar: the primary metric improves while no guardrail metric gets worse**

| Objective | Strengths | Weaknesses | Role |
| ---- | ---- | ---- | ---- |
| Clicks / CTR | Dense, fast feedback | Rewards clickbait and bait covers | Weak feature, never the final objective |
| Enrollments / revenue | Core business metric | Sparse samples; favors high-refund bad courses | Primary optimization target |
| Completion / retention | Represents real long-term value | Very slow feedback (takes weeks) | Guardrail metric + basis for label reweighting |

### Cold start: two cases, handled separately

1. **Cold items (new courses)**: lean on the content tower, plus a dedicated exploration traffic quota: reserve a small share of impression traffic (ε-greedy or Thompson sampling) to show new courses and collect interaction data; within days the collaborative-filtering model can learn the new course's signal. Otherwise a new course never gets interaction data, can never be ranked, and the catalog slowly starves.
2. **Cold users (new users)**: lean on session and intent signals: the search query at entry, the category pages visited, the first 1–2 clicks — enough for the content-based ranker to personalize within the session; before any clicks exist, fall back to category favorites and editorially curated courses.

The diversity layer and the business rules layer sit between the ranker and the final returned results.
Ranking by pure relevance produces a pile of nearly identical Python courses from the same category. Use maximal marginal relevance (MMR) or category quota caps to break up the recommendation list.
Then layer business rules on top — rules the model should not have to learn implicitly:

- Do not recommend courses the user has already bought and owns
- Support promotional slots and contractually pinned instructor placement
- Filter geo-restricted and delisted/retired content
- Cap how many times courses from the same instructor may appear

Build this layer as a transparent post-ranking layer rather than model features, so the business can change the rules without retraining the model.

**Online experiment evaluation is the real acceptance gate**
Offline metrics: recall@k and MAP for the retrieval path; AUC and NDCG for the ranking path.
⚠️ But offline metrics only tell you the new model is consistent with historical logged behavior — and the historical logs themselves are already contaminated by the old model's exposure bias.
Validation has to go through an A/B test:

- Primary metric: enrollments per session
- Guardrail metrics: refund rate, 30-day completion rate, catalog coverage (watch for hit monopolization), latency
Run the experiment long enough to observe refunds (refunds lag clicks by several days).
The “CTR went up and the refund rate went up with it” scenario is exactly why we monitor conversion and refunds together instead of declaring success the moment engagement rises.

**Watch out for the feedback loop**
The samples the model trains on come from content it itself once exposed, so the model keeps amplifying its own past choices; niche categories quietly vanish from the training data.
Mitigations:

1. The exploration traffic quota mentioned above
2. Log propensity scores and use inverse propensity weighting (IPW)
3. Continuously monitor catalog coverage, so you notice the shrinking recommendation pool and the Matthew effect before the business does

Latency: ANN retrieval is single-digit milliseconds; ranking a few hundred candidates is tens of milliseconds; precompute user embeddings and cache popular lists to keep the cold-start path fast, with page p99 latency held around 100 ms.

---

## Follow-up questions interviewers commonly ask next

1. **Your CTR went up, but the refund rate went up too. What happened?**

The model learned to optimize clicks, not real user value. Change the optimization target to conversion, add refund and completion-rate guardrails, and reweight the labels so refunds become strong negatives. Clicks are a proxy metric, and the model gamed it.

2. **A new course launched and then got no traffic for weeks. Why? How do you fix it?**

Collaborative filtering cannot score it, because it has never seen any interaction data for it. Without a content tower and without an exploration quota, new items are structurally invisible. The content tower guarantees it can be retrieved; only after the exploration traffic collects interaction data can collaborative filtering learn from it.

3. **How do you recommend for a logged-out first-time visitor?**

Rely on session intent signals: the entry search query, category pages visited, and the first few clicks drive the content-based ranker to personalize within the session; zero-click fallback: category favorites and editorial picks.

---

## Common mistakes

- Training the ranking model on clicks, treating it as a conversion objective, then wondering why revenue never improved
- Treating cold start as an incidental edge case instead of designing a dedicated content tower and exploration quota (this is the dividing line between the textbook answer and the strong answer)
- Skipping the staged design and sweeping the whole course catalog with one model
- Ranking by relevance only, ending up with a pile of highly similar courses
- Declaring the model a success on offline NDCG, when NDCG only measures agreement with the old model's biased logs
- Ignoring the feedback loop, until the system converges on pushing only a handful of hits and catalog coverage collapses

---

## Key takeaways

1. Separate [candidate generation (multi-source retrieval: collaborative filtering via ANN, content, session)] from [ranking]; never traverse the full catalog with a single model
2. Solve cold start explicitly: the content tower guarantees new items and new users are retrievable on day one; the exploration quota helps new items accumulate the interaction signals collaborative filtering needs
3. Optimize the conversion objective with completion-rate and refund guardrails rather than optimizing clicks; tiered label design, with refunds as strong negatives
4. Validate with online A/B tests on enrollments + guardrails (refunds, completion, coverage, latency), and monitor the feedback loop continuously so the recommendation pool does not shrink

The mark of a senior engineer's answer: **treating cold start as a core constraint, not an afterthought**. The content tower guarantees a never-exposed new course is retrievable the very day it launches; session/intent signals let a logged-out visitor be personalized within 3 clicks. Strong answerers split retrieval and ranking, choose the conversion objective (with revenue/completion guardrails) over raw clicks, and add an independent diversity and business-rules post-ranking layer.
Interviewers use the “CTR went up and refunds went up too” follow-up to test whether the candidate understands the risk of a model objective being gamed and exploited.

> One follow-up question to save for last: the time window of the guardrail metrics. Refunds and completion lag clicks by days to weeks. A two-week A/B test can “pass” on short-term metrics while the model quietly pushes more high-refund bad courses. You must state: launch approval has to rest on metrics that have fully matured; read the refund rate with delayed-queue cohorts rather than sharing the same statistical window as enrollments.
