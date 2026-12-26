<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/08-约束解码Constrained-Decoding.md sha256:83b8464631f7c32beb3aeb2284d7fe86bd28a125683e1cc03a761e23d52caca8 -->
# Constrained Decoding

One-line intuition: instead of generating first and praying the JSON comes out valid, wipe out the probability of illegal continuations at every token — make the model "walk only the paths the legal grammar allows".

## Intuition

**Constrained decoding** means that during decoding, you dynamically mask out illegal next tokens based on a grammar, regex, finite state machine (FSM), context-free grammar (CFG), JSON Schema, and the like, so that sampling happens only within the legal set.

Compare three routes:

| Approach | When it constrains | Strength | Cost |
|------|----------|------|------|
| Prompting "please output JSON" | Before generation | Zero infrastructure | Format still breaks |
| Post-generation validation + retry | After generation | Simple to implement | Latency / cost × retries |
| **Constrained decoding / grammar-guided** | Every step | Very high validity rate | Integration and performance overhead |

Vendor labels for the related capabilities: JSON mode, grammar, regex, or inference-side libraries (ideas such as Outlines, Guidance, XGrammar). At bottom they all **mask logits**.

```mermaid
stateDiagram-v2
  [*] --> S0: start
  S0 --> S_obj: read {
  S_obj --> S_key: inside a key name
  S_key --> S_colon: key ends
  S_colon --> S_val: :
  S_val --> S_obj: value ends and more fields are required
  S_val --> S_end: value ends and the object can close
  S_end --> [*]: }
```

The stronger the constraint, the less freedom: for open-ended chat it can feel "welded shut"; for API parameter filling, forms, and DSLs it is just right.

## Worked example (numbers / scenarios)

**Scenario: writing back to a ticketing system**  
Fields: `priority ∈ {P0,P1,P2}`, `assignee` as an email regex.  
- Prompt only: 3%–8% format failures across 1,000 calls (illustrative), retries required.  
- Schema constraints: format failures near zero; what remains are **semantic errors** (the wrong priority assigned) — that is a different class of problem, to be handled with business rules and review, not more heat.

**The latency bill**: post-hoc retries add 1.2 calls on average, and P95 latency can go from 2s to 5s+; constrained decoding may add a little per-step overhead, but by cutting the retry tail the P95 actually improves — let load testing be the judge.

**Scenario: SQL dialects**  
A CFG guarantees the syntax parses, not that it "won't drop tables". Constraints ≠ safety; write operations still need permissions, allowlists, and a human gate.

## Trade-offs interviewers ask about

1. **Is JSON mode the same as a Schema constraint?**  
   - Not necessarily. Some only guarantee "it's JSON", without guaranteeing fields and types; read the vendor docs.

2. **Do constraints lower accuracy?**  
   - Format accuracy goes↑. If the schema conflicts with the natural language (forcing the model to pick an illegal business value), it may "blindly fill in a legal value". Schema design should leave sensible options / enums.

3. **Regex constraints vs a full schema**  
   - Regex is lightweight; nested objects and optional fields are better served by a schema / grammar.

4. **How this relates to tool calling (function calling)**  
   - Tool calling is usually a separate structured channel and can complement constraints. Don't hand-roll giant JSON in the natural-text channel — if it can go through a tool, let it.

## How FDEs use this in the field

- For every "write to the database / call an API" output, the default: schema + validation + (optionally) constrained decoding.  
- Layer the errors: `parse_error` / `schema_error` / `business_error` on separate metric dashboards.  
- In the PoC, compare three columns: prompt only, prompt + retry, constrained decoding — let validity rate, latency, and cost speak.  
- Generate the schema for enum values from the same source as backend constants, so frontend and backend enums don't drift.  
- Security: constraints solve shape, not authorization.

### Implementation notes

- **Tokenizer interference**: a grammar that is legal at the character level can stall at the token level in the middle of a multibyte character — mature libraries handle token alignment. If you build your own mask, test it with Chinese text and escapes.  
- **Streaming output**: constraints and streaming can coexist, but the client must consume the "final valid object"; never persist half a JSON.  
- **Logs**: keep the raw text and the schema version, so you can review "valid but wrong meaning" cases later.

### When not to use hard constraints

Open-ended writing, complex natural-language argumentation, literary output in rare formats — a hard grammar comes across as stiff. Use a hybrid schema: "constraints on the main fields, free text for the long fields".

## Related notes in this knowledge base

- Concept notes: [07-Temperature, Top-p, and sampling](./07-temperature-top-p-and-sampling.md), [30-Structured output and schema validation](./30-structured-output-and-schema-validation.md), [26-Autoregressive decoding](./26-autoregressive-decoding.md)  
- Interview questions: [18. JSON breaking-mode problems](../../09-interview-questions/1-llm-and-ai-fundamentals/18-json-breakage-issues.md), [17. Tool calling failures](../../09-interview-questions/1-llm-and-ai-fundamentals/17-tool-calling-failures.md)

## Going deeper: dividing the work with validation and repair

The ideal layering:
1. constrained decoding makes it valid in one pass as often as possible;
2. local deterministic repairs handle fences / commas;
3. model repair is capped at 1 attempt;
4. if it still fails, degrade to a human or to rules.

Don't mistake "retry until the JSON is good" for robustness — that is unbounded cost.

### The enum drift incident
The backend changed the priority enum, the schema wasn't synced, and constrained decoding forced the model to pick from the old enum — valid but wrong. Schemas must go into CI.

## Recap

Constrained decoding pushes syntactic validity extremely high, but semantics and authorization still depend on other layers of the system. Govern shape and truth separately.

## Supplement: performance when grammars get large

Turning a huge JSON Schema into a grammar can mean slow compilation or high runtime masking overhead. Optimizations:
- split it into multi-step schemas;
- don't let enums get huge (tens of thousands of SKUs don't belong in an enum — switch to validation + retrieval);
- don't constrain long free-text fields down to character-level regexes.

### Decision tree
Writing to a database? → you need a schema.  
Few, stable fields? → constrained decoding first.  
Extremely dynamic fields? → tool calling + server-side validation.  
Displayed to humans only? → you can relax, but light structure is still recommended.


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flow diagram three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial / boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream / downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the terms that first appear in this note into the team glossary, so the same concept doesn't end up with several renderings (e.g. "hallucination / hallucination generation" or "alignment / calibration" used interchangeably). Unifying terminology is itself a collaboration-efficiency problem.

## References and sources

- Original synthesis: layered validity-rate / semantic-error analysis and field load testing.  
- Documentation of open-source grammar-guided decoding libraries (Outlines, Guidance, XGrammar, and others).  
- Vendor official documentation for structured output / JSON schema.  
- Technical articles and papers on efficient constrained decoding, such as Willard & Louf (go deeper as needed).
