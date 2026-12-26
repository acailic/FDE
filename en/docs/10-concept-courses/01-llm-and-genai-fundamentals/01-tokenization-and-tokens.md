<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/01-Tokenization与Token.md sha256:933a8bcbc7e99c9978148011319dcbf9da0d57f1f29a0c94e881af53d46b0ed7 -->
# Tokenization and tokens

One-sentence intuition: the model doesn't read "characters" — it reads pre-cut billing units, tokens; how the text is cut decides cost, latency, truncation points, and multilingual fairness.

## Intuition

**Tokenization** maps raw text to a sequence of discrete IDs in the model's vocabulary. Modern LLMs mostly use subword algorithms such as **BPE (Byte Pair Encoding)**, **WordPiece**, or **Unigram**: frequent words are often one whole-word token, while rare words get split into multiple subwords or even byte-level pieces.

Key facts:

| Concept | Meaning | Why FDEs care |
|---------|---------|---------------|
| Token | the atomic unit of model input/output | the API bills and rate-limits by token |
| Vocabulary | the set of legal tokens | out-of-vocabulary behavior, special-symbol behavior |
| Tokenizer | a two-way mapping between text and token IDs | the same passage has different token counts on different models |
| Special tokens | `<bos>`, `<eos>`, `[INST]`, etc. | chat templates, stop conditions |

"One Chinese character ≈ 1–2 tokens, one English word ≈ 1–1.3 tokens" is only a rule-of-thumb range — **you must measure it with the target model's tokenizer**. Code, JSON, indented whitespace, emoji, and rare proper nouns are usually more "expensive".

```mermaid
flowchart LR
  A[raw text] --> B[Tokenizer.encode]
  B --> C[token ID sequence]
  C --> D[embedding lookup]
  D --> E[Transformer compute]
  E --> F[logits → sample the next token]
  F --> G[Tokenizer.decode]
  G --> H[readable text]
```

The difference from "characters" and "words": tokenization is **data-driven compression**, not linguistic word boundaries. The same meaning can differ 20%–100%+ in length across tokenizers, which cascades into context-window usage, RAG chunking strategy, and "how many few-shot examples still fit".

## Worked example (numbers/scenarios)

**Scenario A: the same mixed Chinese-English prompt**

Suppose the business prompt is about 800 Chinese characters + 200 English words + a 40-line JSON schema.

| Piece | Rough token estimate (illustrative) | Notes |
|-------|-------------------------------------|-------|
| 800-character explanation | 800–1600 | depends on how common the words are |
| 200 English words | 200–280 | technical terms may cost more |
| 40 lines of indented JSON | often 1.5–3× more expensive than it "looks" | whitespace, quotes, repeated key names |
| Rough total | about 1.5k–3k+ | calibrate with `tiktoken` / the vendor's tokenizer |

If the context window is 8k and the system prompt + tool schemas + retrieved chunks take another 4k, the budget left for conversation history may be only 1–2k — **the problem is not "enough characters", it is not enough token budget**.

**Scenario B: billing skew**

The customer estimates cost by "character count"; you quote by token. If the actual tokenizer inflates code blocks 2×, the monthly bill can double. The FDE approach: sample production traffic, run a token histogram against the target model once, then set `max_tokens`, the truncation policy, and cache boundaries.

**Scenario C: stopping and special symbols**

The model only stops when it generates `<eos>` or the chat template's end marker. If your post-processing concatenates special tokens as plain text, you get "cut off halfway" outputs and "repeated opening lines". When debugging, look at both the **token IDs before decoding** and the **stop sequences**.

## Trade-offs interviewers ask about

1. **Finer granularity (close to bytes) vs coarser granularity (close to words)**  
   - Fine: covers arbitrary strings, fewer OOV cases, but longer sequences → compute/cost ↑.  
   - Coarse: shorter sequences, higher throughput, but uneven for rare words and across languages.

2. **One unified multilingual vocabulary vs per-language vocabularies**  
   - A unified one makes multilingual dialogue and mixed-in code easier; but for low-frequency languages a sentence can cost many tokens, hurting both fairness and cost.

3. **Splitting words yourself on the business side vs trusting the model's tokenizer**  
   - RAG chunking and cost estimates must align with the model's tokenizer; search may use its own tokenizer, but be clear that "the retrieval unit ≠ the model unit".

4. **Does compressing prompts (abbreviations, stripping spaces) always save money?**  
   - Not necessarily. Breaking the readable structure can make the model guess wildly, and retries cost more; measure tokens and task metrics, not just character counts.

## How FDEs use this in the field

- **Kickoff week**: lock in the primary and backup models, export each tokenizer, and establish token baselines (P50/P95) for "typical requests".  
- **Designing interfaces**: write every length limit as `max_input_tokens` / `max_output_tokens`; avoid "max N characters" wording in UI copy.  
- **Troubleshooting**: over-long truncation, billing anomalies, mixed Chinese-English slowdowns — print token counts and the top inflating segments first (JSON, base64, raw log text).  
- **Aligning with customers**: attach a "metered by the target model's tokenizer" clause to the quote; give measured token counts for sample texts.  
- **Engineering checklist**: chat-template versions and tokenizer versions go into the change log together; run token regression before switching models.

## Related notes in this knowledge base

- Concepts: [02 context window](./02-context-window.md), [26 autoregressive decoding](./26-autoregressive-decoding.md), [28 prompt caching and semantic caching](./28-prompt-cache-and-semantic-cache.md)  
- Interview questions: [4. what is a token, and why FDEs care about tokenization](../../09-interview-questions/1-llm-and-ai-fundamentals/4-what-are-tokens-why-fde-cares.md), [1. what is a context window](../../09-interview-questions/1-llm-and-ai-fundamentals/1-what-is-a-context-window.md), [20. ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md)


## Going deeper: billing, truncation, and multilingual fairness

### Why "Chinese is more expensive" often holds
A subword vocabulary is determined by statistics over the training corpus. If English dominates the corpus, the same information in Chinese usually costs more tokens. This is not a moral issue; it is a compression-ratio issue. For a Chinese-heavy enterprise, model evaluation should write the **token multiplier for equivalent business semantics** into the cost model, not just look at the official \$/1M tokens.

### Special whitespace and invisible characters
Text pasted from PDFs and web pages often carries non-breaking spaces, zero-width characters, and full-width punctuation. They can:
- turn into unexpected tokens and break exact keyword matching;
- keep "identical-looking" prefixes from hitting the prompt cache;
- cause validation failures inside tool arguments.

Field advice: normalize Unicode (e.g. NFKC) and apply a whitespace-folding policy before ingestion, and put dirty samples into the eval set.

### Aligning with RAG chunking
If chunk lengths are estimated in characters, they easily overflow the window on the model side. The right way:
1. Measure chunks with the target tokenizer;
2. leave overlap between chunks (counted in tokens);
3. budget metadata (titles, breadcrumbs) separately — don't let it crowd out the key sentences of the body.

### Checklist (before go-live)
- [ ] Tokenizer difference table for the primary and backup models
- [ ] P50/P95 request token histograms
- [ ] Inflation factors for code/JSON/table requests
- [ ] Documented `max_tokens` and window-reservation policy
- [ ] Review of chat-template special tokens and the stop list

### Clearing up common misconceptions
"Adding spaces saves tokens" often fails under BPE; "switching to an English prompt is always shorter" needs measuring too. The only thing you can trust: **encode with the target model first, then talk optimization**.

## Recap

Tokens are the common currency of billing, rate limiting, and the context window. FDEs don't memorize vocabulary-algorithm details, but they must be able to: measure, budget, explain Chinese/English and code inflation, and put tokenizer versions under change management. The next note upgrades the "token budget" into full context-window governance.

## References and sources

- Original synthesis: organized around billing, window budgets, multilingual imbalance, and field troubleshooting; no reliance on paid course material.  
- Sennrich et al., *Neural Machine Translation of Rare Words with Subword Units* (BPE), 2016.  
- Kudo & Richardson, *SentencePiece*, 2018.  
- OpenAI tiktoken / each vendor's official tokenizer documentation (the current documentation governs).  
- Vaswani et al., *Attention Is All You Need*, 2017 (background on overall sequence modeling).
