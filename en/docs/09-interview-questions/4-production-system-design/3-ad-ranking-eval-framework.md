<!-- en-source: docs/09-面试题/4.生产系统设计/3.为广告排序系统设计评估框架.md sha256:34b625a600da3a28619997e0a443428b1542558816d318fa89359c407c7b9ac4 -->
# Design an evaluation framework for an ads ranking system
Anyone can train a pCTR model. The hard part is proving a change works before it affects revenue. The model runs inside a bidding system, the logs record only ads that won the auction and ended up being shown, and a mere 1% estimation bias maps directly to real money won or lost. This is an **evaluation problem**, not a modeling problem.

> One-line summary (TL;DR): evaluate in three layers. Offline, focus on verifying **calibration** and NCE/log loss, not AUC alone, because the predicted probabilities feed directly into the auction bids; online, run A/B experiments with revenue and user-experience guardrail metrics while keeping a long-term isolated traffic holdout; and fix one core problem: the logs contain only winning ads, a selection bias that requires counterfactual/IPS correction — naive offline replay favors the ads the old model originally showed.

## How to approach it
First shift your perspective: the interviewer is not asking you to build a pCTR model, but how you judge whether a change is net positive. The answer is a complete offline-to-online evaluation chain, and this chain must adapt to two key differences between the ads business and feed recommendation:

1. The model outputs probability values, and those probabilities are multiplied by advertiser value to compute the bid (in the common second-price auction: `bid = pCTR × advertiser value`). So **how well calibrated** the estimates are matters as much as ranking quality; a systematic 5% overestimate means overcharging advertisers and destabilizing the whole ads market.

2. The training and evaluation logs contain only ads that won the auction and were shown — the data itself has been filtered by the very system you are evaluating, and carries selection bias built in.

The answer needs to cover: offline metrics, auction interaction logic, the counterfactual bias problem, and online experiments with guardrail metrics.

## Strong reference answer
Offline evaluation is the cheap, fast first gate; the metric combination is what matters.

AUC measures ranking ability (whether the model can place clicked samples above non-clicked ones); it is a necessary condition but far from sufficient: two models with identical AUC can have wildly different calibration.

So the core offline metrics are **calibration** and NCE, which is log loss relative to the baseline click rate — the standard metric in the ads domain, measuring how much the model improves over "just predicting with the average click rate".

Calibration must be checked globally (across all impressions, predicted CTR vs. true CTR) and per slice (split by advertiser, placement, audience, device): overall calibration can look fine while one high-revenue segment is severely miscalibrated, and that still causes huge losses.
Log loss and PR-AUC are used to supplement the evaluation, matching the extreme class imbalance in ads (clicks are a tiny minority of samples).

| Evaluation layer | Metrics | What it tells you | What it cannot tell you |
| ---- | ---- | ---- | ---- |
| Offline | AUC / PR-AUC | Ranking quality, sample ordering | Whether the predicted probabilities themselves are accurate |
| Offline | Calibration (ECE, reliability), NCE, log loss | Whether predicted probabilities fit reality; improvement over the baseline | The causal effect on revenue and users |
| Counterfactual evaluation | IPS / weighted replay | Estimated post-launch effect based on historical logs | Ad actions outside what the logs recorded |
| Online | A/B test: revenue per session, CTR + guardrails | The real causal effect | Long-term effects, market network effects (needs an isolated traffic holdout) |

The auction interaction is the point where people who have only ever done ordinary classification tasks stumble:

The model does not directly decide which ad gets shown; the model's estimates feed into the bid, and the auction mechanism decides the final result. So a model that ranks better in isolation can, if its calibration shifts and changes the bid distribution, actually cause revenue to fall. Never evaluate the model in isolation — you must evaluate **model + auction** as one whole system.

This is also why offline replay is risky: score old logs with the new model and you only have labels for ads that once won; for ads the old model never exposed, you have no idea at all what would have happened if they had been shown.







```mermaid
flowchart TD
    A[Candidate ads] --> B[pCTR / pConv model]
    B --> C[score = pCTR × value]
    C --> D[Auction (second-price)]
    D --> E[Winning ads shown]
    E --> F[Exposure logs: biased]
    
    F --> G[Offline eval: AUC, calibration, NCE]
    F --reweight by 1/propensity--> H[Counterfactual / IPS estimate]

    G --> I[Gate for entering online A/B]
    H --> I
    I --passes--> J[Online A/B test + guardrail constraints]
    
    J --hold out 1% of traffic--> K[Long-term holdout group]
    J --> L[Full launch / take down]
```







This is the **counterfactual problem**. The logged data is only a biased sample of the entire space of ads you could have served. Naively replaying the logs and counting clicks will overestimate the ads the old policy already preferred.

The solution is IPS. Here is a two-ad example explaining the principle and the price (the numbers are verified):

The old policy serves ad A with 90% probability (observed CTR 2%) and ad B with 10% probability (observed CTR 4%). Now you want to evaluate a new policy that always serves ad B.

The old policy's average CTR is `0.9 × 2% + 0.1 × 4% = 2.2%`, and this number cannot represent the new policy's performance at all.
IPS works like this: take a weighted average over all N historical impression samples, giving every ad-B click weight `1/0.1 = 10`; ad-A samples get weight 0.

Formula: `(1/N) × Σ [samples showing B × click / 0.1]`, whose expected result equals 4% — the true CTR of a policy that serves B in full.

⚠️ Note: do not just average the weighted B samples directly — that computes 40%; the denominator must be all N samples.

In this simple case, the 9:1 serving ratio was fixed and random, so averaging the B samples directly also happens to yield 4%; IPS's real value is that it still works when the old policy's serving choices correlate strongly with context.

But IPS has a price: **very high variance**. The estimate rests entirely on the 10% slice of the data amplified 10×, so estimates for low-frequency actions are extremely noisy. This is exactly why the doubly robust estimator was proposed, and it also explains why exploration traffic cannot be too small.

If ad B's propensity equals 0, no amount of weighting can estimate it — this sentence alone proves that **keeping random exploration traffic is mandatory; it is not a nice-to-have, it is a prerequisite**.

The corresponding engineering requirements are equally clear:

at the same moment an impression happens, log the propensity of this serving decision along with it (propensity cannot be reconstructed after the fact); keep a small share of random exploration traffic permanently, so that the propensity of any reasonable candidate ad never becomes 0.

Counterfactual evaluation is a better gate for "can this enter an A/B experiment" than plain offline metrics, but it is still an estimate, not the final conclusion.

The online experiment is the final verdict. In the ads setting, the guardrail trade-off is very clear: the core metric is revenue, but revenue can be piled up short-term at the expense of user experience.

So the A/B experiment tracks **revenue per session (or per request)** while setting user-side red lines: ad load, ad block/report rate, organic content engagement, long-term retention.

A change that lifts short-term revenue by 2% while the block rate rises and session volume falls is essentially negative. Ads revenue is a long-term business; over-monetization churns users.

For long-term effects and market network effects that a two-week A/B test cannot see (advertisers will adjust their bids in response, users will gradually habituate to ads), we separately carve out a small share of traffic (usually 1%) and isolate it long-term, applying no ads-side changes for months, and measure the accumulated long-term impact in this isolated group.

Also monitor advertiser-side health: ad delivery volume, stability of cost per conversion. The ads market is a two-sided market; when advertiser returns suffer, it eventually shows up as platform revenue decline.

In summary: this layered framework is deliberately designed.

Offline calibration + NCE is the fast, low-cost first screen; counterfactual/IPS estimates online effects while correcting selection bias; and the A/B experiment with revenue-experience guardrails plus a long-term isolated holdout is the final basis for launch.

If someone answers only "look at AUC", it means they haven't realized: the model is nested inside a bidding system, the logs are biased, and what you truly care about is the causal effect.

---
## Follow-up deep-dive questions
- Interviewer: AUC went up — can we go straight to launch?
  Answer: No. AUC only measures ranking. If calibration got worse, bids go wrong and auction pricing distorts, so even a better-ranked model can lose money. Check calibration and NCE first, then the counterfactual evaluation result, and only then run A/B.
- Interviewer: The logs contain only ads that won the auction — how does that affect offline evaluation?
  Answer: The data carries selection bias, favoring ads the old model once showed. Direct replay overestimates the original policy. We record propensity scores, keep exploration traffic, and use IPS (paired with variance-reducing model correction) to obtain unbiased counterfactual estimates.
- Interviewer: Revenue rose 2% in the A/B experiment — launch directly?
  Answer: Only if the user guardrail metrics (block rate, ad load, session volume, retention) and advertiser-health metrics all hold steady, and ideally the long-term isolated group confirms the gain is not a short-term habituation effect that will later fall back, can you launch. Short-term revenue bought by overdrawing user experience will definitely reverse later.

## Common mistakes
1. Treating AUC as the ultimate goal and ignoring calibration — even though the estimates are used to compute auction bids;
2. Evaluating the model as a standalone classifier, forgetting it serves the bidding system;
3. Replaying logs directly as if they were unbiased samples, ignoring that the logs contain only auction winners;
4. Not recording propensity scores and keeping no exploration traffic, making counterfactual evaluation completely impossible;
5. Watching only online revenue, with no user-experience or advertiser-health guardrail metrics;
6. Declaring victory on a two-week A/B experiment alone, ignoring real impacts like bid adjustments and user habituation that take months to appear — impacts that can only be observed with a long-term isolated traffic group.

## Key takeaways
- Offline: calibration and NCE matter as much as AUC, because predicted probabilities feed auction bids; calibration cannot be checked globally only — it must be verified per slice;
- The model is not a standalone classifier; it is embedded in the auction flow — evaluate [model + auction] as one whole system;
- The logs carry selection bias and record only auction winners; record propensity scores, keep exploration traffic, and use IPS / doubly robust estimates for unbiased counterfactual evaluation;
- The online A/B test is the final verdict, and must weigh revenue against user-experience guardrail metrics at the same time, paired with a long-term isolated group to capture long-term effects no short experiment can see.

---
## Editor's note

This question separates two kinds of candidates: those who have actually landed an ads system in production, and those who have only read logistic regression theory.


The judging standard is whether the candidate can produce the complete evaluation chain: offline with real attention to calibration and NCE (not just AUC); online A/B balancing revenue and user experience; understanding that the model is nested in the auction and that naive offline replay is biased; and the use of counterfactual/IPS or an isolated traffic group to handle the logs' selection bias.

Interviewers often add follow-ups: **AUC went up — would you launch?** and **the logs contain only winning ads — how does that affect your offline evaluation?**


> The precondition for IPS is [random exploration traffic]; IPS itself is not the precondition. Many candidates can recite inverse propensity scoring fluently but cannot answer: where does the propensity of an ad the old model never showed come from?
> The honest answer: without a random exploration slice in the logs, those ads' propensity equals 0 and IPS cannot evaluate that action at all. So the exploration traffic budget is the foundation on which the entire counterfactual evaluation chain can run.

---
### Flowchart translation
1. Candidate ads → pCTR / pConv model → `score = pCTR × ad value` → auction (second-price) → winning ads shown → biased exposure logs
2. The logs split into two branches:
   - Offline evaluation: AUC, calibration, NCE
   - Counterfactual/IPS evaluation: weighted by `1/propensity`
3. Both evaluation results flow into a decision node: enter the A/B experiment or not
   - Not passing: blocked
   - Passing: online A/B experiment + guardrail metric monitoring
4. A/B results split:
   - 1% of traffic held out long-term (long-term observation group)
   - The rest: decide launch / roll back
