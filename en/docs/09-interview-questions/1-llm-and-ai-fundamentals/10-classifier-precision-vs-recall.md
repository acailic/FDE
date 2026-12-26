<!-- en-source: docs/09-面试题/1.LLM和AI基础/10.分类器精确率和召回率选择.md sha256:504ab402cce4d17f63cc7fc4b95fd5cfc201dbe066b7f62b3ea8e7f8d894eeca -->
# You are building a classifier to flag risky contract clauses. Should you optimize precision or recall?
This is a classic metrics question with a business-scenario twist. The answer cannot be a bare “recall”: argue from the **cost of each error**, then add a threshold strategy. Interviewers grade your reasoning, not which metric you picked.


> **Question 10: You are building a classifier to flag risky contract clauses. Should you optimize precision or recall?**

> TL;DR (in one sentence): **Optimize recall**. Missing a risky clause creates legal exposure with no second chance to catch it, while a false alarm costs a reviewer 30 seconds. But you must set a **precision floor** (otherwise alert fatigue cancels out the recall you gained), and you pick the actual operating point on the precision-recall curve together with the business side.

## How to approach it
Do not blurt out a metric. First analyze what each type of error costs and who consumes the model's output — that is what this question really tests. Then give your choice, explain the operating-point logic, and be explicit about which metrics you would actually report.

### Strong answer
Give the definitions up front: **precision** — of all clauses the model flagged, the share that are truly risky; **recall** — of all truly risky clauses, the share the model successfully flagged. The two trade against each other through the decision threshold.

flowchart TD
    A{Clause is actually<br>risky?}
    %% Yes branch
    A -- Yes --> B{Model flagged it?}
    B -- Flagged --> C["True positive:<br>caught"]
    B -- Missed --> D["False negative:<br>legal exposure, no<br>second catch"]
    %% No branch
    A -- No --> E{Model flagged it?}
    E -- Flagged --> F["False positive: 30s<br>of reviewer time"]
    E -- Not flagged --> G["True negative: fine"]

Error costs are the core; map them onto the confusion matrix:
- **True positive**: the clause is truly risky and the model flags it
- **False negative**: the clause is truly risky and the model misses it, leaving it unflagged (legal exposure, no second chance)
- **False positive**: the clause is not risky and the model flags it anyway (costs a reviewer 30 seconds to read and clear)
- **True negative**: the clause is not risky and the model correctly leaves it unflagged

In contract review, the false negative — a high-risk indemnification clause slipping through unflagged — creates real legal exposure, and nothing downstream gets a second chance to catch it. A false positive costs a reviewer one 30-second read.
The two error costs differ by orders of magnitude, so recall is the priority, and precision only has to stay within what reviewers find acceptable. The system is positioned as a safety net under human review, not a replacement for humans.

> Saying “maximize recall” alone is a junior answer, because 100% recall is trivial: flag everything, and the model is just a highlighter, not a classifier at all. Real engineering means choosing the right **operating point**: push recall as high as possible on a labeled eval set — 95% or above, say — while holding a precision floor so the tool remains usable.
> If lawyers see 9 false alarms for every 1 true alert, they will ignore alerts entirely; **alert fatigue quietly destroys your effective recall**. That floor must be confirmed with the actual reviewers, not assumed.

Alert fatigue can be expressed as a simple formula, turning “reviewers get annoyed” into something you can reason about quantitatively:
The system's **effective recall = the model's own recall × the reviewer's hit rate on true alerts**.
Example: tune the threshold to 95% model recall, but the flood of false alarms makes reviewers skim, and their hit rate on true alerts drops to 60%; effective recall = 0.95 × 0.60 = 57%.
A more conservative threshold yields only 75% model recall, but the alert queue is cleaner, reviewers stay focused, and the hit rate is 95%: effective recall = 0.75 × 0.95 = 71%.
The configuration with the worse model metric performs 14 percentage points better in practice. The precision-recall curve itself will never show this, because the curve does not know a human sits in the loop. Setting a precision floor is essentially **protecting recall that actually works**, not a compromise.

Putting it into production: build an eval set of a few hundred lawyer-labeled clauses with ground truth, plot the precision-recall curve, and pick the threshold jointly with the business side — the trade-off becomes an informed business decision, not a private technical choice made by engineers.
Report precision and recall at the chosen threshold, plus the review burden (how many alerts each contract generates).
Different clause types carry different risk levels (limitation-of-liability clauses vs. governing-law clauses), so set thresholds separately per category.

Bonus framing: the trade-off inverts with the deployment mode. If the classifier's output is executed automatically with no human review, prioritize **precision**. A wrongly executed action is expensive; a missed opportunity is cheap.
The core insight interviewers want: metric choice is decided by the error-cost matrix and by whether a human is in the loop — not by habit.

|Scenario|What to optimize|Error costs|
| ---- | ---- | ---- |
|Alerts go to human review as a safety net|Recall|Missing a risky clause means legal exposure with no second chance; a false alarm costs a reviewer 30 seconds|
|Recall is already high, but reviewers start ignoring alerts|Precision floor|Unbounded false positives cause alert fatigue, which indirectly causes misses|
|Output executes automatically with no human involvement|Precision|A wrongly executed action is expensive; a missed opportunity is cheap|

### Follow-up questions interviewers often ask
1. “Why not use the F1 score?”
F1 weights precision and recall equally, which is exactly wrong when the two error types are asymmetrically costly. If you must pick a single number, use the F-beta score with β > 1. But a precision-recall curve plus a chosen operating point conveys far more useful information.

2. “97% accuracy — isn't that good?”
Accuracy is meaningless under class imbalance. Example: if only 3% of clauses are risky, a model that flags nothing at all scores 97% accuracy.

3. “Where do the labels come from?”
A gold-standard dataset labeled by lawyers, plus an inter-annotator agreement check, because “risk” itself involves subjective judgment.

4. “What changes if you swap the traditional classifier for an LLM with a prompt?”
The metrics do not change. Tuning becomes iterating on the prompt and the decision criteria, and you still need confidence scores.

### Common mistakes
- Answering “recall” on reflex with no error-cost analysis: right answer, missing logic, almost no credit.
- Ignoring alert fatigue: unbounded false positives indirectly cause real misses of risk.
- Citing accuracy in a class-imbalanced problem.
- Engineers picking the threshold privately instead of making the trade-off decision with the business side.

### Key takeaways
1. The case for recall comes from asymmetric error costs, not from default habit.
2. **A precision floor is indispensable**: alert fatigue turns floods of false positives into de facto misses.
3. Pick the operating point on the precision-recall curve together with the business side; report alerts per contract alongside precision and recall.

> Editor's note: the follow-up scenario designed to screen out candidates who pick recall on reflex: **if the output is executed automatically, with no human review in the loop**. The cost matrix flips completely, and precision becomes the priority. Alert fatigue still matters: floods of false alarms make handlers ignore alerts wholesale, silently destroying the recall you worked to gain.

> One underappreciated side of alert fatigue: reviewers do not err uniformly — they relax first on high-volume, repetitive, tedious clause types. So the global precision floor can look fine while the truly high-risk categories (indemnification clauses, say) are drowned in false alarms that nobody reads carefully anymore. Per-category precision floors are not a nice-to-have; they are the necessary means of guaranteeing high-risk clauses actually get recalled.

---
### Terminology
Precision: precision
Recall: recall
False Negative: false negative (a miss)
False Positive: false positive (a false alarm)
Alert fatigue: alert fatigue
PR-curve (Precision-Recall curve): the precision-recall curve
F-beta: the Fβ score
Class imbalance: class imbalance
Human-in-the-loop: a human participating in the process, a human in the loop
Ground truth: the standard answer, the gold standard
Operating point: operating point
Precision floor: precision floor
