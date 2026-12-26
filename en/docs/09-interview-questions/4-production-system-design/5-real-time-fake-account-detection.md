<!-- en-source: docs/09-面试题/4.生产系统设计/5.实时检测和虚假账号.md sha256:0654e28bd53351500cfcc29b576e36ac9760eff1916d8097a14228d7d1702595 -->
# Design a system that detects bot accounts and fake accounts in real time.

Positives may make up as few as one in a thousand; labels come back late and noisy; and the moment your model goes live, attackers start probing it. This is a very special kind of machine learning problem: the data itself actively tries to deceive your system. So beyond the classifier itself, labels, latency and the cost of enforcement actions are equally central to the design.

---
### One-line summary (TL;DR)
Build a two-tier system: a low-latency model that synchronously blocks obviously malicious behavior at request time based on simple signals, and a slower behavioral/graph model that scores accounts at session level to catch coordinated, gang-style abuse. Build a weak-label and delayed-label pipeline; set thresholds by the asymmetric cost of falsely banning real users vs missing bots; route mid-confidence suspicious cases to human review; and monitor adversarial data drift — because attackers keep iterating to bypass your defenses.

## How to approach it
First clarify three things: which enforcement actions the model's score can trigger (silent flagging, CAPTCHA challenges, rate limiting, outright bans), because the cost of each error sets the threshold; latency requirements (login and post checks need under 100 ms, while periodic account audits can tolerate seconds); and where labels come from — in this scenario there are almost no clean ground-truth labels at decision time.

Derive the design backwards from **enforcement costs and the real constraints on labels**, not forwards from the model. Core traits of this scenario: extreme class imbalance (positives well below 1%), attackers that keep adapting, and labels that are scarce, low-quality and delayed.

## Strong reference answer
Split the detection pipeline by latency and signal richness.

**Real-time tier**: for every sensitive action (sign-up, login, posting, sending a friend request, placing an order), score within a few to a few dozen milliseconds using lightweight features: request rates, IP/ASN reputation, device fingerprints, header anomalies, account age, simple frequency aggregates from the feature store. Its job is to synchronously block obvious, large-scale malicious behavior and trigger risk-control friction.

**Near-real-time tier**: score accounts over a session or a rolling time window using more expensive behavioral and graph features: behavioral time-series entropy (scripted operations are often more regular in timing than humans; note this signal is weak on its own — attackers add random jitter to evade it), graph signals (shared devices/IPs, highly similar follow graphs, clustered sign-up times, embeddings of the account-device-IP graph from a graph neural network GNN), cross-account content similarity.

Coordinated fake-account abuse looks normal when each account is inspected alone and jumps out at cluster scale, so the graph model tier exists specifically to catch batch attacks that the lightweight real-time tier misses.

> Flow diagram:
Account activity → feature store (frequencies, device, IP reputation) → real-time model (low latency)
- High score: execute a risk-control action (challenge/rate limit/ban)
- Uncertain: send to the human review queue; review verdicts generate corrective labels stored in the weak-label store and used for model retraining
- Low score: allow through

A second pipeline: account activity is fed to the near-real-time graph/behavior model, and its output likewise flows into risk-control actions and the label feedback loop.

Labels are the real hard part. At decision time you can barely tell whether an account is a bot. Build labels by fusing several weak, delayed sources: human-review confirmed labels; labels of accounts later taken down for spam/fraud; rule-generated weak labels (anomalous velocity, known bot IP ranges); honeypot/trap labels (only automation triggers them); delayed downstream feedback labels (chargebacks, mass user reports, violating content removed days later).

Treat these labels as noisy data and use **positive-unlabeled learning (PU Learning)**, because “not caught yet” does not mean “the account is legitimate”. Label delay creates a business problem: if confirming a bot account takes a week, your training set always lags the current attack — which is exactly why monitoring and fast retraining are pillars of this system.

Class imbalance and evaluation metrics.

When positives are under 1%, accuracy carries no signal at all, and even ROC-AUC can mislead. Optimize PR-AUC; at the threshold you actually deploy, report precision and recall, and also track recall on known attack families. Class weights and Focal Loss beat plain oversampling; SMOTE on adversarial tabular or graph data easily fabricates fake positives that do not match reality — not a good option.

Thresholds are a business decision, and the core is **asymmetric cost**: falsely banning a paying real user (user trust, support load, churn, public backlash) costs far more than letting one bot through. So for hard bans, bias toward high precision and accept lower recall; for low-confidence cases use softer measures (CAPTCHA, rate limiting, shadow restrictions), where a wrong call is cheap and reversible. The cleaner design is **tiered responses by score band**, not a single “ban/allow” line.

| Score band | Action | Rationale |
| ---- | ---- | ---- |
| Very high confidence | Automatic ban/block | False-positive risk is low enough; the volume is too large for humans to handle |
| Uncertain middle band | Challenge (CAPTCHA, step-up verification, rate limiting) or human review | Reversible risk-control friction; humans decide, and labels come out of it |
| Low score | Allow through, keep logging | A miss is cheap; the behavior model still gets another chance to catch it later |

Adversarial data drift and the feedback loop. Unlike tasks such as watch-time prediction, there is an adversary behind the data distribution here. The moment you block one kind of signal, attackers rework it (rotating IPs, randomizing timing, mimicking human behavior curves), and a static model decays in days, not quarters.

Countermeasures: continuous monitoring of score distributions and per-feature drift; track recall on known malicious accounts using honeypot accounts; scheduled and triggered retraining; ensemble stable simple signals with model-learned signals so that bypassing any single feature does not take down the whole model. Keep part of the signals secret and rotate trap rules; a fully public rule set is a bypass manual written for attackers.

Beware the feedback-loop trap: if the model only ever sees accounts that passed through it, the training data slowly skews toward “bots that impersonate humans well” — exactly the attacker's goal, and a sampling trap. Add exploration: occasionally let through some flagged-suspicious accounts, run shadow monitoring, and keep observing the attacker's new evasion techniques.

**Human-in-the-loop is not a fallback — it is the label production engine and the safety valve**

Cases in the uncertain score band enter the review queue; human verdicts produce high-quality labels, provide an appeal channel for false positives, and can surface never-seen attack types before the model has learned them. Tune the band width to reviewer capacity to control queue inflow.

## Questions interviewers commonly ask next
- Q: The attacker changes behavior overnight and recall collapses. What do you do?
A: Expect this in advance. Drift monitoring and honeypot recall alerts fire first; retrain quickly on freshly human-labeled data; temporarily raise the weight of stable base signals and graph clustering results (even if individual account behavior changed, batch attack accounts still cluster); widen the human review band until the model recovers.
- Q: How do you avoid banning real users?
A: Asymmetric thresholds + tiered responses (challenge first, ban only as a last resort), a human review band, an appeal channel, precision evaluated at the ban threshold; before any new model goes live, validate it in shadow mode without executing real enforcement actions.
- Q: Why graph models instead of only per-account features?
A: Gang-style abuse is invisible at the single-account level and only exposes itself as clusters (shared devices/IPs, synchronized sign-ups, highly similar networks); graph neural networks or community detection catch batch attacks that a per-request model cannot see.
- Q: There is no ground truth at decision time — where do labels come from?
A: Fuse human verdicts, downstream feedback (chargebacks, mass reports), rule-based weak labels, honeypots; labels are noisy by nature, so use PU learning — unlabeled does not mean negative.

## Common mistakes
Treating it as an ordinary imbalanced classification task: only SMOTE, only optimizing F1, no thought for the attacker; optimizing accuracy or ROC-AUC in a 1%-positive scenario instead of PR-AUC and precision/recall at the deployed threshold; a single ban/allow threshold that ignores how much more a false ban costs than a miss; assuming clean labels at decision time when labels actually arrive days late and noisy; shipping the model with no drift monitoring and no retraining mechanism, letting it silently decay as attackers iterate; no human-in-the-loop process, losing both the appeal channel and the source of high-quality labels.

## Key takeaways
1. Two-tier architecture: a lightweight front interception tier within 50ms + a slower behavioral/graph model that catches coordinated attacks
2. Labels are scarce, weak and delayed; sources include human review, downstream outcomes, rules, honeypots; unlabeled ≠ legitimate
3. Thresholds follow asymmetric cost: a false ban costs far more than a miss; tiered response, uncertain cases go to humans
4. The data distribution is adversarial; monitor drift, retrain fast, keep some signals secret; evaluate with PR-AUC and honeypot recall, not accuracy

What senior interviewers probe: whether the candidate understands this is an **adversarial problem with scarce labels**, not an ordinary imbalanced classification task. Strong candidates separate the fast lightweight real-time model from the slow graph/behavior model; tie the operating point of precision and recall to the cost of wrong enforcement (banning a real user vs letting a bot through); design the weak-label, delayed-label and human review processes.

An answer that sounds rigorous but says only “use SMOTE, optimize F1” without mentioning label delay, data drift or the asymmetric cost of false positives is not acceptable. Interviewers follow up with “the attacker changed behavior overnight and recall collapsed — what do you do?” to test the candidate's grasp of retraining and monitoring.



The answer to “recall collapsed overnight” best separates people who have actually built risk-control/anti-abuse systems from those who have not.
Single-account behavior is the easiest thing for an attacker to change; but the clustering signatures of gang attacks are hard to remove: shared devices, synchronized sign-ups, near-identical graphs.

So when the request-side real-time model degrades, raise the weight of the graph model tier and widen the human review band to buy time for retraining — because these coordinated clustering signals often survive the evasion tactics that kill single-account features.
