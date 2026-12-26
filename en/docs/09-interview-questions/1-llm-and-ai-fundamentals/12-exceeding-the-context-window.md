<!-- en-source: docs/09-面试题/1.LLM和AI基础/12.超出上下文窗口.md sha256:2274cf9fd5e6b4f20b1003cccc959c06eaacaa195a8be0abd19ce37a46e6b26e -->
# Your prompt plus the retrieved documents exceed the context window. What options do you have, and what are the trade-offs of each?
Truncate outright? Summarize? Rerank? Map-Reduce? This is a production problem every RAG deployment runs into. This note lays out the options interviewers expect you to weigh against one another, plus the diagnostic questions to ask first.


## Question 12
**Your prompt plus the retrieved documents exceed the context window. What options do you have, and what are the trade-offs of each?**


> TL;DR (in one sentence): Do not reach for a bigger-context-window model as a reflex. First determine whether the overflow is systemic or a one-off, then step up from low-cost fixes to more invasive ones. Lead with “retrieve less but better” (a reranker keeping only the top 5-10 chunks): context overflow is usually a symptom of poor retrieval, and improving relevance often solves it for free.

---

## How to approach it
Start with diagnosis: is this a one-off (one oversized document) or systemic (every query returns too much)? And is it 10% over, or 10x over? The fixes differ accordingly.

Then present the options **from low cost to high intrusion**, and say what each one sacrifices.

### Complete flowchart
```mermaid
flowchart TD
    A["Type of overflow?"] -->B["Systemic, mild overflow"]
    A -->C["Systemic, still overflowing heavily"]
    A -->D["One-off, needs the full corpus"]

    B -->B1["Rerank, keep only the top 5-10 chunks"]
    C -->C1["Fixed token budget trimming + chunk compression"]
    D -->D1["Map-Reduce / agentic retrieval"]

    B1 -->E["Evaluate: is answer quality good enough?"]
    C1 -->E

    E -->|Yes| F["Adjust the configuration, done"]
    E -->|No, broader coverage needed| G["Larger-context-window model, with cost modeling"]
```

---

## Available options, ranked by recommended priority
### 1. Retrieve less, but better
Context overflow usually signals poor retrieval: top-k set too high, or chunks cut too large — compensating for weak relevance by piling on volume.

Add a reranker (a cross-encoder that re-scores the top 50 candidates) and pass only the 5-10 most relevant chunks. This often fixes the overflow and improves answer quality at the same time.
Why: irrelevant context distracts the model — the “lost in the middle” effect. **A little highly relevant content beats a lot of noisy content.**
Cost: one extra model call, roughly 50-200 ms.

### 2. Set a fixed token budget and trim
Audit the prompt itself: bloated system prompts, full conversation history, redundant few-shot examples. Summarize the history, cut the examples. Many teams find that 30%-50% of their context is boilerplate with no real value. A single 1-hour cleanup pass completes the optimization.

|Component|Tokens before|Tokens after|What changed|
| ---- | ---- | ---- | ---- |
|System prompt|2400|1500|Cut template boilerplate that duplicates the model's default prompt|
|Few-shot examples|1800|600|There were 3 examples; keeping 1 is enough to show the output format|
|Conversation history|6000|800|Keep a rolling summary; preserve only the last two turns in full|
|User question|300|300|Unchanged|
|Retrieved chunks|6400 (8 chunks)|4000 (5 chunks)|Use a reranker and lower top-k (option 1)|
|**Total**|**16900**|**7200**|57% smaller overall, and answer quality usually improves|

> The point to make about this table in an interview: this is not a reluctant compromise. The stale history, redundant examples, and noisy chunks you cut were all competing for the model's attention.

### 3. Compress the retrieved content
- Extractive compression: keep only the sentences relevant to the query
- Have an LLM summarize each chunk

Trade-off: one extra model call; compression can drop exact details the answer needs. Risky for high-precision workloads like contracts; suits tasks that only need the gist.

### 4. Map-Reduce / hierarchical processing
When the task must read the entire corpus (say, “summarize all 400 customer calls”), split the documents into batches, process batch by batch, then merge the partial results at the end.

Trade-off: N+1 model calls, so cost and latency rise; reasoning across batches degrades, and facts that connect shards are easily lost.

### 5. Multi-turn / agentic retrieval
Let the model read a catalog, call search tools, and pull document passages on demand instead of stuffing every document into the prompt at once. Works very well for oversized documents.
Trade-off: more latency, and the agentic logic gets more complex.

### 6. Move to a larger-context-window model
Switch to a 200k-1M context model and the error disappears outright. But rising token volume pushes cost up, latency increases too, and the model's ability to recall information degrades over very long contexts.
It is a legitimate option, but it needs cost modeling — not an unexamined default.

> **The default move NOT to make: silent truncation**
Cutting text off at the token limit drops the tail — often the most recently retrieved content, or even the user's question. The model then produces confident-looking answers from mutilated context.
If you truly must truncate, **drop content by relevance ranking, never by position, and log the event**.

> What a senior engineer does: run the eval set before changing the approach.
If the top-5 chunks already sustain answer quality, a configuration change is all it takes. If the task needs broader coverage, choose Map-Reduce or a long-context model, and make the business side aware of the cost difference.

---

## Follow-up questions interviewers ask next
1. **Long term, how do you choose between long-context models and RAG?**
Weigh corpus size, permissions, cited sources, information freshness, and per-query cost. Long context lowers the demands on retrieval but cannot replace RAG.

2. **Compression dropped a critical clause and the answer came out wrong — what then?**
Run factual-consistency evaluations; in high-stakes settings prefer extractive compression over generative summarization; verify citations and throw an exception the moment a check fails.

3. **How should conversation history be handled?**
Sliding window plus a rolling summary; always keep the system prompt and key entities pinned.

## Common mistakes
- Opening with “just use a bigger model.” It works, but treating it as the only answer says you have no cost awareness.
- Not distinguishing systemic overflow from a one-off case before prescribing fixes.
- Not realizing that more context can make answers worse. Understanding that noise degrades output quality is an interview bonus point.
- Silently truncating and calling it a solution.

## Key takeaways
1. Context overflow is often poor retrieval in disguise. Pair a reranker with a lower top-k and you often fix the error and improve quality at once.
2. Order the fixes from “low cost → high intrusion” and be clear about what each one sacrifices. A larger-context model is a cost trade-off, not the first reaction.
3. Never truncate by position; if truncation is unavoidable, drop by relevance and log it.


On Map-Reduce specifically: the flaw named above is **cross-chunk reasoning breaking down**, but there is a less obvious sibling problem: **the reduce step itself can overflow the context window**.

Example: the task “summarize 400 call recordings” produces 400 partial summaries. Together, those summaries can also exceed the context window, forcing you to build a **multi-level reduce tree** — and every level loses fidelity.

Clarify the task type early: is it genuinely an associative, aggregatable task (counting, extracting frequent themes), or does it require global reasoning? Only the former completes reliably and well in Map-Reduce form.

---
### Terminology notes
1. cross-chunk reasoning: reasoning across chunks — information in different shards must be connected to derive conclusions
2. reduce step: the reduction step — the stage in Map-Reduce where shard results are merged together
3. multi-level reduce tree: a multi-level reduction tree — iterative merging, like a merge tree; each round combines multiple summaries again, converging level by level
4. loses fidelity: losing fidelity — information detail is lost and drift creeps in
5. associative: an associative / aggregatable task — the result can be computed per shard and then merged, e.g. counting or tallying frequent topics; no cross-shard reasoning needed
6. global reasoning: global reasoning — the conclusion requires reading all the material and comparing information across shards
