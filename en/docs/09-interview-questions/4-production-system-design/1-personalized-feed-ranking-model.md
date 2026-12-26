<!-- en-source: docs/09-面试题/4.生产系统设计/1.为个性化信息流设计排序模型.md sha256:0ffb2c92447dab19011015afb715ce79d4f8450e4d7cb607309843a85c6c3b2e -->
# Design a ranking model for a personalized feed (Instagram-style)


> One-line summary: split the system into a low-cost candidate generation module (two-tower retrieval backed by an approximate-nearest-neighbor ANN index, recalling a few thousand candidate items) and a compute-heavy fine-ranking model that scores several hundred candidates. The fine-ranking model trains on implicit feedback, predicts multiple user behaviors (clicks, dwell time, likes, follows, plus content-compliance signals), and blends these predictions with weights; correct position bias in the labels, let A/B experiments decide every launch, and set protective thresholds for user engagement and content compliance.

## How to approach it
First nail down the constraint: you cannot score every item in a billion-scale corpus one by one within 30–50 ms. So before any specific model is chosen, the architecture already has to be two-stage. First define what “good” means for this product — pure total usage time, meaningful engagement, or the health of the creator ecosystem? The objective decides the optimization direction, not the loss function. Then map out the feedback data you can actually collect: model training depends on implicit feedback, but that feedback is itself shaped by the content the old model chose to expose. You need to cover retrieval, labeling and feature design, the multi-objective fine-ranking model, and the online evaluation plan.

## Strong reference answer

```mermaid
flowchart LR
    A[User request] --> B[Candidate generation: two-tower model + ANN retrieval]
    C[Corpus 100M+] --> B
    B -- a few thousand --> D[Ranking layer: multi-task deep neural network DNN]
    E[Feature store] --> D
    D -- score = w*engagement - w*compliance --> F[Blending + dedup + diversity control]
    F -- Top 10 --> G[Feed surface]
    G -- impressions, clicks, dwell time --> H[Interaction logs]
    H -- labels (debiased) --> I[Model training]
    I -.-> D
```



**Stage 1: candidate generation**

With a corpus of hundreds of millions of items, you must narrow the candidates down to a few thousand within single-digit milliseconds. You typically blend several retrieval sources: a two-tower model (a user tower + an item tower, trained so that the dot product of the two embeddings approximates the probability of user engagement, served through an approximate-nearest-neighbor ANN index such as HNSW or ScaNN), plus content from the follow graph, a pool of the newest items, and a pool of trending items. The two-tower model is the core component: item embeddings can be precomputed offline and the user vector needs only one forward pass per request; retrieval is fundamentally an approximate nearest neighbor lookup, not running a scoring model over billions of items one at a time.

The two-stage architecture is not a subjective preference — it is the inevitable consequence of compute limits, and you must say so explicitly. Estimate a generous per-item cost for the fine ranker: assume one item takes 50 microseconds to score. Scoring all 100M items costs 5000 seconds of compute per request, about 5 orders of magnitude over the 50 ms latency budget. Scoring only 500 candidates with the same model takes 25 ms, which just fits. The core logic of every architectural decision in this design lives between those two numbers: the point of the funnel is to handle the ocean of content with cheap dot products, so the expensive cross-feature model only ever processes a few hundred candidates. If you quantify the compute constraint up front, the interviewer knows you are designing an engineering solution, not reciting bullet points.

**Stage 2: the fine-ranking model**
The fine-ranking module's compute cost is justified because it only processes a few hundred candidates. This is where the more expressive model goes (gradient-boosted trees for a small setting; at this scale, usually a multi-task deep neural network with full cross features): user history, item content embeddings, creator preferences, freshness, and — most critical — user-item interaction features, which the two-tower model cannot capture, because its user and item vectors only interact at the dot product.

The hard part is the labels. We have no explicit ratings, only implicit feedback, and implicit feedback is noisy by nature. Clicks carry limited signal (clickbait collects clicks too), so we predict with multi-task heads: p(click), p(long dwell), p(like), p(follow author), p(hide/report). Dwell time needs a threshold, otherwise the model rewards slow-loading, confusing content. Negatives are a big trap: no click does not mean a true negative — the user may never have seen that item at the bottom of the screen at all. So **shown but not engaged** counts as a soft negative; in the retrieval stage, sample items that were never exposed as easy negatives.

Next comes multi-objective optimization. Optimizing a single prediction head damages the product experience: optimizing click probability alone breeds clickbait; optimizing dwell time alone creates meaningless infinite scrolling, and next-day retention falls. So the serving score is a weighted combination, roughly:
`score = w1*p(click)+w2*p(dwell)+w3*p(like)+w4*p(follow)-w5*p(report)`


with the compliance-related terms subtracted.

The weights are not learned end-to-end against a single metric; they are tuned through online experiments around a set of metrics (retention included). Only then can you tell whether we traded away a healthy feed for an illusory rise in clicks.

Then there is **position bias**, a hidden defect that quietly contaminates all the training data. Whatever its relevance, an item at the top gets clicked more. Train directly on raw logs and the model learns “being ranked high means being good”, endlessly reinforcing the content the old model already placed at the top. Two standard fixes:

1. Feed position in as a feature during training and set it to 0 (or a fixed value) at inference, so the model attributes the click to content relevance rather than to the slot;

2. Inverse propensity weighting: divide the labels by the estimated probability that the item was actually seen at that position.

The same logic applies to **selection bias**: the logs only contain items the previous model chose to show. So we continuously inject a small share of random/exploration traffic to collect unbiased data and keep the feedback loop from collapsing into one homogeneous content pool.

Offline, you tune against ranking metrics; launch decisions rest on causal experiments.

| Layer | What is evaluated | Metrics | Decision it drives |
| ---- | ---- | ---- | ---- |
| Retrieval | Whether good content makes it into the fine-ranking candidate pool | recall@k, coverage | Tuning the mix of retrieval sources |
| Fine ranking (offline) | Ranking order, probability quality | NDCG, AUC, expected calibration error (ECE), log loss | Whether to enter an A/B test |
| Online (causal) | Real user impact, creator-side impact | A/B test: engagement metrics, next-day retention, report rate | Whether to fully launch or roll back |

Calibration matters far more than commonly assumed: the scores feed the multi-objective weighted blend and are also consumed by downstream ads/notification logic. If p(click) is not a true probability, the weights between the task heads lose their meaning. So check expected calibration error, not just AUC.

Closing point: offline metrics cannot justify a launch. A model with higher NDCG can still fail its A/B test: it raised click rate with eye-catching content while 28-day retention declined. So the A/B test must set explicit protective thresholds: content-compliance report rate, session length, retention, creator reach. If any protective threshold degrades, the launch is blocked even when the core metric rises.

## Follow-up questions interviewers commonly ask

1. **“Click-through rate went up, but sessions got shorter — do we ship?”**

No. If any preset protective threshold degrades, you do not ship. Click-through rate is only a proxy metric, and clickbait is one possible cause. Pause the launch and check the protective thresholds in this A/B test — retention, dwell time; if those got worse, the rise in the core metric is a net negative. This is the core of what the interviewer is really asking.

2. **“How do you cold-start new users or brand-new content?”**

New users: rely on context and popularity priors and push exploration harder; as signals accumulate over the user's first few sessions, personalization takes over.

New content: use content embeddings (image/text/audio) — the item tower can produce a vector with no interaction history — plus a small exploration traffic budget so the new item gets impressions.

3. **“Your training data comes from the model's own outputs — how do you keep the system from collapsing?”**

Acknowledge the feedback loop. Then inject random/exploration impressions; apply inverse propensity weighting to logged data; continuously monitor diversity and corpus coverage, with drift alerts.

## Common mistakes
- Proposing one giant model that scores the entire corpus. Infeasible under feed latency constraints — it shows you missed the core of the two-stage architecture.
- Optimizing a single engagement objective (usually clicks) while ignoring the damage to the product experience as a whole.
- Treating every non-clicked sample as a hard negative, contaminating the training set with items the user never even saw.
- Ignoring position bias entirely, so the model trusts nothing but past rankings.
- Treating NDCG and AUC as launch criteria — for a feed project, the final call is retention and compliance protective thresholds in the A/B test.
- No exploration mechanism, so the feedback loop keeps shrinking the content pool until you end up with a self-reinforcing, homogeneous content ecosystem.

## Key takeaways
1. Two-stage architecture: two-tower retrieval on an ANN index, then a strong multi-task fine-ranking model scoring a few hundred candidates.
2. Implicit labels carry bias; correct position bias (position as a training feature, set to 0 at inference, or IPS) and selection bias (an exploration traffic slice).
3. Optimize a weighted multi-objective with compliance penalty terms, not raw clicks; tune the weights online.
4. Launch decisions rest on A/B tests with retention and compliance protective thresholds, not offline NDCG; keep calibration reliable, because the multi-task heads get blended together.

---

### Editor's note
A senior interviewer's view: treat this as a system, not a single model. Two-stage retrieval, so the expensive fine-ranking model only scores a few hundred items; explicitly define multiple objectives when raw engagement metrics hurt the product experience; be honest about position bias and selection bias in the labels. Strong candidates volunteer that the training data was generated by the previous model, and explain how to break that loop. Interviewers will push on “clicks up but sessions shorter” to see whether you reach for protective thresholds and control groups instead of staring at surface metrics.



> Where candidates most often stumble is failing to distinguish position bias from selection bias: the fixes differ. Position as a training feature, zeroed at inference, only corrects the bias of “got a click in some slot”; it cannot fix the bias from items the old model never exposed. Only an exploration traffic slice and propensity logging handle selection bias. Hear you confuse the two, and the interviewer will dig into exactly this point.
