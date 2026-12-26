<!-- en-source: docs/09-面试题/4.生产系统设计/9.搭建支付欺诈模型.md sha256:2f577ca2c40090f3910e4f061457e9fbd2fb50b2095b3dafd0f5768a445e3d6a -->
# Building a payment fraud detection model
Fraudulent transactions are far below 1% of volume; labels only return weeks later, in the form of chargebacks; fraudsters deliberately adversarially probe and adapt their methods against your model. Optimize accuracy alone and the model you end up with will simply approve every transaction. The core of what this interview question tests: **thresholds based on monetary loss, the label delay problem, and a human review queue with fixed headcount**

> One-line summary: do not optimize accuracy and do not use a fixed probability cutoff; set thresholds based on **expected monetary loss**. When [fraud probability × transaction amount] exceeds **the loss from falsely rejecting a legitimate order**, block the transaction; gray-zone transactions go into a human review queue whose capacity is set by the headcount you can actually staff. The hard part: extreme class imbalance, labels returning weeks late with chargebacks, and adversaries (fraudsters) who keep adapting to the model

---
## How to approach it
First explain why accuracy is a trap: fraud is far below 1% of volume, so a model that “approves everything” exceeds 99% accuracy while catching no fraud at all. Our goal is controlling monetary loss, not simply raising classification accuracy, so the objective function must be defined as **minimizing expected loss**:
- Missed fraud (false negative) loss: transaction amount + chargeback fees
- False rejection (false positive) loss: revenue lost from churned legitimate customers, even customers lost permanently

Clarify the business constraints: the payment flow needs real-time decisions with strict latency requirements; the async human review queue has limited headcount; labels lag by several weeks. These three constraints, plus the adversary's adversarial nature, determine every subsequent design choice.

## Strong reference answer
The overall architecture has two tiers:

The real-time scoring module sits inside the transaction authorization flow, with per-inference time controlled at 50~100ms, so use lightweight fast models (gradient-boosted trees, small neural networks) over precomputed features. The model's output is not a simple “approve/decline” but three tiers divided by **expected monetary loss**: approve directly, block directly, and a gray zone in between. The gray zone goes into an async review process (e.g. 3D Secure step-up authentication, transaction hold, human analyst review).

The band thresholds are set by business cost:
> Block when the expected fraud loss from approving the transaction is greater than the expected false-rejection cost of declining it
> $\boldsymbol{p(\text{fraud}) \times amount > (1-p(\text{fraud})) \times false\text{-}rejection\ cost}$
> (Declining an order only costs anything when the customer is actually a legitimate user)

In other words: a 5,000 USD transaction gets blocked at a very low fraud probability, while a 5 USD small coffee order needs an extremely high fraud probability to be blocked.

**The same fraud probability does not necessarily mean the same decision — the transaction amount itself is part of the threshold**

```mermaid
flowchart LR
    T[Transaction] --> FS[Feature service<br/>velocity, graph links, device info]
    FS --> RS[Real-time scorer<br/>GBDT, ~50ms latency]
    RS --> JUDGE{Compare expected monetary loss & false-rejection cost}
    JUDGE -- Low loss (safe) --> A[Approve]
    JUDGE -- High loss (high risk) --> B[Block]
    JUDGE -- Gray zone --> RQ[Review queue / step-up verification<br/>capacity limited by headcount]
    RQ --> AN[Analysts label cases]
    AN --> C[Chargeback records<br/>labels return weeks later]
    C --> RS
```

### A worked example of the threshold formula (easy to narrate in an interview)
Assume falsely rejecting one legitimate order causes a combined loss (lost margin + support cost) of 15 USD.
Block condition: $\boldsymbol{p \times amount > (1-p)\times15}$
Rearranged: $\boldsymbol{p > \dfrac{15}{amount +15}}$
- 5,000 USD transfer: blocked when $p>15/5015≈0.3\%$
- 5 USD coffee order: blocked only when $p>15/20=75\%$

Small orders are blocked only when the model is nearly certain it is fraud; everything else either gets step-up verification or is approved directly.
The same model score — say a 1% fraud probability — blocks the 5,000 USD order and approves the 5 USD order, and both decisions are correct.
A system that uses one uniform fixed probability cutoff will trip up for sure: either it keeps losing money on high-amount fraud (e.g. waving through a large order with 0.8% probability), or it false-rejects large numbers of small legitimate buyers (rejecting the coffee order at 2% probability, enraging users). Telling this example in an interview — no formulas needed — makes the **cost-sensitive** core idea clear.

### Feature engineering: what decides the fraud model's win or loss
Raw transaction fields have limited value; the strongest signals are **velocity features and graph linkage features**
1. Velocity features: the number of transactions for this card/device/IP in the past 1 minute/1 hour/1 day; spend in the last hour compared against the account's historical baseline; how many different bank cards this device has been bound to
2. Graph linkage features: is this device, email or shipping address linked to other accounts with chargebacks? Fraud rings share infrastructure; a transaction that looks fine on its own is extremely risky if its device is linked to 12 charged-back accounts
3. Other signals: account age, input/session behavior anomalies, device fingerprints, card BIN code not matching geography

These features must be computed identically online in real time and offline in training, maintained uniformly by a **feature store**, otherwise you get train/serve skew, and online performance collapses inexplicably.

### Labels: the subtlest, most central difficulty of the fraud scenario
Ground-truth labels mostly come from chargebacks, which return 2~12 weeks after the transaction completes.
That means at any moment, the most recent few weeks of data are unlabeled/partially labeled: when a new fraud attack bursts out, the training set cannot see any of those fraud samples until the chargebacks come back.
The problem it creates: a model retrained today has learned the fraud distribution of 1~2 months ago; naive metrics computed on recent data look great only because the fraud labels have not returned yet.

Mitigations:
- Manage label maturity explicitly: only mark a transaction as “a legitimate order” after the chargeback window has closed
- Use analyst review verdicts and user-reported fraud as fast, partial labels to respond to attacks earlier
- Monitor leading indicators: approval rate, score distribution shift — these indicators expose a new attack earlier than chargebacks do

|Approach|Objective|Why it fails / works in the fraud scenario|
| ---- | ---- | ---- |
|Accuracy, fixed 0.5 threshold|Classification accuracy|Approving everything gets 99%+ accuracy — completely useless|
|Maximize AUC / F1|Ranking quality, balanced errors|Ignores that the loss from one missed 5,000 USD charge and one missed 5 USD charge are completely different|
|Expected monetary loss|Fraud loss + false-rejection loss combined|The right objective: tied to transaction amount, aligned with business returns|
|Capacity-constrained thresholds|Minimize loss while meeting the review headcount cap|Matches real operations: gray-queue ticket volume cannot exceed analyst capacity|

### Class imbalance & evaluation metrics
Do not chase accuracy; the positive rate is roughly 0.5%, so accuracy is meaningless.
Prefer **PR-AUC (the precision-recall curve, focused on the rare positive fraud class)**, report precision at fixed recall and recall at fixed precision; the final deployment metric becomes: total fraud amount blocked VS the amount of legitimate orders falsely rejected.
Handling imbalance in training: class weights, Focal Loss; do not oversample blindly — artificially synthesized fraud samples easily drift away from the real distribution.

Operations constraint in focus: the review queue's capacity is fixed. If analysts can process at most 5,000 tickets a day, the gray-zone threshold must be tuned to produce about 5,000 tickets a day. **The operating point is decided by the precision corresponding to the ticket volume the team can actually carry, not the F1-optimal point on a chart**.

### Adversarial drift
Unlike ordinary machine learning tasks, fraudsters actively probe the system, find the rules that let them through, and concentrate their operations in that gap; the model going live itself changes the data distribution.
Defenses:
- Continuous monitoring of score distributions and feature drift
- High-frequency retraining under the label-delay constraint
- Keep a rules layer above the model: after analysts discover a new attack pattern, rules can ship quickly without waiting for the model to iterate
- Champion/challenger canary validation: the new model is first compared on live traffic and only takes over decisions once stable

The blind-spot trap: **blocked transactions never produce chargebacks**, so the model never learns that orders it declined were actually legitimate.
Solution: randomly approve a small share of gray-zone traffic as a control group, to get an unbiased estimate of the false-rejection rate.

### Online experiments and circuit breakers
Run A/B experiments (champion vs challenger comparison). Core metrics: fraud amount blocked, false-rejection rate on legitimate orders, queue ticket volume versus the headcount cap.
Automatic rollback breaker conditions:
- False-rejection rate spikes (large numbers of legitimate customers declined; revenue lost, trust damaged)
- Review tickets severely exceed processing capacity
- Approval rate falls off a cliff for some customer segment

Fairness needs monitoring too: the model must not show differentiated false rejections across regions or card networks; monitor rejection rates per group. Catching more fraud is not success if the cost is large numbers of legitimate users in some regions getting hurt — that solution has failed.

---
## Interviewers' frequent follow-ups & answers
1. Interviewer: The model's accuracy is 99.5% — can we ship it directly?
> Answer: No. Fraud is below 1% of volume, so approving everything reaches that accuracy. Look at PR-AUC, and the [fraud amount blocked VS false-rejection loss] trade-off at the chosen operating point.

2. Interviewer: Chargeback labels take weeks to come back — how do you handle that?
> Answer: Manage the label maturity window explicitly; use analyst-confirmed tickets as fast labels; monitor leading indicators such as approval rate and score distribution, so you get early warning before chargebacks confirm a new round of attacks.

3. Interviewer: How do you set the threshold?
> Answer: Minimize expected monetary loss under the review-headcount constraint; total gray tickets cannot exceed analyst capacity, so the threshold is decided by the precision corresponding to the ticket volume you can carry, not the F1 peak.

4. Interviewer: Fraudsters will specifically target the model — what then?
> Answer: Continuous monitoring of distribution drift, high-frequency retraining, a rules layer to backstop new attacks; canary comparison before rollout; a randomly approved control group in gray traffic, used to expose false-rejection blind spots.

## Common mistakes
- Optimizing accuracy with a fixed 0.5 probability cutoff in a 0.5% fraud scenario, ending up with an approve-everything model
- Judging 5 USD and 5,000 USD transactions with the same probability threshold, never folding the transaction amount into the loss
- Assuming labels are available in real time, and reporting inflated, good-looking metrics on recent data whose chargeback cycles have not closed
- Picking the operating point off the F1 curve, completely ignoring that the review team can only process a tenth of the tickets
- Ignoring that the adversary is dynamically adversarial — the model sits still while fraudsters route around it
- Ignoring the information blind spot of blocked transactions: the model cannot learn which rejections were wrong

## Key takeaways
1. Thresholds based on **expected monetary loss**: compare $p(\text{fraud})×amount$ against the false-rejection cost, not accuracy or a fixed probability; the transaction amount itself is part of the decision
2. Two-tier architecture: a ~50ms real-time scorer dividing approve/block/gray queue; an async review queue with a ticket cap constrained by headcount
3. Velocity features and graph linkage features work far better than raw fields; supply them through a feature store to avoid train/serve skew
4. Design up front for label delay, adversarial distribution drift, and the information blind spot on blocked samples; business metrics track monetary loss and false-rejection loss, with automatic circuit breakers in place

---

The senior-level core is **cost-sensitive thinking**: fraud is far below 1% of volume, so accuracy has no reference value (approving everything gets 99%+ accuracy); strong candidates set thresholds from expected monetary loss and false-rejection cost, not a fixed probability cutoff. Interviewers probe label delay (chargebacks lag by weeks, the model trains on stale labels, new fraud bursts are hard to notice in time) and adversarial drift (fraudsters probing and routing around the model). The wrong-answer pattern: “train XGBoost, optimize AUC, cut at 0.5”. They also dig into the review headcount constraint: the threshold is ultimately decided by the analysts' daily ticket ceiling, not the F1-optimal value.

> The blind spot that separates candidates most on this question: blocked transactions never produce chargebacks, so the model never receives the signal “this rejection was wrong”; your computed precision looks good only because the metric only counts the orders you approved. The practice: keep a small randomly approved control group inside the gray zone — the only way to estimate the false-rejection rate without bias.
>
> Also bind the review queue's constraint. The ceiling on the gray band's width is the analysts' headcount. So the real meaning of “optimize the threshold” is: **lock in the precision at the ticket volume the team can process today**. If your operating point produces five times the queue's capacity in tickets, that is not choosing a threshold — that is manufacturing a ticket backlog.
