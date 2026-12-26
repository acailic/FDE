<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/30-结构化输出与Schema校验.md sha256:0b700b6ae909ec0d725ad2556ad02c24fae4dc2fdc691f46afa217f454835171 -->
# Structured output and schema validation

One-sentence intuition: treat the model as an "unreliable function" — define the contract with a schema and let validation decide whether to retry, degrade or pass. Structural correctness is only the floor; business correctness needs a second gate.

## Intuition

**Structured output** requires the model to produce machine-consumable data (JSON, XML, tables, tool arguments) rather than free-form prose. **Schema validation** uses JSON Schema / Pydantic / Protobuf and the like to check types, required fields, enums and ranges.

Defense in layers:

| Layer | Means | What it blocks |
|----|------|--------|
| 1 | format instructions in the prompt | soft constraint |
| 2 | tool calling / JSON mode | channel constraint |
| 3 | constrained decoding / grammar | valid at generation time |
| 4 | runtime schema validation | final check |
| 5 | business rules / permissions | semantics and safety |

```mermaid
flowchart LR
  M[Model output] --> P[Parse]
  P -->|fail| R[Retry / repair]
  P --> V[Schema Validate]
  V -->|fail| R
  V --> B[Business Rules]
  B -->|fail| H[Human / refuse]
  B --> OK[Write to system]
```

"Repair" can be a second model call that "fixes only the format", but cap the number of attempts to keep an infinite loop from burning money.

## Worked example (numbers/scenarios)

**Scenario: CRM write-back**  
Schema: `stage` enum, `amount` > 0, `close_date` ISO.  
Prompt only: 4% parse failures.  
JSON mode + validation + 1 repair: parse failures <0.2%, but still 1% business errors (illegal stage transitions) — caught by business rules.

**Scenario: nesting too large**  
A schema with 300 fields and the model leaves some unfilled. Split into multi-step extraction, or classify first and then fill in a sub-schema.

**Scenario: one source with TypeScript**  
Generate the JSON Schema and the frontend types from the same source to reduce drift.

An illustrative error-class dashboard:

| error_class | Action |
|-------------|------|
| parse_error | retry / tighten constraints |
| schema_error | fix the schema or the prompt |
| business_error | rules / human |
| auth_error | refuse |

## Trade-offs interviewers ask about

1. **Stay in natural language all the way and extract with NLP afterwards?**  
   - One extra hop of error; if it can be structured, structure it.

2. **Does a strict schema force hallucinated fields?**  
   - Yes. Optional fields, explicit nulls, and an allowed "unknown" enum.

3. **Do tool calls still need a schema?**  
   - Yes. Tool arguments can still be missing fields or have wrong types.

4. **Streaming structured output?**  
   - You can parse incrementally, but the commit point must come after the complete, valid object.

## How FDEs use this in the field

- Enforce schema + permission checks on every output with write side effects.  
- Split metrics by class; don't report a single "success rate".  
- Build a case library cross-referenced with the JSON breakage-pattern interview question.  
- Version the schemas; dual-read during the compatibility window.  
- Keep raw and post-parse logs, redacted.

### Schema design practice

- Stable field names, one meaning each.  
- Prefer enums over open strings (where possible).  
- Hard-code date/currency formats.  
- Provide a `notes` free-text garbage bin so things are not force-fitted.  
- Example: `confidence` 0–1, for routing, not for blind trust.

### Repair strategy

1. Local deterministic repair (trimming markdown fences, fixing trailing commas);  
2. Another model repair pass;  
3. Switch to a larger model;  
4. A human.  

Every step observable.

## Related notes in this knowledge base

- Concepts: [08-constrained-decoding](./08-constrained-decoding.md), [09-prompt-engineering](./09-prompt-engineering.md), [07-temperature-top-p-and-sampling](./07-temperature-top-p-and-sampling.md)  
- Interview questions: [18. JSON breakage-pattern problems](../../09-interview-questions/1-llm-and-ai-fundamentals/18-json-breakage-issues.md), [17. Tool-calling failures](../../09-interview-questions/1-llm-and-ai-fundamentals/17-tool-calling-failures.md)

## Going deeper: one source with the IDE / code generation

Generate from the JSON Schema:
- Pydantic models;
- TypeScript types;
- documentation examples.

It shrinks the accident surface of "the backend changed, the prompt didn't".

## Recap

Structured output is how an LLM gets wired into software. Schema, constraints and business rules in layers, with error classes observable — that is what makes it safe to write to the database.

## Supplement: contract tests

In CI, run the validation logic against fixed fake model outputs (valid/invalid fixtures) without depending on a real LLM. Only by testing the schema like an API contract can you refactor with confidence.

## References and sources

- Original synthesis: layered contracts and error classification.  
- The JSON Schema standard documentation.  
- Vendor documentation on structured outputs / function calling.  
- Documentation for validation libraries such as Pydantic / Zod.
