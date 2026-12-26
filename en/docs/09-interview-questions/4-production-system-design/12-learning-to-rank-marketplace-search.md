<!-- en-source: docs/09-面试题/4.生产系统设计/12.为商品交易市场搜索设计排序学习.md sha256:66a440516c3baf6cd9084996324d19e0cd30f3cca894bbea0734bdd98a2eed3f -->
# Design learning-to-rank (LTR) for product/marketplace search

One-line summary: the search box is essentially a recommendation system with a strong prior signal (the user's query). The difficulty lies in understanding fuzzy user intent, doing two-stage retrieval under strict latency limits, and training models on click data — all without letting the model learn the false belief that “whatever ranks first is the best”.

**In one line (TL;DR)**: understand the query first (intent, entities, spelling correction); two-stage retrieval (BM25/lexical retrieval + Embedding nearest-neighbor search for semantic matching); merge the candidate set and hand it to a learning-to-rank model to score; training data blends position-bias-corrected click and purchase logs with a small human-labeled dataset; personalization serves only as a tie-breaking fallback nudge and must **never override the user's explicit search intent**.

---

## How to approach it

Search is different from feed recommendation: the user has actively typed a query, carrying explicit intent; the most serious error a search system can make is returning products unrelated to the user's intent.
Two hard constraints:

1. **Strict latency limits**: search is an interactive setting; end-to-end latency is usually only a few hundred milliseconds;
2. **Noisy training labels**: clicks are plentiful but carry position and presentation bias; purchase labels are cleaner but rare; human-labeled labels are high quality but expensive.

Confirm a few premises in the interview first: catalog size, query traffic, conversion objective (clicks, orders, GMV — a trading platform must also weigh seller fairness), latency ceiling. Then design in order: query understanding, two-stage retrieval, the LTR ranking model, and label debiasing.

## Strong complete reference answer

![trade](../../../../docs/09-面试题/4.生产系统设计/tradoe.png)

### 1. Query understanding

Do query understanding first; every downstream module inherits this step's errors.
Parse the raw query into structured intent:

- Spelling correction (`ipone` → `iphone`)
- Entity & attribute extraction (`red running shoes size 10` split into: color, category, size)
- Intent classification: exact single-item lookup / broad category browsing / navigational query
- Synonym expansion (`sneakers` matching `trainers`)

This step is the foundation of precise retrieval; if you treat the query directly as a pile of unordered words, then a search for `waterproof jacket` ranks waterproof and non-waterproof jackets equally.

### 2. Two-stage retrieval (recall comes first)

- **Lexical retrieval branch**: run BM25 over an inverted index, combined with filters built from the parsed attributes. Strong at exact queries, rare terms, and part-number style keyword matching.
- **Embedding semantic retrieval branch**: encode queries and product text with a dual-encoder into vectors, retrieved via HNSW-based ANN. Captures semantic similarity that lexical matching misses (e.g. `comfortable home office chair` matching an ergonomic office chair).

Merge the candidate sets from the two branches, ending up with a few hundred to two thousand candidate products.
The two branches are complementary: lexical-only retrieval loses synonyms and semantic intent; vector-only retrieval struggles with part numbers and niche brand names; the two cover each other's weaknesses.

```mermaid
flowchart LR
    A[Raw query] --> B[Query understanding<br/>spelling correction, entities, intent]
    B --> C[keywords & filters]
    B --> D[query embedding]
    C --> E[lexical retrieval: BM25]
    D --> F[Embedding ANN vector retrieval]
    E & F --> G[merge candidates]
    G --> H[learning-to-rank model LTR]
    H --> I[business rules + diversity constraints]
    I --> J[result page]
    J --> K[clicks, orders (position logged)]
    K --> L[logs + propensity]
    L --> M[de-biased labels]
    M --> H
```

> The dashed feedback path in the diagram decides whether the system keeps iterating and improving or slowly ossifies and locks in. Without position logs and propensity correction, the ranking model merely keeps replicating the previous version's ranking results.

### 3. The learning-to-rank model

Mainstream choices for the ranking model:

- Rich tabular features: gradient-boosted trees **LambdaMART**
- Heavy dependence on vector features: deep neural network DNN

Training loss: pairwise or listwise losses, optimizing the NDCG metric rather than pointwise relevance — in a ranking task, **the ordering of the products is the core**.

Features fall into three groups:

1. Query-side features: intent class, query length
2. Product-side features: price, rating, review count, image quality, availability; trading platforms additionally add seller quality and shipping speed; delivery platforms (DoorDash) add availability, delivery ETA, and prep time; handmade marketplaces (Etsy) add seller reliability and shipping regions
3. Query-product match features (the core relevance signal): BM25 score, vector cosine similarity, attribute overlap, historical CTR of this query-product pair

Match features carry relevance; the rest represent product quality and business objectives.

### 4. Label design (the core difficulty)

Label sources, pros and cons, and how to use them:

| Label source | Strengths | Weaknesses | How to use |
| ---- | ---- | ---- | ---- |
| Click | Large sample volume, free | Heavy position bias, easily lured by cover images | Debias with propensity, use as a weak signal |
| Order / conversion | Aligned with the business objective | Sparse samples, delayed, confounded by price | Strong positive, the core optimization target |
| Human judgments | Clean labels, true to real intent | Expensive, few, and they miss real user preferences | For calibration and adversarial bad cases |

**The position-bias trap**: the higher a product ranks, the more likely it is to be clicked, relevant or not. Train directly on raw clicks and the model learns: “whatever the previous version ranked first is the best”, and the system ossifies with the ranking locked in.

Correction:
estimate the **examination propensity** of each position via online randomized traffic/position-aware models, and apply **IPS**.
Example: position 1 has an exposure probability of ≈100%, position 8 only 15%; so a click at position 8 gets weight = 1 / 0.15 ≈ 6.7, equivalent to one click at the top of the front page. A user who scrolls deep and still clicks is giving a signal far more credible than a casual click on the first item on the front page.
The consequence of skipping debiasing: an irrelevant product squatting at position 1 long-term naturally has a higher click rate, the model keeps pinning it to the top, and a vicious cycle forms.

Training data combination:
debiased clicks + orders provide ample samples; pair them with a small human-labeled golden set for calibration, dedicated to adversarial bad cases (e.g. for the `waterproof` query, a non-waterproof product must not rank high even if it was clicked).
Label priority: an order is the strongest positive signal; a click is a weak positive; a click followed by immediately leaving the page is labeled negative.

### 5. Personalization

Personalization is only for **breaking ties**; it must not dominate the ranking.
Historical category preference, brand preference, and price band may only be used to reorder candidate products that **already satisfy the query intent**; **never override the user's explicit query intent**: for example, a user who usually buys budget items but this time precisely searches for one high-end product still gets that high-end product first.

Implementation: feed the personalization features into the same LTR ranking model; new users without history fall back to non-personalized ranking.

### 6. Latency constraints (the core of the architecture)

- Query understanding: a few milliseconds (model caching, prebuilt synonym tables)
- Lexical retrieval + vector retrieval: run in parallel, tens of milliseconds
- LTR scoring a thousand-plus candidates: tens of milliseconds
Overall target: P99 end-to-end latency around 200 ms
Degradation strategy: if vector retrieval times out, degrade gracefully and keep only lexical retrieval, rather than failing with a timeout error.

### 7. Evaluation (two layers)

- **Offline evaluation**:
NDCG@K (on the human-labeled set and debiased clicks) measures ranking quality; Recall@K confirms whether target products made it into the candidate pool. Looking at ranking NDCG alone is meaningless — if the retrieval stage misses many relevant products, the ranking model is just re-sorting a pile of bad candidates.
- **Online A/B experiments**:
Core metrics: order conversion rate, GMV per search;
guardrail monitoring metrics: zero-result rate, query-reformulation rate (users repeatedly searching again means they didn't find what they wanted), latency; trading platforms additionally monitor seller coverage and seller fairness, to keep traffic from concentrating in a few top sellers.
Before a formal A/B test, you can first run interleaving experiments for a fast comparison of ranking quality.

### 8. Feedback-loop risk

Ossification: the model trains on click data produced by its own previous round of rankings. Fix: continuously log position propensity; keep a small share of traffic on random exploration so new and long-tail products get exposure opportunities and the labels stay real and trustworthy.

---

## Follow-up deep-dive questions and model answers

1. Q: A search for `waterproof` returned a non-waterproof product, and that product keeps getting clicked, with the model ranking it higher and higher the more it trains — what broke?

> A: The model is learning biased click signal that was never anchored to the user's original intent. Upstream, the query understanding module must set the `waterproof` attribute as a hard filter; add a human-labeled adversarial bad-case set and catch this problem in offline regression testing before it ships. Click debiasing alone cannot fix this class of problem.

2. Q: Clicks all carry position bias — how can you still use clicks for training?

> A: Estimate the examination propensity of each position and correct it with IPS; blend in order labels and the human-labeled golden set. Training directly on raw clicks only replicates the old ranking.

3. Q: Why two-stage retrieval instead of just one vector retrieval model?

> A: Lexical retrieval is strong at part numbers, niche brands, and exact filtering, where vector retrieval struggles; vector retrieval is strong at synonyms and semantic intent, where lexical retrieval is blind. The two branches cover each other's weaknesses; the retrieval stage optimizes recall first, and the ranking stage optimizes precision.

## Common pitfalls and mistakes

- Skipping query understanding and treating the query directly as a pile of words, ignoring attributes and intent;
- Training directly on raw clicks with no position debiasing, ossifying the system's rankings;
- Optimizing clicks only, instead of real business value such as orders and GMV;
- Using vector retrieval alone, so exact part-number and niche-brand searches all fail;
- Weighting personalization so heavily that it overrides the user's explicitly typed query intent;
- Reporting only rising offline NDCG while ignoring falling recall — the ranking looks better, but fewer relevant products are in the candidate pool.

## Key takeaways

1. Do query understanding first (spelling correction, entity extraction, intent classification); it caps the entire search system;
2. Two-stage retrieval: the lexical branch handles exact terms and rare tokens, the vector branch handles semantic synonyms; merge candidates and guarantee recall first;
3. LTR training: debiased clicks + order data supply the samples; the human-labeled set calibrates and blocks adversarial bad cases; order signals carry the highest weight;
4. Personalization serves only as a tie-breaking fine-tuning fallback and must not override explicit query intent; the A/B test centers on orders/GMV, with guardrail monitoring of zero-result rate, query reformulation, latency, and the like.

The senior-level signal is query-understanding-driven two-stage retrieval (lexical plus word embeddings) and clear relevance labels: clicks and purchases are plentiful but position-biased, human judgments are clean but expensive, and the best answers combine the two while explicitly correcting for position bias. Strong candidates set a latency budget, keep retrieval recall separate from ranking precision, and personalize without letting personalization override the user's explicit intent. You can use an example like “a search for waterproof products returned a non-waterproof product with high clicks, so the model ranked it even higher” to test whether the candidate understands click bias and label hygiene.

---

The root problem with the `waterproof` example: **no matter how you debias positions, the click data itself cannot repair this error**. Even if the non-waterproof product keeps getting clicked, IPS correction only estimates that wrong preference more precisely. The cure lives upstream in query understanding: make the waterproof attribute a hard filter; pair it downstream with human adversarial bad cases so the regression is caught in offline testing before the A/B launch.

Also beware the retrieval trap: rising offline NDCG may mean recall has quietly fallen. The ranking model is just re-sorting a worsening candidate set. Read Recall and ranking NDCG separately; otherwise you'll be claiming precision gains while recall slides, and the interviewer will pin you on it for sure.
