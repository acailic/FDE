<!-- en-source: docs/09-面试题/2.RAG和Agent系统/5.rag系统评估.md sha256:0a82e933ada34654d1545d20f378a0004612f77b1e060b13cad3ccc4d67809df -->
# Before letting a customer launch a RAG system, how would you evaluate it?
“Evaluation first” is the number-one assessment criterion in FDE (Forward Deployed Engineer) design interviews. This question is a must-know fundamental.


**Key points at a glance**: build a 50-100 question golden set from real user questions, each labeled with its source passage; split retrieval and generation into two independent metric sets, so the launch gate can catch a failure in one stage without the other stage masking it; finally freeze this set as a regression suite in CI.

## How to approach it
There is a kind of answer that sounds rigorous but is worthless: quoting an uncalibrated LLM judge's score outright.
Structure the answer in three layers: build the golden set; measure retrieval and generation separately; define the launch gate together with the customer.


**The answers that sound rigorous but collapse under pressure usually rest on a single number from an uncalibrated judge: “our test set scores 87%.”** Ask who built the test set and how the judge itself was validated, and that number usually falls apart on the spot. This is the core question lurking behind every other design question: in AI labs, proactively raising evaluation is the strongest signal in the entire engagement.
Land it in three layers: build the golden set; evaluate retrieval and generation separately; define the go-live gate together with the customer.


## Strong reference answer
Build the golden set first: collect 50-100 questions from real users (sources: pilot logs, support tickets, domain expert interviews) — **never let the developers invent the questions themselves**. Developer-written questions come out too well-formed, missing the jargon, typos and ambiguity of real traffic.
Each sample contains: the user question, the correct answer, and the source document/passage.
The set must include an adversarial subset: questions whose answers are not in the knowledge base (the system should refuse to answer), ambiguous questions, multi-document questions, and stale-data traps.

> A single worked labeling sample makes the abstract “golden set” concrete; until you have seen one complete sample, “golden set” remains a fuzzy concept.
```
Question: "wat is teh SLA if lakehouse ingest is delayed?" ← sample, mimicking a real ticket, all typos preserved
Correct answer: "4 business hours for P1 sources, next day otherwise (Ops Runbook 3.2)"
Source: ops‑runbook.pdf, section 3.2, chunk ID 8841
Category: answerable / single-document
---
Question: "can we terminate the Danube contract early?"
Correct answer: refuse to answer; this contract is not in the knowledge base
Source: none
Category: content not in the knowledge base (adversarial)
```

The second sample is a case developer-made test sets almost never cover, yet it is exactly where enterprise launches blow up. Keep the original typos in the first sample; quietly fixing them just teaches your system to handle user input that does not exist.

Next, measure in two stages. One blended “overall accuracy” number cannot tell you which part to fix.
1. **Retrieval**: use Recall@k and MRR against the labeled source passages to check whether the right chunk made it into the context.
2. **Generation**: given the right context, evaluate whether the answer is faithful (no claims unsupported by the context) and whether it is correct.

Faithfulness and correctness can be scored with an LLM as judge, but only with a rigorous rubric behind it, calibrated on roughly 50 human-labeled samples; the target is **85-90% or higher agreement** between judge and human labels before you trust the judge's output.
That target has literature behind it: Zheng et al.'s 2023 paper “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” reports that strong judge LLMs agree with human preferences over 80% of the time — the same level as agreement between two human annotators.
Your domain's rubric is stricter than general chat, so you can expect slightly higher agreement.
If agreement is below the human-to-human baseline, the rubric is the problem, not the model.

Calibration is a process, not magic: have the LLM judge and a domain expert independently judge the same 50 samples, compute the agreement rate, and study the disagreements closely. The disagreements cluster: judge models tend to go easy on answers that “read well but are not supported by the source” — which is precisely the error this evaluation exists to catch.
If agreement is low, tighten the rubric and rerun; if it stays low, that dimension is not fit for automation and must keep a human review step.

The value of separate measurement is fault localization: say end-to-end accuracy is 60%; decompose it into “70% retrieval recall, 85% generation correctness given the right context”, and you know the root cause is in retrieval.


```mermaid
flowchart TD
    A[Golden set<br/>golden test set] --> B[Retrieval metrics<br/>recall MRR<br/>retrieval metrics: recall, MRR]
    A --> C[Generation metrics<br/>faithful correct<br/>generation metrics: faithfulness, correctness]
    
    B --> D{Launch gate<br/>go-live gate}
    C --> D

    D -- Pass --> E[Ship and freeze as CI gate<br/>ship the release and freeze it as the CI gate]
    D -- Fail --> F[Fix the failing stage<br/>fix the failing stage]
```



The two arrows converging on the launch gate are the point: retrieval and generation are graded independently. One stage's failure is not masked by the other stage's good results, and you know exactly which side to fix.

Also evaluate **refusal behavior**: the “hallucinated answer rate” on adversarial samples whose content is not in the knowledge base is often an enterprise customer's launch veto metric. One confident hallucination costs more trust than ten honest “I don't know”s.

Finally, nail down the launch gate together with the customer. Example: overall golden-set accuracy ≥ 85%; hallucination rate on adversarial samples ≤ 2%; p95 latency under 5 seconds; plus a defined escalation path for failures.
Note: metrics from a small sample set are observations, not guarantees. If 50 independent samples show zero hallucinated answers, the upper bound of the 95% confidence interval is still nearly 6%. Keep growing the adversarial set as the project progresses.
Every criterion must be written down in black and white, turning “the demo looked good” into a reproducible, enforceable formal agreement.

|Stage|Metrics|What a low score means|
| ---- | ---- | ---- |
|Retrieval|Recall@k, MRR|The right chunk never made it into the context|
|Generation|Faithfulness, correctness|The context was right, but the answer adds unsupported claims or is simply wrong|

> Note: the two stages multiply. 70% retrieval recall × 85% generation correctness = about 60% end-to-end accuracy — which tells you to fix retrieval first.

## Follow-up questions interviewers ask
**How big does the golden set need to be?**


> “How big does the golden set need to be?” 50 cases are enough to catch major regressions; 200+ covers finer scenarios; keep growing the set weekly from real production failures.
> “Can you trust an LLM as judge (LLM-as-judge)?” Yes for faithfulness evaluation if it has a scoring rubric and is calibrated; less trustworthy for open-ended output quality.
> “What happens after launch?” Sample real production traffic and score it, feed user-negative cases back into the set, keep watching the retrieval score distribution for drift to catch model drift.


|Common pitfall|Root cause of failure|The right answer|
| ---- | ---- | ---- |
|A single blended “accuracy” score|You cannot tell whether retrieval or generation failed, so you cannot localize the fault|Track retrieval and generation as two separate metric sets|
|All test questions written by developers|Wording too idealized; misses real users' typos, jargon and ambiguity|Questions come from tickets and pilot logs, with correct answers labeled by domain experts|
|An LLM judge with no human calibration|Far too lenient on fluent but false answers, so the evaluation itself is untrustworthy|Run a 50-sample human-judge agreement check and review every disagreement|
|No “refuse to answer” test samples at all|Hallucination risk cannot be measured — fatal in enterprise settings|Add chunks whose content is not in the knowledge base, with “refuse to answer” as the correct answer|

## Common mistakes
Saying “we ran tests” without stating which metrics, how big the set was, or where the questions came from.
Reporting one blended end-to-end accuracy number that cannot localize the fault.
Every eval sample written by the developers.
Skipping the “refuse to answer” adversarial samples. When the interviewer plays the enterprise customer, they will always ask: **what does the system do when the answer is simply not in the documents?** Fumbling this costs you the point.

## The correct practical steps
1. Extract 50-100 questions from real business traffic; have domain experts label the correct answers and their source passages. Add adversarial samples whose answers are not in the knowledge base, with “refuse to answer” as the correct answer.
2. Compute Recall@k and MRR for retrieval; evaluate faithfulness and correctness for generation — **never merge the two into one overall score**.
3. Take 50 samples, have both a human expert and the LLM judge score them, compute the agreement rate, and review each disagreement.
4. Put the launch criteria in writing with the customer, including every threshold and the p95 latency target. From then on, run the full evaluation on every prompt change or model switch, wired into CI as regression tests.

### Key takeaways
- Golden-set material comes from real users and domain experts, not the dev team; label every sample with its source passage.
- **Retrieval and generation must be split into two independent metric sets**, so faults can be localized instead of masked by a blended score.
- Any LLM judge must be calibrated on roughly 50 human-labeled samples. Freeze the launch criteria as a CI regression suite.

> **Editor's note**: this extends into a natural follow-up interview question: who writes the golden set, and how do you keep the evaluation objective and fair? The strong answer: domain experts do the labeling, not engineers; retrieval and generation are measured separately, so the launch gate catches a single-stage failure instead of masking it.
> The answer that sounds rigorous but is worthless: quoting an LLM judge's score with no human calibration — a judge without human validation is just a subjective hunch wearing decimals.

---
### Comments

Refusal really is the make-or-break launch gate, but be careful how you score it: “the system chose not to answer” and “the system chose not to answer for the right reason” are not the same thing.
Some questions the knowledge base could answer, but poor retrieval makes the system refuse outright. That scores as a “pass” on the refusal metric while actually being a failure.
Refusal itself needs to be decomposed too — track refusal precision and refusal recall separately, the same way we split retrieval and generation metrics.
