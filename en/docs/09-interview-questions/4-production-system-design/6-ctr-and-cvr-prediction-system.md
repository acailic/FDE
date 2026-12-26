<!-- en-source: docs/09-面试题/4.生产系统设计/6.CTR与CVR预估系统设计.md sha256:38cdddab9e09c1adec173162b6e0719ac6f739b9e3e8f9c3e62fb8ec0098b520 -->
# Designing an ad click-through rate (CTR) and conversion rate (CVR) prediction system
> The output of this model is not a ranking but a price input to bidding. A poorly calibrated CTR makes bids wrong, leading to overpaying or under-delivery. Add conversions that happen days after the click, and advertisers with no history at all, and **calibration + the delayed feedback problem** become the core of what this interview question tests.


---
## 06 Designing an ad CTR and CVR prediction system


**One-line summary (TL;DR)**
Train two separately calibrated models to predict pCTR (predicted click-through rate) and pCVR (predicted conversion rate); their product is the expected value fed into ad bidding. So **calibration (not just ranking ability) is a core requirement**. Use delayed feedback models to handle lagging conversion data: treat clicks that “have not converted yet” as **censored samples** instead of marking them negative; for the cold start of new ads and new advertisers, use content features and hierarchical priors paired with exploration strategies; at launch, set spend guardrails and gate on online revenue and ROI metrics.

## How to approach it
First pin down the prediction target: in the auction for each ad impression, an ad's bid roughly satisfies the formula:

`bid ≈ pCTR × pCVR × advertiser value per conversion`

These probabilities are used to set prices, not merely to rank. That alone changes the priorities: **calibration matters as much as discrimination (ranking quality)**. A model with perfect ranking but probabilities off by 2x systematically bids wrong.

Clarify the constraints first:
1. Latency: a single request must score hundreds to thousands of candidate ads, and it has to complete within tens of milliseconds;
2. Conversion definition and attribution window: an order within 7 days of the click and an add-to-cart within the session are completely different labels;
3. New ads and new advertisers keep streaming into the system.

Then design two large modules: the CTR model and the CVR model, with **calibration and delayed feedback as first-class priorities**.

## Strong reference answer
Split the funnel into two separately trained models, because their conditional distributions and feedback times differ completely:
- pCTR = P(click | impression): trained on impression logs, the label arrives within seconds of the impression;
- pCVR = P(conversion | click): trained only on clicked samples (the click is this subtask's “impression”), and the conversion label may return minutes or even days later.

Multiplying the two gives the **expected conversions per impression**, and the bidding module prices off that value. The benefit of separate models: each task gets its own features and its own debiasing scheme; and the sparse conversion signal is not diluted and drowned by the enormous volume of click samples.

### Mermaid diagram
```mermaid
flowchart LR
    A[Ad request + candidate ads] --> B[Feature concatenation<br/>user, ad, context, cross features]
    B --> C["pCTR model (calibrated)"]
    C --> D["pCVR model (calibrated)"]
    D --> E[Bid = pCTR × pCVR × conversion value]
    E --> F[Ad auction & allocation]
    F --> G[Serve ad]
    G --> H["Click log (returns in seconds)"]
    G --> I["Conversion log (hours~days, delayed)"]
    I --> J[Delayed feedback correction module]
    J --> D
    H --> C
```

### Calibration is the top priority
Because bids are a function of probabilities, we optimize **absolute error**, not just ranking.

Train with logistic loss first, then stack an explicit calibration layer on top: Platt scaling or isotonic regression.

Monitor expected calibration error (ECE) and reliability curves per key slice (device, industry, country). Global calibration can look fine while hiding slice-level bias that misprices an entire class of advertisers.

Calibrate separately per slot/position too: the same ad has a naturally different CTR in different positions. Position bias is both a debiasing problem (position bias models, inverse propensity weighting IPW) and a calibration problem.

Report both AUC and logloss, but **calibration metrics are the launch gate**.

A concrete mispricing example (makes “calibration is revenue” tangible):

True pCTR=1%, true pCVR=5%, and the advertiser pays 50 USD per conversion.

The true expected value of this impression: `0.01 × 0.05 × 50 = 0.025 USD`, which is also the rational bid ceiling.

If the model's ranking stays the same but predicted pCTR is inflated 2x, the model values this impression at 0.05 USD. In a second-price auction, as long as competitors bid between 0.025 and 0.05, we win the impression — but every bid exceeds the impression's true value.

The ranking metric AUC cannot see the problem at all — AUC only compares the relative order of samples; when all probabilities double at once, the relative order is unchanged.
The damage is invisible in offline experiments; online it shows up as rising spend and falling ROI; and the bias often only appears in some slices (a certain country, a certain device class), so the global reliability curve looks normal.

That is why ECE must be monitored per slice — and it maps to the classic interview follow-up: AUC went up but revenue fell, how do you debug it.

### Delayed feedback: the CVR model's hardest problem
We cannot wait for the full attribution window to close before retraining; traffic and creative iteration move too fast;

but if clicks **that have not converted yet are directly labeled negative**, CVR is systematically underestimated (many of those clicks will convert later).
These labels are **censored samples, not negatives**.

Standard solution: the delayed feedback model
jointly models two distributions: conversion probability and the conversion delay distribution (for example an exponential distribution for the click-to-conversion interval).
For a fresh click that has not yet converted, the model reads it as “may still convert in the future” instead of judging it negative outright; importance weighting corrects the loss at the same time.

Production practice: high-frequency retraining on sliding windows; as delayed conversion data comes back, retroactively correct the labels.

The attribution window itself is a trade-off: a window too short loses real conversions; a window too long slows learning and adds measurement complexity.

### Features and cross features
- User side: historical behavior, interests, recent intent signals
- Ad/advertiser side: creative embeddings, category, smoothed historical CTR/CVR
- Context side: query/page, device, ad slot, time of day

The highest payoff comes from **feature crosses**: user × ad category, query × creative, geography × industry.

Traditional systems learn crosses with large-scale sparse LR and factorization machines; modern systems use Embedding + deep cross networks (DCN / DeepFM) to learn cross features automatically instead of hand-enumerating them.

Hash high-cardinality IDs so cross features do not blow up the feature space.

### Cold start
The cold start problem is brutal: mispricing a new ad wastes budget directly. A brand-new ad/advertiser has no click or conversion data, yet the very first impression already needs a predicted probability.

| Cold-start scenario | Output strategy | Mechanism |
| ---- | ---- | ---- |
| New creative, advertiser known | Reuse advertiser/category priors | Hierarchical / empirical-Bayes smoothing: borrow statistical priors up the hierarchy ad → campaign → advertiser → category |
| Brand-new advertiser | Predict from content | Creative and landing-page Embeddings; retrieve similar advertisers to estimate |
| Any brand-new entity | Let the sample accumulate its own data | A dedicated exploration budget (ε-greedy, Thompson sampling) so new ads get unbiased impressions instead of starving outright |

> Exploration strategy is the point that separates senior candidates: a pure-exploit policy never gives a new ad the impressions it needs to prove its value, and good new ads die directly. Exploration needs its own budget with a spend cap, so bad new ads cannot burn money wildly during the learning phase.

### Online evaluation & the feedback loop
Offline phase: optimize logloss, calibration error and AUC on a held-out dataset;

Online phase: A/B experiments on metrics directly tied to revenue: revenue per thousand impressions, advertiser ROI/ROAS, total conversions; also set guardrails (guardrail metrics): user experience (ad load latency), relevance, block/complaint rates, fairness of delivery across advertisers, budget pacing.

This feedback loop is self-reinforcing: the model decides which ads get shown, and those shows become the next day's training data. Good ads whose predictions are too low get no impressions and never get the chance to correct the underestimate.

Exploration strategy + propensity logging keep the loop unbiased.

Also watch the risk: optimizing short-term click-through rate alone harms advertisers' long-term ROI and drives advertisers away; so bids are decided by CVR and downstream value, not by CTR alone.

## Interviewers' frequent follow-ups
1. Q: For a brand-new advertiser with no history at all, what pCVR do you output on the very first impression?

A: A content- and prior-based estimate (creative/landing-page Embeddings, similar advertisers, hierarchical smoothed category priors), paired with an exploration budget capped by spend, so the ad collects calibrated real data at controlled cost.

2. Q: Why is calibration so much more important here than in an ordinary classification task?

A: The probability is the input price of the auction, not just a ranking key. A 2x calibration error misprices every single impression. Add isotonic regression/Platt calibration, and monitor ECE per slice.

3. Q: Conversions take days before the label arrives — how do you train CVR?

A: Clicks without a conversion yet are marked as censored samples, not negatives; use a delayed feedback model that jointly predicts conversion probability and conversion delay; retrain at high frequency on sliding windows and retroactively relabel to correct once conversion data arrives.

4. Q: AUC went up but revenue went down — what is the cause?

A: AUC measures ranking quality, not pricing. Most likely a calibration shift (at slice level). Even with better relative order of samples, bids are still too high or too low. Check reliability curves per slice.

## Common mistakes
- Optimizing only AUC and never mentioning calibration: but the model's output is the bidding input;
- Labeling not-yet-converted clicks directly as negatives, underestimating pCVR, ignoring delayed feedback;
- Merging CTR and CVR into a single model, diluting the rare conversion signal;
- No cold-start plan: new ads get mispriced, or new ads without exploration traffic never get data;
- Ignoring position bias, corrupting ranking and calibration at the same time;
- Offline evaluation only: auction interactions and the feedback loop mean only online A/B experiments on revenue and advertiser ROI can verify real effect.

## Key takeaways
1. Predictions are used to set prices (bid ~ pCTR × pCVR × value), so calibration monitored as per-slice ECE matters as much as AUC;
2. Two-stage modeling: pCTR on impression samples, pCVR trained only on clicked samples — do not merge them;
3. Conversions are delayed: use a delayed feedback model with censored-sample handling; never label them straight negative;
4. Cold start for new ads/advertisers: content features + hierarchical priors, paired with exploration traffic that has spend caps; launch decisions on revenue and ROI, plus user-experience and budget-pacing guardrails.

> The core bar for senior engineers: understanding that calibration is a hard requirement here, that pCTR/pCVR directly drive the auction's expected bid, and that a model with great ranking but probabilities off by 2x misprices every impression. Strong candidates split CTR/CVR into two models, tackle delayed conversion feedback head-on (you cannot wait for labels; not-yet-converted is censored, not negative), and give a complete cold-start plan for new ads and new advertisers.
> A failing answer: optimizing only AUC, with no mention of calibration or auction logic. The interviewer's classic follow-up: a brand-new advertiser's first impression — how much pCVR do you output?

---

A follow-up question that separates candidates: describe what bias the delayed feedback model itself has during a creative's first hour online.

Before the delay distribution has enough mature samples, the correction term itself carries large uncertainty, and pCVR faces cold-start sparsity + censoring delay at the same time. What a senior candidate does: in this phase, deliberately widen the exploration spend cap instead of trusting the still-immature corrections.


Many people forget: the calibration metric that gates launch is **per-slice ECE**. The pricing bias that actually churns advertisers hides in small slices (a new vertical, a new region), while global ECE looks perfectly normal.

Beyond devices, also slice the reliability curves by spend tier; revenue often comes from long-tail slices, and the bias hides exactly there.
