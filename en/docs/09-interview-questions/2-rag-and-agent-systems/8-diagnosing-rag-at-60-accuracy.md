<!-- en-source: docs/09-面试题/2.RAG和Agent系统/8.诊断准确率只有60的rag.md sha256:948e52d80e6bcb477831faa397b85de2de2315579825d2d61173ccc1e505c2df -->
# A customer's RAG pilot answers only 60% of questions correctly. Diagnose the root cause
This has been a classic FDE design interview question for the past two years. There is a scoring trap in the first 60 seconds: most candidates rush into fixes and lose the point. Below is the diagnostic tree that wins this question.

---

## A customer's RAG pilot answers only 60% of questions correctly. Diagnose the root cause


> **Key takeaways: resist the urge to jump straight to fixes. Build an eval dataset from the failed requests, classify every failure along the question tree (answer not in the knowledge base, retrieval miss, retrieved but not used by the model, wrong answer, mislabeled), count each category's share, and priorities become quantifiable.**

### How to approach it
The trap in this question: throwing out solutions before measuring anything (“try a reranker! tune the chunking!”). The first sentence the interviewer wants to hear is: **“before I touch any component, I'll build an eval set from the failed traffic and find out where the 60% is actually being lost.”**
Tuning without diagnosing is why many RAG pilots fail: the problem was in data ingestion, but the team churned the retrieval module for two weeks and burned customer trust.

### Strong reference answer
**Step 1: collect the failure cases**
Pull the pilot system logs: user queries, the retrieved chunks, the model's answers. Label 50-100 samples with the correct answer and where that answer lives. If the system has no logs, that is your first finding: instrument it before anything else.

**Step 2: classify every failure along the question tree — each branch implies a completely different fix**


```mermaid
flowchart TD
    A[Wrong answer] --> B{Does the answer exist in the knowledge base corpus?}
    
    B -- No --> C[Ingestion fixes:<br/>connectors, document parsing, data sync]
    B -- Yes --> D{Does it appear in the Top-K retrieval results?}
    
    D -- No --> E[Retrieval fixes:<br/>hybrid retrieval, reranking, chunking]
    D -- Yes --> F{Did the model use the retrieved content?}
    
    F -- No --> G[Generation fixes:<br/>grounding prompt, context ordering]
    F -- Yes --> H{Is the ground-truth label correct?}
    
    H -- No --> I[Handling mislabeled cases:<br/>align correct answers with domain experts]
    H -- Yes --> J[Add refusal logic<br/>set a confidence score threshold]
```



(flowchart logic)
Wrong answer output
↓
Does the correct answer exist in the knowledge base?
├─No → Ingestion fixes: connectors, document parsing, data sync
└─Yes → Does it appear in the Top-k retrieval results?
  ├─No → Retrieval fixes: hybrid retrieval, reranking, chunking strategy
  └─Yes → Did the LLM use that chunk?
    ├─No → Generation fixes: grounding prompt, context ordering
    └─Yes → Is the label correct?
      ├─No → Mislabeled: align correct answers with the domain experts
      └─Yes → Add refusal logic and a retrieval score threshold

#### The five failure categories
1. **The answer is not in the knowledge base at all: a coverage / ingestion problem**
Missing connectors, PDF parsing failures, sync lag. Fix: audit the ingestion pipeline. (Very common — 10-20% of so-called “the model is dumb” complaints.)

2. **The answer is in the knowledge base but retrieval misses it (not in the top-k): a retrieval recall problem**
Vocabulary mismatch, bad chunk boundaries, a wrong top-k, missing BM25 in the hybrid mix. Pick the fix by the root cause of the miss: hybrid retrieval, a reranker, chunking improvements, query rewriting.

3. **Retrieved, but the model ignores or distorts the information: a generation / faithfulness problem**
The prompt doesn't force grounding in retrieved content, the context is too long (lost in the middle), or the retrieved passages conflict. Fix: rewrite the prompt, rework context assembly, reorder passages.

4. **It answers when it should not: missing refusal logic**
Fix: add grounding constraints to the prompt, add an “I don't know” refusal branch, set a retrieval score threshold.

5. **The output looks “wrong” but is actually right: an expectation mismatch**
The labeler's or the customer's own premise is mistaken. Fix: align on correct answers and grading criteria with the customer.

**Step 3: quantify each category's share**
Example: of 80 failure cases, 15% are knowledge-base coverage problems, 50% retrieval problems, 25% generation problems, 10% labeling errors.
Now priorities compute directly from numbers: retrieval is the biggest bucket, so hybrid retrieval + reranking goes first; and the data also tells you the theoretical accuracy ceiling even if the retrieval module were perfect.

The measured shares also feed straight into the customer report: every failure category converts into how many accuracy points it could add. Failures are 40% of traffic and 50% of them are retrieval problems → up to `0.5 × 40 = 20` percentage points of accuracy available; 15% ingestion problems map to 6 points; 25% generation problems to 10 points; labeling errors 4%.
Now you can tell the customer: **“even if retrieval becomes perfect, accuracy improves at most from 60% to 80%; this week's iteration takes on retrieval first while a data-ingestion audit runs in parallel, putting the overall theoretical ceiling at 86%.”**
That is a fundamentally different statement from “let's try a reranker and see”.
The concept of the “ceiling” matters: it manages customer expectations honestly (a reranker will not capture all 20 points), and once both sides have confirmed the success metrics up front, next week's iteration is judged by objective numbers instead of vibes.

**Step 4: fix, rerun the eval set, iterate**
Every change is rescored on the same eval set, so the customer watches the numbers move (60%→74%→85%); the set then doubles as the regression gate.

One more point worth making: 60% accuracy with no evaluation harness is fundamentally a process problem. The final deliverable is not just a tuned pipeline but a measure-and-iterate loop the customer can keep running.

### Follow-up questions interviewers ask
- “Suppose 70% of the failures come from the retrieval module — what next?” (subdivide further: vocabulary mismatch / chunking / ranking, and pick the technique to match)
- “Who labels the correct answers?” (the customer's domain experts; disagreement between experts is itself an important issue)
- “The customer wants it fixed this week.” (work the highest-share failure category first, based on the eval set)

### Common mistakes
No classification — listing a buffet of fixes is the single most common way to fail this question.
Never sorting the failures into categories; never checking how “correct” is defined or who produced the 60% figure; ignoring the refusal scenario — within that 40% of errors, some portion should honestly be answered with “I don't know” instead of a fabricated answer.

### Key takeaways
- **Measure first, fix second. Step one is an eval set built from real failed traffic, not bolting on a reranker.**
- Use “was the correct chunk retrieved?” to separate retrieval problems from generation problems, so you don't burn days tuning the wrong module.
- Quantify each category's share so priorities come from arithmetic, and give the customer visible numbers every iteration.

---

## Editor's note
The scoring trap in this question: the interviewer wants to see you **measure before you fix**. Even when a reranker really is the final solution, blurting it out in minute one loses the point directly. The highest-leverage diagnostic move is checking whether the correct chunk was retrieved at all — that single step separates a retrieval fault from a generation fault and saves you from wasting time on the wrong module.

### Comments

> One more trap inside the “mislabeled” category worth watching: the customer's own domain experts disagree with each other, and the 60% was computed against just one of them. Before changing anything, sample and measure inter-annotator agreement. If two experts agree only 80% of the time, your system's theoretical ceiling cannot be 100% — chasing the last 20 points is chasing label noise.”
