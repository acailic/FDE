<!-- en-source: docs/09-面试题/1.LLM和AI基础/20.降低延迟和成本方法.md sha256:531a3c332993bb63ab2b050e79e85a4d5a5fe715d4db21cb103c23b169957b19 -->
# A customer says your LLM application is too slow. Give 5 ways to reduce latency and the trade-offs of each

Time to first token (TTFT) and tokens generated per second, the output-length lever everyone forgets, and why streaming is the optimization that does not change actual latency at all yet delivers the biggest perceived-speed gain — plus the complete five-technique answer with real numbers.


> Question 20: A customer says your LLM application is too slow. Give 5 ways to reduce latency and the trade-offs of each.
> Quick summary: split latency into **time to first token (TTFT — the prefill stage, driven by input length)** and **the decoding stage (output tokens ÷ tokens per second)**, first identify which part dominates the total time, then pick the matching optimization: trim output length, route calls to smaller models, trim and cache the input, stream output to improve perceived speed, and parallelize.

## How to approach it
Start by decomposing latency into two major components: **time to first token, TTFT (determined by input length and queueing)**, and **generation/decoding time (the number of output tokens, affected by the token generation rate per second)**. First identify which part is actually dragging down the overall speed. This is exactly the dividing line between a casual prompt hobbyist and a professional engineer.

```mermaid
flowchart LR
    subgraph DIAGRAM["Flowchart"]
        A[Request] --> B[Network transfer + queueing]
        B --> C["Prefill / time to first token (TTFT)<br/>grows with the number of input tokens"]
        
        note3["Technique 3: trim + cache the input"] -.-> C
        note4["Technique 4: stream output, return the first token early"] -.-> C

        C --> D["Decoding stage<br/>output tokens ÷ token generation rate per second"]
        note2["Technique 2: smaller model = faster decoding"] -.-> D
        
        note4 -.-> E[Complete response]
        D --> E
    end
```


A baseline example: 10 seconds total, of which TTFT takes 4 seconds and decoding takes 6 seconds.

![Latency comparison](../../../../docs/09-面试题/1.LLM和AI基础/yanchiduibi.png)

### The five optimization techniques
1. **Reduce the number of output tokens generated**
Decoding runs serially, so output length is often the dominant source of total latency. A set of real numbers: at a generation rate of 60 tokens per second, decoding an 800-token answer takes 13.3 seconds. Even if you double the model's speed, without controlling output length the time only drops to 6.7 seconds; but cap the output at 200 tokens and it drops straight to 3.3 seconds.
How to implement it: ask the model in the prompt to answer concisely, set the `max_tokens` parameter, remove templated filler (such as “Sure! Here is …”); on the UI side, have the model emit structured JSON directly instead of large blocks of natural-language text.
**Trade-off: you sacrifice answer completeness, and some business scenarios need long-form output. It is the cheapest optimization and the one most easily overlooked.**

2. **Reach for a smaller, faster model when the task allows**
Small, lightweight models can decode several times faster and also cost less per call. Route by task difficulty: classification, information extraction, and simple tasks do not need to hit the flagship large model — only complex reasoning tasks go to it.
**Trade-off: answer quality degrades on complex reasoning. You need an eval set to verify that the smaller model meets your business bar — public benchmarks alone are not enough.**

3. **Trim the input + prompt caching**
Slimming down bloated system prompts, compressing conversation history, and reranking at retrieval time so only a few high-quality chunks come back — all of these cut prefill computation and shorten TTFT.
Prompt caching: put the immutable prefix (system prompt, examples, output schema) at the beginning of the prompt, and the provider can reuse the KV cache already computed for it. With a long, fixed prefix, TTFT can shrink 2-4x, and input token cost drops as well.
**Trade-off: prompts must strictly follow the ordering convention — dynamic, changing content has to go at the end of the prompt.**

4. **Streaming**
⚠️ Streaming **does not reduce actual total latency** — it only changes perceived latency. When users see the first output token in roughly 500ms, they feel the system is responsive, even if the complete reply still takes 8 seconds. Compared with watching a loading spinner, users tolerate a far longer total wait when output streams.
**Trade-off: extra front-end UI work is required; post-hoc validation logic gets harder — content already shown to users cannot be retracted. Common practice: stream plain text, but locally cache structured content and anything requiring safety validation and process it only once generation completes. You also have to handle mid-stream failures.**

> Addendum: streaming carries a quality cost — once a token is shown to the user, it cannot be retracted and validated. The common practice is to stream user-facing plain text but cache structured content and anything subject to safety-policy validation. Streaming and strict output validation conflict with each other; tell the customer up front that a single response cannot max out both at once.

5. **Parallelization and precomputation**
Run independent steps in parallel — for example, query the vector store and run text classification at the same time instead of chaining them serially; kick off retrieval while the user is still typing; precompute and cache full answers for high-frequency repeated queries; use a semantic cache to intercept duplicate questions.
**Trade-off: system complexity rises. Semantic caches also risk false hits — similar but not identical questions can get the wrong cached answer — so the similarity threshold must be set carefully.**

#### Extra optional optimizations (add these if the interviewer follows up)
- Reserve dedicated compute / pre-provision throughput to fix P99 latency caused by queueing (the rush-hour queue problem);
- Speculative decoding for self-hosted deployments.

## Follow-up questions from the interviewer
- “p50 latency is fine but p99 is terrible”: most likely queueing, rate limiting, or retry storms — not a problem with the prompt or the model itself. Look at provider rate limits, retry cascades, reserved compute, and timeouts with fallback/degradation strategies.
- Common pitfall: listing five techniques without breaking down TTFT and decoding time — that is blind optimization.
- Frequent error: describing streaming as reducing real latency. Streaming optimizes user perception; it does not shorten the time to the complete reply.
- Most easily forgotten: the number of output tokens is itself the most important lever.

# Common misconceptions
- Holding all five categories of optimization but never decomposing **time to first token (TTFT) / decoding**: blind optimization.
- Ignoring output length, the optimization with the highest return on effort.
- Describing streaming as reducing real latency rather than improving subjective user perception — a precision point interviewers pay attention to.
- Not comparing metrics before and after optimization; saying “I would try approach X” without profiling is just a guess.

# Key takeaways
- **Profile first**: separate TTFT (the prefill stage) from the decoding stage, and choose the optimization based on which part dominates the time.
- Output length is the highest-ROI optimization and the one candidates most often forget; decoding runs serially.
- Streaming changes **subjective user perception**, not the actual wall-clock time; make this point explicitly.
- Any model swap made for speed must be validated against a benchmark eval set before go-live.


---
> Streaming carries a hidden quality cost: once a token is displayed in the UI, it cannot be retracted for validation. The common implementation pattern: stream plain text meant for users to read, cache structured content and safety-sensitive content. Streaming and strict output validation conflict with each other — tell the customer that a single response cannot do both to the max.
