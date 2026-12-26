<!-- en-source: docs/09-面试题/1.LLM和AI基础/1.什么是上下文窗口.md sha256:717ae8a40e96642c813ad8d8652c745ed7885c0ef7eb3c7787914a6b91816c18 -->
# What is a context window? What are its practical limitations in production?



> **In short:** the context window is the token quota shared, in a single call, by the prompt, the conversation history, the retrieved documents, the tool results, and the model's output. The core points: the advertised window size and the actually usable size are not the same; cost and latency rise as input grows, while recall of content in the middle positions degrades.

---
## Diagram: a single fixed context window (for example 128k tokens)
```
┌─────┬────────────┬──────────────────┬────┬──────────────┐
│sys  │ chat history│ retrieved context│ Q  │completion    │
│system prompt│ chat history│ retrieved context│ Q │output space │
└─────┴────────────┴──────────────────┴────┴──────────────┘
←──────────── total fixed context window ─────────────→
←──────input (prompt)───────→←──left for output──→
```
> Note: all tokens share the same quota; the more content you put in, the more of the earliest history gets truncated away.

## How to approach it
An idea that looks like good news but is actually wrong: “the new models support million-token contexts, so we can drop RAG and just stuff all the documents in.”
If you agree with that idea, you hand the customer a huge bill and lose access control and source citation along the way. Give a one-line definition first, then focus on the gap between the product's advertised numbers and the real production environment — rising cost, rising latency, decaying attention over long inputs. Closing exactly this gap is what production engineering (the FDE's job) is really about.

## Strong reference answer
**The context window** is the maximum number of tokens the model can read and process in a single call. The system prompt, the conversation history, retrieved documents, tool call results, and the model's generated output all share this quota.
Modern models have context windows of roughly 32k–200k tokens, with some advertised at 1M or more. For a sense of scale: 100k tokens is roughly a 200-page book.

**The practical limitations matter far more than the advertised numbers:**
1. **Cost rises linearly with input tokens**
Filling a 200k window means every call consumes 200k input tokens. If a chat app naively re-sends the entire history to the model on every turn, every turn gets more expensive; this is the familiar “bill explosion” problem of production engineering.

2. **Latency rises as the input gets longer**
Prefill time grows with prompt length; at 150k input tokens, waiting for the model's first output token costs several extra seconds. Very long contexts make smooth interactive UX hard to achieve.

3. **Attention quality degrades: the “Lost in the Middle” phenomenon**
The model recalls content at the beginning and end of the context best, while content placed in the middle is easily ignored.
“Needle in a haystack” benchmarks look impressive; but in real business settings, multi-fact reasoning at 100k+ tokens performs poorly. Liu et al.'s 2023 paper "Lost in the Middle" confirmed that even models specifically optimized for long context show a significant drop in recall accuracy when key content sits in the middle of the input.

> ⚠️ Key point: a context window is not persistent memory. The model is stateless between calls. "Remembering the previous conversation" is really just you sending the history to the model again. Once content falls outside the window, the model simply cannot see it. That is why approaches like conversation summarization and external memory exist.

As you keep filling the context window, three things constrain each other: cost ↑, latency ↑, recall of content ↓.

### Example: how the window quota gets allocated (128k context, document Q&A scenario)
1. Reserve 4k tokens for the model's output first (the model's answer takes up window space)
2. The system prompt and tool definitions take 2k
3. The conversation history takes 6k
4. The user's question takes 300
That leaves about 115k tokens for retrieved documents.
At 600 tokens per chunk, that fits about 190 chunks. But no retrieval algorithm can rank that many chunks effectively. Real applications only pass in the 10‑30 highest-quality document chunks, so the window never fills up anyway.
> Key point: the real bottleneck is often not the window limit but retrieval quality and the model's ability to use the information.

### Cost example: how a chat session's cost grows with each turn
> Assume each turn adds 500 tokens, with model input priced at \$3 per million tokens.

|Turn|Context re-sent|Cumulative billed input tokens|Cumulative cost|
| ---- | ---- | ---- | ---- |
|Turn 1|500|500|≈\$0.0015|
|Turn 10|5000|≈27500|≈\$0.08|
|Turn 50|25000|≈637500|≈\$1.91|

Per-turn cost grows with the **square** of the number of turns, because turn N re-sends everything from turns 1 through N‑1. A long session can cost hundreds of times more than a short conversation.
That is why prompt caching, history summarization, and truncation exist; and it is a phenomenon production engineering runs into constantly: traffic did not grow, but the LLM bill doubled.

## Follow-up questions and model answers
1. The customer asks: models now have 1M context — can we just delete RAG?
> Answer: no. A long context only relaxes the token ceiling for retrieval; it cannot replace RAG. Cost, latency, document access control, content freshness, and source citation all depend on RAG.

2. **What do you do when a conversation outgrows the context window?**
> Use a sliding window that keeps the recent conversation; summarize the older history; pin the system prompt and key facts.

3. **How do you verify the model can actually read information buried deep in the middle of long text?**
> Build your own eval set from business documents, place key facts at different positions, and test recall accuracy per position; do not rely on public benchmarks alone.

### The four common misconceptions and what to do instead
|The tempting idea|What is wrong with it|The right way to think about it|
| ---- | ---- | ---- |
|“With 1M context we don't need RAG”|Stuffing everything in brings extreme cost and latency, and you lose access control and source citation|A long context relaxes the retrieval quota, but keep the RAG architecture|
|“The advertised size is the usable size”|Lost in the middle, and output also consumes the token quota|The advertised value is a ceiling; reserve space for output, and the real working budget is smaller|
|“The model remembers the conversation”|The model is stateless; every turn re-sends the entire history, so cost grows quadratically|Sliding window + history summarization, with key information pinned|
|“Stuffing in more chunks improves results”|Beyond 10‑30 chunks, retrieval ranking and the model's comprehension hit a bottleneck|Curate high-quality chunks, put important content at the beginning or end, and run per-position recall evals|

## Common mistakes
1. Reciting only the definition; the production pitfalls are what actually separates candidates in this interview
2. Confusing the **context window** with training data or persistent session memory
3. Forgetting that the model's output also consumes the context quota; if the prompt fills the window, the model has no room left to write an answer
4. Memorizing context numbers without knowing their cost and latency implications (a frequent follow-up from OpenAI and Anthropic interviewers)

## Putting it into production
When reviewing a design, allocate the token quota in this order:
1. **Reserve output tokens first**
2. Allocate the system prompt and tool definitions
3. Allocate the conversation history and the user's question
4. Give whatever is left to the retrieved document chunks

Keep retrieved chunks to 10‑30, and put important documents at the beginning or the end.
Do not estimate only the first turn's cost; project what the session will cost by turn 50. Wire in prompt caching and history summarization before go-live, not as a patch after the bill explodes.
Build evals on your own business documents and test how well information is recalled at different positions; do not take public “needle in a haystack” benchmark reports on faith.

## Key takeaways
1. The context window is a shared token quota: prompt, history, tool calls, and model output all compete for it.
2. The advertised context is a ceiling, not the actually usable quota; **lost in the middle** happens, and content placed in the middle is recalled worse.
3. A very large context can relax the token quota for retrieval, but it **cannot replace RAG**; you still have to consider cost, access control, content freshness, and source citation.

---

### Diagram (redrawn)
```
┌──────────────────────────────────────────────────────┐
│  Single fixed context window (example: 128k tokens)  │
│┌────┬────────────┬────────────────┬──┬────────────┐ │
││sys │chat history│retrieved docs  │Q │output space│ │
│└────┴────────────┴────────────────┴──┴────────────┘ │
│←────────────total window────────────────→            │
│←──────input (prompt)─────→←──output──→               │
│All tokens share one quota; the more input,           │
│the more of the earliest history gets truncated away. │
└──────────────────────────────────────────────────────┘
```


You are almost guaranteed to get this follow-up question: “now that the context window has reached one million tokens, can we drop RAG?”. The question is both a technical test and a test of your business thinking: the interviewer wants you to start from **per-query cost** and **access control**, and only then talk architecture.

If all you say is “needle in a haystack (large-context retrieval) looks good”, without immediately distinguishing the “needle in a haystack scenario” from the “multi-fact reasoning in a single window scenario”, your answer sounds informed but is actually a failing one.

On “a large context is not real memory”, spell out the concrete business consequences: because every turn re-sends the entire history to the model, a long conversation does not just cost more — it also gets slower and the answers get worse at the same time. Prefill compute keeps climbing, the “lost in the middle” effect makes the model forget early conversation, and costs keep rising; all of these problems stem from the same source, the ever-growing prompt.

So “why does the bot both forget what I said earlier and get slower to respond” has a single root cause, not two separate problems.
