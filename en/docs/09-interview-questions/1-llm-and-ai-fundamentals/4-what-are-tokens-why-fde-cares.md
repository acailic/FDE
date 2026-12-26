<!-- en-source: docs/09-面试题/1.LLM和AI基础/4.token是什么FDE为何关注分词.md sha256:b040f8581d354d0a4c3bd43ec0409703eaec866092ec5f9d007804e34ed33d55 -->
# What are tokens? Why does an FDE need to care about tokenization?


**One-sentence summary:** A token is a subword piece (the smallest unit the model reads and bills). In English, 1 token is roughly 4 characters or 0.75 words. An FDE needs to care about the downstream effects: cost, latency, context quota, and arithmetic/spelling errors.

## How to answer
A junior answer is “a token is basically a word”. That is not entirely wrong, but it skews billing estimates by about a third, and cost planning will undercount the request side. Define it in one sentence, then go straight to the consequences: billing, latency, context quota, and the model's typical failure modes. Interviewers at AI labs ask this to see whether you can connect a basic concept to the business questions customers actually raise.

## Strong reference answer
A token is the unit the model reads and generates: a subword piece cut out by the tokenizer (usually byte pair encoding, BPE). Common words are a single token (for example `the`); rare words get split into several pieces (for example `tokenization` splits into 2-3 tokens). The English rule of thumb: 1 token ≈ 4 characters ≈ 0.75 words, so 1000 tokens is roughly 750 English words.

A splitting example makes it concrete. A BPE-style tokenizer roughly does this to a sentence (split boundaries differ per model — illustrative of the mechanism, not a fixed standard):

> "Unbelievably, the API returned NULL for user_4821."
> Split: Un|believ|ably|,| the| API| returned| N|ULL| for| user|_|48|21|.

Everything the model “sees” is this stream of pieces. High-frequency words stay whole, rare words get chopped up; punctuation and spaces bind to neighboring characters; the ID at the end gets split into scattered fragments. Every consequence below follows from this mechanism.

### Diagram: from your text to the bill

![From your text to the bill](../../../../docs/09-面试题/1.LLM和AI基础/from-texttobill.png)


1. Your text
A prompt, a document, or code
↓
2. The tokenizer splits the text
Common words stay whole, rare words get chopped up
> English is roughly 1 token per 4 characters / 0.75 words; code and non-Latin scripts cost many more tokens for the same meaning
↓
3. Token IDs
Integers, never the raw letters
> The model does not see letters. That is why estimating by word letter count is unreliable, and why arithmetic on numbers breaks easily — the fix is tool calling
↓
[Billing-related parts]
4. Counts against the context quota
The context limit is measured in tokens
↓
5. Billed as input
The input unit price is lower
> Example: a support assistant with 50k requests a day: 50000 × 2000 input tokens at \$3 per million → \$300 a day
↓
6. The model generates output
Each forward pass produces 1 token
↓
7. Billed as output
The output unit price is several times the input price
> Example: 50000 requests × 300 output tokens at \$15 per million = \$225 a day
> Output is priced 5x input, but output token volume is smaller, so the two totals are of similar magnitude (prices are illustrative)

Follow the flow and the billing logic becomes clear: the same token is counted twice — once against the context window limit, once as billed input; every token the model generates afterward is billed a third time, at several times the input price.

## The four dimensions an FDE needs to watch:
1. **Cost**: APIs bill by token, with separate pricing for input and output (output is usually 3-5x input). If a customer's RAG application stuffs 20,000 tokens of retrieved context into every call, at an input price of \$3 per million tokens, a single request costs \$0.06 on context alone; at 100,000 requests a day, context alone costs \$6,000 a day. Being able to run this kind of cost math on the spot is what separates a demo engineer from an FDE.

2. **Latency**: the number of input tokens drives time to first token; output tokens are generated one at a time, so the longer the answer, the slower the response. “Trim the answer” is a legitimate latency optimization.

3. **Context quota**: the context window is measured in tokens, not pages. A 100-page contract is roughly 50,000 tokens; whether it fits is a question for token counting.

4. **Token bloat for non-English text and code**: tokenizers are trained mostly on English; Japanese, Hindi, or niche code formats can cost 2-4x the tokens for the same meaning. When a customer asks “why does the same application cost twice as much deployed in German?”, the root cause is tokenization. Everyday overhead is 2-4x, and the extremes are wider. Petrov et al., 2023, “Language Model Tokenizers Introduce Unfairness Between Languages”: tokenizing identical text across languages, worst-case token length differs by up to 15x; even deliberately multilingual-optimized tokenizers still show the gap.

Tokenization also explains the model's famous failure modes: arithmetic and string reversal are error-prone because the number `12345` may be split arbitrarily into `["123","45"]`, and the model does not treat the digits as one unit. Counting the letters in a word like `strawberry` fails for the same reason. The right production answer is usually tool calling (a calculator, code execution), not prompt tuning.

|Text type|Approximate token count|What it means for you|
| ---- | ---- | ---- |
|Common English word|1 token|Baseline awareness|
|100 words of English prose|About 130 tokens|Rule of thumb: word count × 1.3|
|UUID or hash string|15-25 tokens|ID strings are token-expensive, and users paste them all the time|
|Code with symbols and indentation|Far above plain prose|Code prompts cost more than they look|
|Non-English, especially non-Latin scripts|2-4x the tokens for the same meaning|A real cost and fairness issue for global deployments|
|Numbers|Unpredictable splits|One reason arithmetic is unreliable|

The last two rows are what an FDE watches. For customers in non-English markets, the same semantic content costs several times more; the difference shows up in bills and context quota limits, not in general benchmarks.

### Follow-up questions the interviewer will ask
- **How would you estimate a business scenario's monthly token bill?**
Daily requests × (average input tokens + average output tokens) × unit price. Frontier models run roughly \$1-15 per million tokens. Worked example on the spot: a support assistant with 50k requests a day, 2000 input tokens (system prompt + retrieved context), 300 output tokens; illustrative prices \$3/M input, \$15/M output. Input cost: 50000 × 2000 × \$3/1000000 = \$300/day. Output cost: 50000 × 300 × \$15/1000000 = \$225/day. About \$525/day, roughly \$16,000 a month. Also point out that although output is priced 5x input, output tokens are fewer, so the two totals are of similar magnitude. That observation proves you understand the billing structure, not just multiplication.

- **Why does the same prompt cost differently across providers?**
Different tokenizers (token counts differ by roughly 10-30%) plus different pricing; compare on **total cost to complete the task**, not on per-million-token price alone.

- **How do you count tokens before sending a request?**
Use the provider's official tokenizer library (for example `tiktoken`) or a token-count endpoint; in budget-sensitive situations, never estimate from character counts.

## The four on-the-spot instincts this question tests
|What people typically say|Why it is wrong|The right answer|
| ---- | ---- | ---- |
|“A token is a word”|Rare words get split, IDs and punctuation get chopped; counts can be off from word count by a third or more|“A token is a subword piece; in English it averages about 0.75 words”|
|“Trim the prompt to cut costs”|Output tokens cost several times input and are generated one at a time|“Trim the answer first; the output side is the bigger cost and the latency bottleneck”|
|“The same application costs the same in every market”|Non-English text yields more tokens for the same meaning|“Budget per region and count with a real tokenizer”|
|“Have the model count letters and do addition”|The model does not treat characters/digits as single units; `12345` may be split into `123` and `45`|“Hand it to tools: a calculator or code execution”|

### Common misconceptions
1. Saying only “a token is a word”, missing the crucial subword qualifier. On its own the statement is not terrible, but it cascades into wrong cost estimates.
2. Giving an answer with no numbers in it. This question tests fluency: saying “tokens cost money” without a rough unit price or the 4-character rule of thumb reads as inexperience.
3. Blaming arithmetic errors on “the model being dumb”, without understanding that the root cause is tokenization plus autoregressive prediction, and without knowing that tool calling is the fix.
4. Forgetting that output tokens are priced above input. That blind spot inverts many optimization decisions.

# Key takeaways
- 1 token is roughly 4 English characters or 0.75 English words; in budget-related situations always count precisely with a tool like `tiktoken`.
- Output tokens cost several times input, so the optimization order is: trim the model's output first, then the prompt.
- Non-English text and code inflate token counts 2-4x; that is the root cause behind the customer asking “why is this region more expensive?”.
- When a customer asks why one market costs more, do not guess — demonstrate with a tokenizer: split identical content in both languages in front of the customer.

---
Terminology notes (kept consistent throughout)
- token
- tokenization
- tokenizer
- FDE: Forward Deployed Engineer
- RAG: retrieval-augmented generation
- BPE: byte pair encoding
- tiktoken: OpenAI's open-source token-counting library, name kept untranslated

**Editor's note**

A very common live follow-up in interviews is “estimate this customer's monthly bill”, with the interviewer throwing out a pile of numbers on the spot. What this tests is whether you can talk through the estimate while doing the arithmetic — [requests × (input tokens + output tokens) × unit price] — instead of freezing.

Plenty of strong candidates still stumble here: they forget that output tokens cost several times input, which points the optimization in exactly the wrong direction — trim the generated answer, not the prompt.

The core point the interviewer wants to hear: the token is both the billing unit and the unit that measures the context window, and **a token is not a word**. If you can tie that to real business decisions (cost estimates, prompt cost budgets), that is enough to prove you have shipped to production rather than only read about it.
