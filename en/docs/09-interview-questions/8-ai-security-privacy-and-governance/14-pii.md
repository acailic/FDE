<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/14.PII.md sha256:7d66f68a42cf35b15bf00dc443b70de7129186d04a2204ebd296c0ec1cab14e1 -->
# Comparing PII detection approaches: regular expressions, information entropy, named entity recognition, external APIs. Why can regex alone not catch person names?
This looks like an easy interview question: each detection method maps to one class of PII; and the sub-question “why can't regex catch person names” has one precise core argument — **structural format vs contextual semantics** — which the interviewer uses as the pass line.

---
### One-sentence summary
Method selection is driven by the properties of the PII itself: regex for **structured PII** (Social Security numbers, bank cards with a Luhn check); NER for **context-dependent PII** (person names, places); information entropy for key-type secrets (API keys, tokens); external DLP APIs have the broadest coverage, but they send the very data you are trying to protect outward, so they are unusable in regulated business settings. Regex cannot catch person names because person names have no fixed internal format; **whether something is a person name is a context call**. The production standard: regex + entropy for the first pass, with NER running in parallel, and **recall** as the overall tuning target.

#### Table
|  | Regex | NER | Information entropy |
| ---- | ---- | ---- | ---- |
| Catches | Emails, Social Security numbers, bank cards (fixed formats) | Person names, place names in free text | Keys, secret strings (high randomness) |
| Misses | Person names in free text | Novel custom formats | Ordinary natural language |
| Cost | Low | Needs a model, slower | Low |

> The approach: run all three at once and merge the matched text spans; each method covers a blind spot of the other two.

## How to approach it
Do not just list generic pros and cons; organize the answer around **where each method applies**. The core scoring logic: different PII classes have different intrinsic properties, and the detection method has to match those properties.

Answer the “why regex can't catch person names” sub-question head-on, with the **structural properties** argument; then give the layered design that actually ships in production systems, with rough latency and accuracy figures attached.

## Strong reference answer
Regex catches **structured PII**: Social Security numbers, credit card numbers (paired with a Luhn check to reduce false positives — also the difference between a careful regex layer and a noisy one), phone numbers, emails, IBANs, IP addresses. It is sub-millisecond, deterministic, and explainable to an auditor; but the weakness is just as obvious: it breaks as soon as a format changes. International phone numbers, addresses, and similar cases will eventually stretch every regex library past its limit.

**Why regex cannot find person names: a name has no fixed internal structure to match against.**
“Amara Okafor” and “Product Roadmap” are both capitalized word sequences; the string itself shows no difference at all. Whether a word counts as a person name is decided by context, by the sentence it sits in (for example “I talked with X yesterday”), and regex cannot understand context.

Dictionary matching fails on both ends: the world's person names are endlessly varied and no dictionary is ever complete (false negatives); meanwhile many words are themselves both a place/name and an ordinary word — April (the month / a person's name), Jordan (the country / a person's name), Paris (the city / a person's name) — (false positives). This is precisely the accurate answer the interviewer wants to hear; saying only “regex isn't smart enough” does not reach the pass mark.

NER fills this gap: token classification models (spaCy, Transformer NER models — Microsoft Presidio is the mainstream open-source package that bundles these capabilities) use context to annotate [person PERSON], [location LOCATION], [organization ORG].
On CPU, a typical passage takes about 10–50 ms; GPU batch processing is faster; on clean written text F1 lands around 85%–95%. But the text real LLM workloads produce (chat fragments, logs, OCR output) scores markedly worse, so do not quote vendor benchmarks to promise a customer anything — measure on your own business traffic.

Entropy analysis covers the class of data both previous methods miss: secret credentials. API keys, bearer tokens, and passwords are all high-entropy strings, with no fixed format and no dependence on linguistic context. The usual approach in secret scanning tools: compute Shannon entropy over a sliding character window and set a threshold — very cheap.

Compare the numbers for intuition: the English word “password” is 2.75 bits per character; the phrase “the quick brown fox” is 3.89 bits per character; an API key like `sk-A7f2Kd9Lm3Qx8Zp1Rw5Tv0` has an entropy of 4.64 bits per character, and a threshold set between 4.0–4.2 catches it.
But raise, unprompted, the edge case interviewers love to ask about: a hexadecimal string can have an entropy of only 3.85 — lower than the English phrase above. The reason: hexadecimal uses only 16 symbols, so no matter how random the content, the per-character entropy ceiling is close to 4 bits.

That is exactly why mature secret scanning tools do not rely on an entropy threshold alone; they add heuristics on character set and string length (for example, a string longer than 20 characters made up entirely of hexadecimal or Base64 characters is flagged as suspicious regardless of its entropy), rather than depending on entropy detection by itself.

Knowing this limitation is what shows you have not just read the concepts but actually tuned such a system. Users paste credentials into chatbots all the time; a PII system with no secret detection at all misses one of the two most common leak scenarios in LLM settings.

External APIs (Google DLP, AWS Comprehend, Azure PII detection): the broadest coverage, hundreds of info types supported, maintained by the provider; network latency of 50–300 ms. But the contradiction: you send sensitive data to a third party in order to detect sensitive data. In settings with compliance requirements that call for masking, this option is simply unusable. Healthcare and finance default to locally self-hosted detection.

## Putting it into production
Run regex + entropy first (cheap, deterministic, catches most structured PII), with NER in parallel for person names and place names; enable the external API only when data governance rules allow it and broader coverage is genuinely needed.

In masking scenarios, tune for **recall** first: a missed Social Security number is a reportable security incident; masking an ordinary word by mistake is only a usability blemish.

## Follow-up questions interviewers commonly ask
- “Where in an LLM pipeline do these checks go?”
Four points in total: user input, retrieved context, tool results, and model output. The detection method is half the design; placement is the other half.
- “How does masking affect the model's answer quality?”
It does degrade results: mask “John Smith's account” and the model can no longer answer questions about that information. Mitigation: format-preserving placeholder tokens (`<PERSON_1>`), plus a reversible de-masking step at output time on authorized paths.
- “Can you just use an LLM as the PII detector?”
You can. It handles context best, but latency is roughly 10x the other options; and the detector itself reads the raw sensitive data. Self-hosted is workable; call a third-party LLM and you have the same data-egress risk as an external DLP API.

## Common wrong answers
1. Reciting a flat list of pros and cons without grasping the core mapping: **structured data matches regex, contextual entities match NER, high-entropy secrets match entropy detection**. This correspondence is the heart of the answer.
2. Quoting vendor F1 benchmarks directly, assuming chat transcripts, OCR text, and logs score the same.
3. Never mentioning the secret detection layer; platform team interviewers often probe information entropy specifically.
4. Recommending an external DLP API for a healthcare scenario without realizing that doing so sends the data the customer entrusted you to protect outside the trust boundary.

## Key takeaways
- The scoring core is that correspondence: structured PII → regex; contextual entities → NER; high-entropy secrets → entropy detection. Memorize the mapping, not the pros-and-cons table.
- The standard passing formulation: **regex cannot catch person names, because whether something is a person name is a context call**.
- In chat traffic, leaked credentials are among the most common leak types; the entropy detection layer is a required module, not an optional feature.
- Always measure F1 on your own business traffic (chat fragments, OCR, logs); never carry over vendor numbers measured on standard written text.

---
### Additional points from the discussion
Entropy detection has a false-positive problem the answer above did not go into: UUIDs, Git commit hashes, Base64-encoded images, and minified JS code all have high entropy and generate large numbers of alerts. Without up-front rules that filter out these known high-entropy formats that are not secrets, the massive noise the entropy module produces will make operators stop trusting its alerts.
