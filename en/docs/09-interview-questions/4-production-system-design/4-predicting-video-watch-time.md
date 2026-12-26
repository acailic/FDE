<!-- en-source: docs/09-面试题/4.生产系统设计/4.视频库预测观看时长.md sha256:a77e3ce9956aedc2afb0dc54564e58c21f9589370819d81cfd13c80b00ed20d3 -->
# How would you build a system to predict watch time over a video library (Netflix-style)?
Watch time is the metric everyone optimizes, yet almost no one can measure it cleanly and accurately. You can only observe watch minutes for the videos users **choose to play**; the data distribution is extremely long-tailed; and where a video is placed also influences the final watch time. The core of this interview question is whether you can honestly handle a biased label.


### 04 How would you build a system to predict watch time over a video library (Netflix-style)?


One-line core summary: split the modeling into two stages: play probability P(play), and “expected watch time conditional on a play, E[watch time | play]”. The watch-time branch trains only on data where a play actually happened, while correcting the **selection bias** and **position bias** that produced those play records; transform the heavily long-tailed label (log1p transform or quantile bucketing); the final good/bad judgment relies on online A/B experiment engagement metrics and guardrail metrics, **not offline MAE alone**. The hard part of the whole problem: the label only exists on content the user actively chose to open.

---
## How to approach it
Before touching the model, pin down what the business actually wants: not raw watch minutes (raw duration rewards long, drawn-out content and autoplay tricks that farm minutes), but **value-weighted watch time**: cap durations at an upper bound, and optionally weight them by completion rate, satisfaction surveys and downstream retention.
Then ask yourself three questions that determine the design:
1. What is the candidate set per request (tens of thousands of titles, not the entire catalog)
2. What counts as a positive label, and how is the statistics window defined (a 2-minute sample, or the whole episode watched)
3. Which feedback data do we record (impressions, position, plays, watch seconds, likes, mid-stream exits)

Once that is clear, split the problem into **probability of play** and **watch time conditional on play**, because the two have completely different sources of bias.

## A strong reference answer
Define the ranking score as: `score = P(play) × E[watch time | played]` — that is, for each candidate, the **estimated expected watch time**.
Two examples showing why this is the reasonable objective and click-through rate (CTR) is not:
- Movie A: attractive thumbnail, P(play)=0.20, but viewers exit quickly: conditional expected watch time = 4 minutes → expected watch time = 0.8 minutes
- Movie B: P(play)=0.08, but users keep watching for 25 minutes → expected watch time = 2.0 minutes

CTR ranking puts A first, with 2.5x higher priority; expected-watch-time ranking puts B first, also 2.5x higher. And content like B is what correlates with the session retention and long-term retention the business cares about.
Every “clickbait trap” in this problem is essentially this inversion: a single model that only looks at clicks cannot distinguish “won the click, lost the watch”.
Predicting watch time directly on **all impression samples** looks tempting but is wrong: the vast majority of impressions never produce a play, and most of a single regression model's capacity goes into learning the zero-inflated “will it be played” decision, underestimating the conditional post-play watch time we actually want to estimate.
The two-branch structure (usually a multi-task network with a shared bottom layer) keeps the labels of the two tasks clean.

---
## Flow diagram
Request: user + context → candidate retrieval (about 10k candidates) → feature concatenation (user, content, context features)
→ Branch 1: head 1 P(play) play probability
→ Branch 2: head 2 E[watch | play] expected watch time conditional on played
→ Combine: score = P(play) × E[watch | play]
→ Ranking + diversity control
→ Data feedback store: impressions, plays, watch seconds, placements
Training side: debiased training with propensity-corrected inverse propensity weighting

---
## Labels are the hardest link
Three kinds of bias distort the labels, and a solid answer must mention all of them:

| Bias type | Where it comes from | How to correct it |
| ---- | ---- | ---- |
| Selection bias | You can only observe watch time for the videos users chose to play; the labels of the other samples are not missing at random — they are **missing not at random** | The watch-time branch trains only on played samples; model P(play) separately; apply **inverse propensity weighting on plays** to the observed played samples |
| Position bias | Content in position 1 gets clicked and attended to far more than the same content in position 30 | Inverse propensity weighting by position; or concatenate a learned position bias term during training and set that term to 0 at inference time |
| Survivorship bias (retention bias) | Early exits are easily misjudged as short views; watching 5 minutes of a 90-minute movie is a failed sample, not a “successful 5-minute view” | Define the label as completion rate, or use capped, value-weighted watch seconds instead of raw duration; flag early exits as strong negatives |

---
## Label transformation
Watch seconds follow an extremely long-tailed distribution: a few binge-watching samples pull the mean up, and L2 loss gets dominated by those extremes.
Handling: predict `log1p(seconds)`; or model completion rate in the [0,1] range; or bucket by quantiles and treat it as an ordinal classification task.
Default go-to: regression on the log scale, paired with a calibrated exponential inverse transform to recover durations; when the tail is extreme and the main goal is ranking, quantile bucketing is more robust.
Clip extreme outliers (e.g. 8-hour durations from overnight autoplay) so they do not pollute training.

## Features and labels
- User features: long-term and short-term watch embeddings, genre preferences, recency and time of day of recent viewing, device info
- Content features: content embeddings, metadata, time since release, historical completion rate (a very strong feature, but it leaks bias easily and must be used with care)
- Context features: row/placement, surrounding recommendations, session state

Key point: **the position of every impression must be recorded at serving time**; a bias that was never recorded cannot be debiased.
Cold-start new content: no interaction history, so rely on content embeddings and metadata; pair with an exploration strategy (serve a small ε share at random, or via Thompson sampling) so they can get unbiased impressions instead of never being shown at all.

## Offline metrics must match both task branches
- P(play) branch: AUC, and more importantly **calibration** (reliability curves, expected calibration error ECE), because this probability is multiplied straight into the final ranking score; a calibration error quietly changes the weighting of the whole ranking
- Post-play watch-time branch: compute MAE/RMSE on the transformed scale, and make sure calibration is right after the inverse transform

But the metric that actually predicts online performance is **ranking quality**: NDCG, or a watch-time-weighted ranking metric, evaluated on held-out test sessions; ideally paired with counterfactual estimators (IPS inverse propensity scoring, or doubly robust estimation) to judge policies, rather than only fitting historical logs.

## Online evaluation is the final arbiter
Run interleaving experiments or A/B tests. Core metrics: per-user value-weighted watch time, plays per session, day-1/week-1 retention;
also set guardrail metrics: total session time (so a single metric cannot be farmed), exit rate, catalog diversity/coverage, fairness checks (new and niche content still gets impressions).

Typical failure pattern: offline MAE goes down while online engagement stays flat or gets worse — the classic consequence of training on biased labels without correcting them; that gap itself is the core thing this question tests.

## Feedback loops and failure modes
The model decides what gets shown, those impressions become the next day's training data, and the loop reinforces itself: popular content gets more slots, more plays, and looks better and better.
Countermeasures: exploration serving, propensity logging, periodic audits of impression share by catalog age and popularity distribution.

Other failure scenarios:
- Clickbait thumbnails: they raise play probability, but viewers exit right after (this is exactly why we optimize expected watch time, not clicks)
- Autoplay inflating duration: cap the label, apply value weighting
- Embeddings going stale after catalog updates

## Questions interviewers commonly ask next
- “Offline MAE improved, but engagement in the A/B experiment got worse. Why?”
Most likely you optimized a biased label: the model fit the play logs generated by the historical policy better. Check the corrections for position bias and selection bias, check calibration; trust online watch time and retention, not offline error.
- “Why not just predict clicks?”
Clicks encourage clickbait and autoplay farming; a title can win a play and ruin the whole user session. Expected watch time (value-weighted watch time) aligns with the business's real goal — that is why the watch-time branch exists.
- “How do you handle a brand-new movie with no history at all?”
Cold-predict from content embeddings + metadata; allocate an exploration traffic budget so it gets unbiased impressions, instead of letting the popularity prior bury it completely.
- “The historical completion rate feature performs best — any hidden risks?”
Part of this feature reflects who the current policy exposed in the first place, so it leaks the policy's own bias and goes stale when the catalog updates. You can use it, but monitor it continuously; prefer features with causal grounding over self-fulfilling ones.

## Common mistakes
1. Training a watch-time regressor on all impression samples, letting the zero-inflated “will it be played” decision drown out the conditional watch-time estimate
2. Ignoring that labels are missing not at random and evaluating with MAE as if the observed played samples were representative
3. Not recording placement, then later claiming you did debiasing
4. Optimizing raw duration, letting autoplay and 8-hours-idle samples dominate the objective instead of capping and value-weighting the label
5. Not transforming the long-tailed data, letting L2 loss be hijacked by binge-watching extremes
6. Declaring success on offline MAE alone without online A/B validation — the biggest risk in this problem comes from the label gap between training and online serving

## Key takeaways
- Two-stage modeling: P(play) × E[watch | played]; do not run one regressor over all impression samples
- Labels are missing not at random: selection bias and position bias must be corrected (inverse propensity weighting IPW or a learned position term), otherwise offline metrics are fake
- Transform the long-tailed label (log or quantile bucketing), cap autoplay extremes, and prefer completion value over raw seconds
- Calibration matters; but the final standard of judgment is online value-weighted watch time and retention, together with guardrail metrics such as diversity and session length

The mark of a senior candidate: volunteering the key issue of selection bias — you only train on samples that were watched, so labels are missing not at random; naive regression only learns “content users were already inclined to pick gets watched to completion more easily”. Strong candidates transform the long-tailed label, split clicks from post-play watch time, debias with propensity weighting or a learned position term, and insist that whether watch-time prediction is good is ultimately judged by online ranking performance. Interviewers use this question to see whether you can make sense of **offline MAE going down while online engagement gets worse**, and whether you can see the label gap between training and online serving.

---
### Comments

The drop in online engagement is not a surprising outcome — it is itself a diagnostic signal. A lower MAE on historical play logs only means you fit better the biased old policy that generated those play records; the gap between offline error and online engagement measures exactly how much selection bias you have left uncorrected. If a candidate treats that gap as noise and tries to tune it away, the answer is simply wrong.


The strong completion-rate feature is a stealth version of the same trap. It performs well precisely because it encodes “who the current policy exposes”, leaks the policy's own bias, and degrades quickly after catalog updates. You can use the feature, but monitor it continuously; prefer features with causal grounding over self-confirming ones.
