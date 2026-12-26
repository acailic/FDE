<!-- en-source: docs/09-面试题/1.LLM和AI基础/2.大语言模型生成回复时发生什么.md sha256:9bf856b08a885abbc39d582bf844e8f3db3f6004de1b45f2531c5820b68b9781 -->
# Question 01: Walk me through, in full, what actually happens when a large language model generates a response.


> One-sentence summary: generation is an **autoregressive loop** that keeps predicting a single token; engineering-wise it splits into two phases:
> Prefill: processes the prompt in parallel and builds the KV cache — sets **time-to-first-token (TTFT)**;
> Decode: emits tokens one by one — sets overall end-to-end latency.

## How to approach it
Avoid the answer that loses you the interview: “the model looks up the closest match in its training data and returns it”. There is no “lookup” action inside the model at all, and your answer should prove from first principles that this claim is wrong.
This is a calibration question: the interviewer wants to see whether you have a clear mental model of how it actually runs, not whether you can answer on vague vibes. Describe what happens between receiving the request and returning the result at the system level — don't dive straight into the math of attention heads.
A great opener: **“I'll start with the inference loop; I can go deeper into the underlying architecture if needed.”**

## Strong reference answer
A large language model is at bottom a **next-token predictor**. Your prompt is split into tokens, and the model computes a probability distribution over the entire vocabulary (roughly 50,000-200,000 tokens). The sampling strategy (temperature, top-p) picks one token from it, appends it to the end of the sequence, and the loop repeats. Generation is an autoregressive loop of predicting one token at a time.

A concrete example: with the input “the capital of France is”, the forward pass scores every token in the vocabulary. After softmax you get probabilities like the following (illustrative only): “Paris” 0.87, “the” 0.04, “is located in” 0.02, with the remaining probability split among thousands and thousands of other tokens.
At temperature 0, “Paris” is picked every time; at temperature 1 the sampling is random, so there is a small chance of picking “the” and the sentence goes off the rails. Run the loop a few hundred times and you get a whole passage.
The model does not plan the whole paragraph in advance — at each step it only picks the next plausible fragment. Your phone keyboard's predictive text runs on exactly the same mechanism, just at a different scale.

Engineering-wise, there are two key phases:
1. **Prefill**: processes the entire input prompt in parallel and builds the KV cache. Determines time-to-first-token (TTFT); its duration grows with the length of the input prompt.
2. **Decode**: generates output tokens serially, one at a time, typically 30-150 tokens per second depending on model size and the inference serving framework. Total latency is dominated by the decode phase; its duration grows with output length.
That is why an answer of 5000 tokens is slow even with a short input; streaming simply pushes each token produced by decoding to the user one at a time.

## What happens when you call the LLM API (the flow)

![Calling the LLM API: from application to attention (steps 1-6)](../../../../docs/09-面试题/1.LLM和AI基础/llm-api-call-flow-1.png)

![Calling the LLM API: from attention to streamed response (steps 6-10)](../../../../docs/09-面试题/1.LLM和AI基础/llm-api-call-flow-2.png)

1. Your application sends an API request
2. The API gateway authenticates and applies rate limits
3. **Tokenize**: text becomes token IDs; billing and the context window are counted here (1 token is about 4 characters, or 0.75 English words)
4. KV cache lookup: if there is prior context, the already-computed KV cache can be reused
5. **Embed**: token IDs are mapped to vectors — each token becomes one high-dimensional vector (hundreds to thousands of dimensions)
6. Transformer layers: multi-head attention lets tokens read one another's information; feed-forward networks store the knowledge the model has learned
7. Output layer: raw scores (logits) for every candidate token
8. Softmax: turns the scores into a probability distribution over the vocabulary
9. Sampling: temperature and top-p pick the next token
10. Return to the caller, streamed token by token, until a stop token is hit or the maximum generation length is reached

> The dashed arrow on the left represents the full latency of the decode loop: **every output token requires a complete pass through steps 6-9**; the loop runs as many times as there are output tokens, regardless of how long the input prompt is.
> - Prefill: steps 3-8, run once in parallel over the whole prompt, producing the first output token; sets TTFT
> - Decode: every additional output token requires a full pass through the Transformer; sets overall end-to-end latency

> One sentence on training: pretraining learns next-token prediction on internet-scale text; instruction tuning and RLHF then shape it into a useful conversational assistant — but **the underlying text-generation mechanism never changes**.


The dashed arrow on the left represents the whole latency picture. It fires once per output token, so the number of round trips around it equals the length of the answer; the prompt itself does not change the number of round trips. Phases 3 through 8 execute once, in parallel, for the prompt; every token after the first pays for the entire stack again, on its own.

This model also explains the behavior questions customers put to a Forward Deployed Engineer (FDE). The model does not retrieve facts from a database; it continues text in the statistically most plausible way, so fluent, confident, wrong output — hallucination — is a natural failure mode, not a program error. Whether or not the facts hold up, it finishes with absolute confidence. The model also explains why the same prompt produces different answers at temperatures above 0, and why “did the model read my whole document?” is really a question about what made it into the context window.

The two-phase split also explains the question every customer eventually asks: the bill. Look at any provider's price list and output tokens cost several times more than input tokens. That is not marketing gloss; it is the mechanism you just described. Prefill processes the entire prompt in one parallel pass, so a thousand input tokens cost roughly one run of the model. Decode pays the full forward-pass price for every single token, serially, while occupying the GPU the whole time. When a customer wants a lower LLM bill, this is why “shorten the answer” is usually worth more than “shorten the prompt” — and being able to derive that on the spot from first principles is exactly what separates an FDE from someone who just reads the price list aloud.

Training in brief: pretraining uses internet-scale text to teach the next-token objective; post-training (instruction tuning, RLHF) shapes it into a useful assistant. The generation mechanism is identical in both.


## Frequent follow-ups & model answers
1. **Why does temperature 0 still give different results for the same prompt?**
Temperature 0 just picks the highest-probability token, but server-side batching and floating-point operation order introduce tiny perturbations to the logits; you get **near-deterministic output, never 100% full reproducibility**.

2. **Is latency dominated by input tokens or output tokens?**
TTFT is determined by the input (the prefill phase); **total time is dominated by the number of output tokens**, because decoding is serial. Shortening the output buys more speed than shortening the prompt.

3. **What does the KV cache actually do?**
Without a KV cache, every newly generated token would require recomputing the entire history of inputs and outputs; step N costs N times the compute. The KV cache stores the computed Key and Value vectors for every token, so the decode phase only computes the newest token — incremental inference. The price is GPU memory: the longer the context, the higher the memory usage, and long conversations can exhaust the serving side's memory.

4. **Where should batching happen?**
The decode phase is the memory-bandwidth bottleneck. Putting multiple user requests into the same batch lets one copy of the model weights serve many requests at once — the most effective way to raise serving throughput. Raising this topic proactively lifts the interview from a basics question straight into systems-engineering depth.

## Common misconceptions table
| What people commonly say (wrong) | Where it goes wrong | Correct statement |
| --- | --- | --- |
| “The model looks up answers in its training data” | The model performs no retrieval action; the forward pass only outputs a probability distribution over the next token | “The model computes a probability distribution via a forward pass, samples from it, and generates one token at a time” |
| “Latency is determined by prompt length” | The prompt only affects time to first token; total time depends on the output, and decoding is serial | “Prefill runs in parallel; in the decode phase, every generated token requires a full forward pass” |
| “Temperature 0 makes the output fully deterministic” | Server-side batching and floating-point operation order still perturb the logits | “Temperature 0 only gets you near-determinism; nondeterministic sources remain on the serving side” |
| “Hallucination is a model bug” | The model's goal is to produce fluent, plausible continuations; fabricating fluent text is precisely the goal being achieved | “Hallucination is inherent model behavior; constrain it with retrieval augmentation and evaluation” |

## High-frequency interview traps
❌ Saying the model “looks up / searches its training data”: instant point loss, and it exposes a broken understanding of the mechanism
❌ The interviewer asks about the system-level flow and you dive straight into QKV matrix derivations: wrong level
❌ Not understanding that output tokens are generated serially: nearly every latency question traces back here, and the interviewer will probe it
❌ Claiming temperature=0 gives 100% fully deterministic output across platforms

## Key takeaways
1. The text-generation loop: predict a probability distribution over the vocabulary → sample one token → append it to the context → repeat.
2. **Prefill** sets time-to-first-token (TTFT), with compute growing with input length;
   **Decode** sets overall end-to-end latency, with compute growing with output length.
3. **Hallucination is not a bug**: the model's goal is fluent, plausible continuation, not factual correctness; hallucination is expected behavior and must be constrained with external means.
4. Bonus move: bring up the prefill/decode split yourself, then use that mechanism to explain how user billing works — it turns a basics Q&A straight into an engineering systems discussion.

---

### Supplementary background
> FDE/FDE: Field Deployment Engineer;
> TTFT: Time-to-First-Token, **time to first token**, the elapsed time from sending the request to receiving the first output token;
> KV Cache: key-value cache, the single most important optimization for Transformer inference;
> Autoregressive: the result generated at each step becomes the input to the next step;
> Token: the smallest processing unit that text is split into.



> The cleanest way to ace this round of questions: **don't wait for the interviewer to ask — bring up the distinction between the prefill and decode phases yourself**. That one move directly pre-answers half of the cost and latency follow-ups.
> If the interviewer immediately follows with “so where would you do batching?”, they are no longer testing your grasp of basic concepts; they have started assessing whether you could build the inference serving stack.
> One crucial detail of the loop mechanism: the model outputs one token at a time and feeds the freshly generated token back into its own input (autoregression). Candidates who open with only “the model predicts the next word” never make clear why latency grows with output length, or where streaming fundamentally comes from.



A hands-on follow-up interviewers love to ask: **“Why is the first token slow to generate, and the rest fast?”** If you can answer with prefill and decode here, you have shown you understand the entire cost model, not just the abstract concept.

---
## Core interview knowledge points, broken down
1. **Prefill**
The user's entire input prompt is computed in one parallel pass: all input tokens processed at once, KV cache computed.
👉 This is the root of **the slow first token**: the entire input must be processed up front, in large parallel matrix computations.

2. **Decode (autoregressive)**
Each step takes only the 1 token generated in the previous round, reuses the already-computed KV cache, and produces the next token one at a time.
👉 Every subsequent token is fast; **the longer the output, the more decode iterations and the higher the total latency** — this is also the mechanism underneath streaming.

3. **Where should batching go?**
- **Prefill is ideal for batching**: inputs from multiple user requests can be processed in parallel, with high hardware utilization.
- **Decode is hard to batch**: request output lengths vary wildly (long and short requests mixed together) — the famous “inference serving dilemma”, which requires optimization techniques like continuous batching.
> When the interviewer asks `so where would you batch?`, they are testing your real experience deploying LLM inference serving, not textbook knowledge.

4. Interview trap reminders
❌ Wrong answer: stopping at “an LLM just predicts the next word”, full stop.
✅ Complete answer: name the **prefill/decode two phases + the autoregressive loop feeding the new token back in**, and explain first-token latency, the effect of output length on latency, and where streaming comes from.
