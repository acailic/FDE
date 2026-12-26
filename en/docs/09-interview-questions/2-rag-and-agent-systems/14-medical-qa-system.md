<!-- en-source: docs/09-面试题/2.RAG和Agent系统/14.构建医疗领域问答系统.md sha256:cb773942c8053e01f88cc01afa5fcd278526b9721313f3b660f04b163dc7b028 -->
# Build a document QA system for healthcare: a wrong answer is worse than no answer. How do you make the system reliably say “I don't know”?
**A calibrated refusal is a system capability, not a one-line prompt. Know the four classes of refusal signals, the “precision at coverage” evaluation framework, and why simply telling the model to “say you don't know” fails the interview.**


## 13 Build a document QA system for healthcare: a wrong answer is worse than no answer. How do you make the system reliably say “I don't know”?
> TL;DR: a calibrated refusal is a system-level capability, not a one-line prompt. Stack four independent signals (retrieval gating, grounded generation, faithfulness checking, optional self-consistency checking); measure **precision at coverage** on an eval set containing unanswerable questions and false-premise questions; and give refusal a usable fallback so the customer is willing to keep the feature.

---

## How to approach it
Set the goal: this is a precision-recall trade-off problem whose core requirement is **precision first**. The system answers only when it has sufficient grounds, and refuses in all other cases. First clarify who the users are: clinicians, or ordinary patients? And what is the fallback path after a refusal? A refusal must not dead-end the user's flow.

### Strong answer: stack four refusal signals, each intercepting one class of failure
```mermaid
flowchart TD
    A[User question] --> B[Retrieval gating]
    B -->|score below threshold| C[Refuse: show the most relevant reference sources]
    B -->|score above threshold| D[Grounded generation, every claim cited to its source]
    D -->|insufficient evidence: insufficient_evidence| C
    D --> E[Faithfulness check, NLI natural language inference]
    E -->|an unsupported claim exists| C
    E -->|everything is corroborated by retrieved content| F[Output the answer with citations]
```

1. **Retrieval quality gate**
If the reranker's top score is below threshold, skip generation entirely; reply “I could not find this in the documents”, and attach links to the highest-similarity documents.
Calibrate the threshold on a golden eval set that contains many **unanswerable questions**. This step intercepts “the answer is not in the knowledge base” scenarios before the model even starts making things up.

2. **Generation under grounding constraints**
The prompt contract: **answer only from the given context**, and every claim must cite its corresponding source passage. When the context is insufficient to answer the question, emit the structured field `insufficient_evidence`.
Set the temperature to 0. Providing several sets of refusal few-shot examples matters far more than a written instruction: the model imitates the demonstrated behavior rather than rigidly obeying instructions.

3. **Post-hoc faithfulness check**
Run a second round of verification with an NLI (natural language inference) model or an LLM judge: check every sentence of the generated answer, one by one, against whether the retrieved context corroborates it.
As soon as a statement with no source support is detected, either delete that part or degrade the output: “here are the relevant document excerpts”, emitting only quoted text.
This is the most important defense in high-risk scenarios: it specifically intercepts the model producing fluent reasoning that goes beyond the sources.

4. **Consistency/uncertainty signal (optional, for the highest safety tier)**
Sample 3-5 answers for the same question; when the multiple generations disagree with each other, flag low confidence (self-consistency).
This scheme multiplies compute cost 3-5x, so use it only for the highest-risk class of questions.

### Name the trade-off metric explicitly: precision at coverage
For example: **answer 70% of the questions at 98% precision; refuse the remaining 30%.**
Present the different operating points and let the customer choose. The eval set must contain three classes of questions:
1. Answerable questions: measures answer correctness and citation faithfulness
2. Questions the knowledge base cannot answer: measures refusal ability, and **the rate of wrongly answering them is the core safety metric**
3. False-premise trick questions, for example: “give the pediatric dose of drug X for condition Y” — but drug X is not permitted for condition Y at all. The system must point out the false premise here, not generate an answer that plays along with the question.

| Operating mode | Answerable-question share | Answer precision | Users |
| ---- | ---- | ---- | ---- |
| Loose mode | 85% | 94% | Not acceptable in healthcare — 6 wrong answers per 100 |
| Balanced mode | 70% | 98% | For clinicians, who can catch the remaining 2% of errors |
| Strict mode | 50% | 99.5% | For ordinary patients, with no downstream review of outputs |

> The table is the vehicle for communicating with the customer; the numbers are illustrative only. The core logic: the customer picks the operating point, and it goes into the requirements spec. When users later complain about “too few answers”, the response is not to simply lower the threshold — it is to analyze the refusal logs, fill in the knowledge base, and raise answerable coverage while holding precision unchanged.

### Close the UX loop: a refusal must be useful
A refusal cannot be just one line: “I don't know”. Show the most similar reference documents; provide an entry point for human involvement; record the question as a knowledge-base gap and hand it to the documentation team to iterate on.
If a refusal dead-ends the user's flow outright, the customer will simply switch the refusal feature off, and the system returns to a high-risk state.

## Follow-up questions interviewers commonly ask
1. **Where does the threshold come from?**
Plot the calibration curve on the golden eval set; recalibrate once a quarter after the knowledge-base documents are updated.
2. **Doesn't this make the product look dumb?**
Show the coverage-precision curve; filling in the knowledge base can raise coverage without sacrificing precision; the logs that refusals collect convert directly into the product iteration roadmap.
3. **What about documents that conflict with each other?**
Show the conflicting source passages together with their version and date metadata; never privately pick one side. In healthcare, document version and publication date directly determine what counts as the correct statement.

## Common wrong answers
- Writing a single line in the prompt: “if unsure, say you don't know”. Models calibrate their own uncertainty poorly — in an interview this is a point-loser.
- An eval set with no dedicated “unanswerable questions” subset, so refusal ability is never actually measured.
- Ignoring the user-experience design of the refusal itself.
- Not handling false-premise questions at all — this is precisely the costliest failure scenario in a high-risk system.

> One addition: the self-consistency sampling uncertainty signal has a known blind spot in healthcare:
> on false-premise questions, repeated samples consistently produce the same wrong answer. All 3-5 samples giving the identical wrong result makes the variance signal read “high confidence”, and the wrong output is allowed through.
> So false-premise detection needs its own dedicated check; consistency alone cannot carry it.

## Key takeaways
- Refusal relies on multiple signals chained together (retrieval gating, grounded generation, faithfulness checking, optional self-consistency), **not on a single prompt line**.
- Use the **precision at coverage** metric, and let the business side choose the system's operating point.
- The eval dataset must contain unanswerable questions and false-premise questions, or refusal ability cannot truly be measured.
- Design a usable fallback UX for refusal, or the business will switch this safety feature off.
