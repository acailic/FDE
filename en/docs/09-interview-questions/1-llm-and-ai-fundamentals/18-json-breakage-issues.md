<!-- en-source: docs/09-面试题/1.LLM和AI基础/18.JSON破坏模式问题.md sha256:c9720391c294f55743e4d738a5635069c29b1dd839aa85c18198432e43db394c -->
# You need guaranteed-usable JSON from an LLM, but it keeps breaking the schema constraints. What do you do?
JSON mode, strict mode, constrained decoding, validate-then-retry: the rung-by-rung playbook for structured output, plus the pitfall nobody mentions — JSON that passes schema validation can still be factually wrong.


## 18 You need guaranteed-usable JSON from an LLM, but it keeps breaking the schema constraints. What do you do?


> **TL;DR: Do not hand-roll it yourself. Use native structured output (constrained decoding masks invalid tokens, making malformed JSON nearly impossible), then add a “validate-fix-retry” layer for edge cases, and simplify the schema when the failure rate rises. The point interviewers are waiting for you to land: passing schema validation does not mean the content is correct — track field-level accuracy, not just parse success rate.**

### How to approach it
Treat this as a rung-by-rung escalation ladder: platform-native capability first, then defensive engineering; and separate the two problems interviewers tend to blur together: **syntactic errors** (invalid JSON, schema violations) and **semantic errors** (valid JSON, wrong content). The two have different fixes, and saying so proactively instantly upgrades your answer.

### Strong answer
Use the platform's native capability first — many teams re-implement what providers already ship built in:
1. **Native structured output and strict mode**. Mainstream APIs accept a JSON Schema, backed by **constrained decoding**: at every generation step, tokens that would violate the grammar are masked out, which nearly eliminates invalid JSON at the source. For self-hosted deployments, use Outlines or vLLM's guided-decoding libraries. This solves the syntactic class of problems and should be the first choice, not the last resort.
> JSON mode is the weaker variant: it only guarantees the output parses as JSON, not that it conforms to the schema you defined — fields can still be missing or wrongly typed. Interviewers expect you to tell the two apart.

> A decoding example, to build intuition for “tokens being masked”: suppose the model has emitted `{"days":` and the schema says days must be an integer. The candidate distribution for the model's next token may contain a quote (it wants to emit `"thirty"`), digits, and null. The grammar layer compiled from the schema intersects the candidate distribution: only digits and the minus sign survive, the quote's probability is set to 0, and the model can only sample from the legal candidates. Constrained decoding gives the model no opportunity to produce syntactically invalid content in the first place — something prompting cannot do, because prompting only “advises”, while constrained decoding is a hard constraint.
> Note: constrained decoding can only force the output to be well-formed. The grammar layer can say nothing at all about the business truthfulness of the number it outputs.

A single decoding step is enough to see intuitively how **tokens get masked out**. Suppose the output so far is `{"days":`, and the schema defines days as an integer. The model's raw next-token probability distribution may actually lean toward a quote (the model originally wanted to emit "thirty"), with digits and null at comparatively lower probabilities.

The grammar layer compiled from the schema intersects that probability distribution with the characters legally allowed at this position: only digits and the minus sign are kept, the quote's probability is masked to 0, and sampling then proceeds over the remaining candidates. The model never gets the chance to emit syntactically invalid content, which is why this approach beats prompting at the architectural level, not merely by degrees.

Keep this mechanism's logic in mind; it also explains the limitation below: the mask can force the format of days, but the grammar itself can never judge whether the number finally generated is factually correct.

Next comes the defensive layer, because every guarantee mechanism has limits (unsupported schema features, providers without strict mode, deeply nested schemas), which leads to the recovery flow:


```mermaid
flowchart TD
    A["Generate output with a strict schema"] --> B{"Passes schema validation?"}
    B -->|No| C["Automated format repair: strip markers, handle trailing commas"]
    C --> D{"Valid after repair?"}
    D -->|No| E["Retry with the validation error attached, temperature=0"]
    E --> B
    D -->|Yes| F["Accept output, run field-level business validation"]
    B -->|Yes| F
    F --> G{"Passes business semantic validation?"}
    G -->|Yes| H["Emit result, record metrics"]
    G -->|No| I["Max retries reached?"]
    I -->|No| E
    I -->|Yes| J["Dead-letter queue: save the raw output, alert"]
```



2. **Validation: always validate everything**. Even with strict mode on, validate every response with Pydantic/JSON Schema — defense in depth. It also catches semantic rules that syntax constraints cannot cover: enum values, numeric ranges, cross-field validation logic.

3. **The repair-retry loop**. On validation failure, run automated repair first: strip markdown code-fence markers, fix trailing commas, simple format problems like that. Then re-call the model with the specific error attached (e.g. `"days" should be an integer, but a string was passed`), with temperature set to 0; cap the number of retries. Never let a format error flow straight downstream.

4. **Simplify your target schema**. Failure rates climb as schema complexity rises. Reduce nesting depth and split one complex extraction into two calls; mark genuinely optional fields as nullable; add a description to every field (effectively built-in prompting). Redesigning the schema is often more effective than endlessly tuning retry logic.

> ⚠️ Advanced interview trap: **passing schema validation ≠ correct content**. Constrained decoding forces the model into a legal format, but the model will fabricate content to fit the format. Example: invoice extraction, where `po_number` is a required string but the source document contains no purchase order number at all. Because the schema forces the field to be required, the model invents a plausible-looking fake number. The pipeline's parse success rate is 100%, and the output is wrong.
> The fix: make uncertain fields nullable, with the instruction “if absent, emit null”; prepare a small labeled dataset (50-100 examples) for evaluation and track **field-level accuracy**, not just whether the JSON parses. Parse success rate is a flattering vanity metric; field accuracy is the real one.


### Where interviewers take the follow-ups
- **Why does strict mode work at all? What exactly is being constrained?**
> Answer: the grammar rules compiled from the schema are applied as logit masking at every token-sampling step. Tokens that violate the grammar have their probability zeroed out directly.

- **Does structured output hurt output quality?**
> On heavily reasoning-driven tasks it genuinely can; mitigation: two steps — first let the model output its reasoning freely, then call structured output to format it. Or add a `reasoning` field to the schema so the model writes its thinking first.

> The special trap with enums:
> “Passing schema validation ≠ correct content” gets amplified in enum scenarios. When the true answer is not among the enum options, constrained decoding forces the model to pick whichever enum member is closest. If the enum has no `unknown` or `other` option, the system has no way at all to express “I don't know”. The parse success rate is still 100%, but the field is systematically wrong on edge cases.

### Common mistakes
1. Relying purely on the prompt to insist “you must output JSON”, with no constrained decoding; prompting cannot fully prevent format collapse.
2. Turning on JSON mode and assuming it is equivalent to strict schema validation; JSON mode only guarantees valid JSON, not field types.
3. Tracking only the JSON parse success rate while completely ignoring semantics and field-level correctness.
4. A schema that forces unknown fields to be required with no null/unknown fallback, forcing the model to fabricate content.

### Key takeaways
1. For syntactic errors, start with platform **structured output/constrained decoding**, not pure prompting; self-hosted, use Outlines/vLLM guided decoding.
2. Even with strict mode on, keep the validate-fix-retry defense layer, cap the retries, and route terminal failures to a dead-letter queue.
3. Distinguish syntactic errors (format) from semantic errors (business content). Constrained decoding solves format; it cannot solve factual fabrication.
4. Do not put blind faith in the parse success rate metric; evaluation must land on **field accuracy**. Always add `unknown/other` to enums; make uncertain fields nullable.

---

> “Passing schema validation ≠ correct content” is amplified further in enum scenarios. When the true answer is “none of the above”, constrained decoding still forces a nearest enum member, because the grammar allows nothing else to be emitted. If the enum has no explicit `unknown` or `other` member, the system cannot express uncertainty on that field at all: the JSON parse success rate looks perfect, but on edge cases the field is systematically wrong.
