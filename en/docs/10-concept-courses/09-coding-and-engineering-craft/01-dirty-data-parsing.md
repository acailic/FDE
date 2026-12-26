<!-- en-source: docs/10-概念课程/09-编码与工程手艺/01-脏数据解析.md sha256:6af6643cc60d35d16b13c445989cc30650f515a3c04c9acdf06bcf5ada56d14e -->
# 01 · Dirty data parsing

One-line intuition: production data is almost never "clean" — the job of parsing is not to assume a format, but to still extract verifiable fields out of breakage, mixed encodings, and semi-structured noise.

## Intuition

**Dirty data parsing** means: taking business fields out of CSV/JSONL/logs/exported tables/semi-structured text and turning them into records with correct types, traceable provenance, and isolatable failures. The difference from "writing a `json.loads`" is that **bad lines are the norm** — you design the failure surface, not just the happy path.

Common sources of dirt:

| Dirt type | How it shows up | If not handled |
|--------|------|----------|
| Mixed encodings | UTF-8 / GBK / Latin-1 interleaved | mojibake enters the vector store; retrieval is permanently dirty |
| Separator drift | commas/tabs/pipes mixed; unescaped separators inside fields | columns misaligned, silently wrong accounting |
| Type drift | the same column has numbers, empty strings, `"N/A"`, thousands separators | wrong aggregates, model features blow up |
| Nested leakage | a column stuffed with JSON strings or HTML | a schema that only looks stable |
| Late/duplicate arrivals | multiple versions of the same primary key, out-of-order arrival | double billing, state rollback |
| Control characters | BOM, zero-width spaces, `\r` | "looks equal" yet fails to match |

```mermaid
flowchart LR
  Raw[raw byte stream] --> Detect[encoding/format sniffing]
  Detect --> Quarantine{parsable?}
  Quarantine -->|no| DLQ[quarantine / dead letter]
  Quarantine -->|yes| Normalize[normalization and type coercion]
  Normalize --> Validate[business assertions]
  Validate -->|fail| DLQ
  Validate -->|pass| Sink[downstream tables/index]
```

The FDE view: the parsing layer is a **contract boundary**. Downstream RAG, agents, and reports all assume "fields can be trusted" — if parsing is sloppy, every piece of "intelligence" further down amplifies the error.

## Worked example (numbers/scenarios)

**Scenario A: a customer's "standard CSV" export**

A finance system exports 1.2 million expense rows. Sample 2k rows and you find:

- 3% of rows use `;` as the separator (European locales)
- the amount column mixes `"1,234.56"` and `"1234,56"`
- about 0.4% of rows carry unescaped newlines in the notes field, which crashes pandas' default reader

Wrong approach: `on_bad_lines='skip'` silently drops 4k+ rows; pilot metrics look good, production reconciliation is off by 2%.  
Right approach: a row-level parser + quarantine for failed rows; a daily report of "failure rate / top failure causes / monetary exposure".

**Scenario B: extracting "order ID" from logs**

The log format is "mostly stable", but a schema change was slipped in at some point: old lines have `order_id=`, new lines have `"orderId":`. A regex that recognizes only one → recall cut in half.  
Approach: a multi-pattern parser + a version field; use golden log snippets for regression (see the testability note).

**Scenario C: half-broken JSONL**

1e6 lines of JSONL, 87 of them missing closing brackets. Whole-file `json.load` fails. Switch to **line-by-line decoding**: record the offset of bad lines, keep going with good lines — you keep throughput and recoverability at the same time.

## Trade-offs interviewers ask about

1. **Strict failure vs best-effort parsing**  
   - Strict: any type error fails the whole batch — fits money reconciliation.  
   - Best-effort: isolate bad lines, let good lines through — fits logs/retrieval corpora.  
   - Talking point: state the **business cost** before choosing; don't start by picking library function arguments.

2. **Normalize first, then store vs store raw + clean in views**  
   - Keeping the raw form helps accountability and replay; external consumption goes through normalized views.  
   - Both sides need a primary key and a parser version.

3. **Hand-written parser vs general tools**  
   - Tools speed up exploration; the production path must be unit-testable with a measurable failure rate.  
   - "We used pandas" is not a design; the **failure contract** is.

4. **Is automatic encoding detection reliable?**  
   - Heuristics misjudge short text. Critical pipelines should use "declared encoding + sampled verification + failure alerts".

## How FDEs use this in the field

- **Day one on site**: ask for "the 50 dirtiest files/export slices", not the polished showcase samples.  
- **Write it into scope**: supported formats, explicitly unsupported formats, and an SLO for failed-row handling (e.g. a failure rate >1% blocks indexing).  
- **Observability**: parse success rate, failure histograms per file/source, quarantine backlog.  
- **Align with the customer**: bad data is a **shared problem**; showing quarantined samples works better than arguing "your data is the problem".  
- **Engineering checklist**: parser version, schema version, and replay script as one trinity.

## Related notes in this knowledge base

- Same track: [02 Testability and dependency injection](./02-testability-and-dependency-injection.md), [09 Numerical stability](./09-numerical-stability.md)  
- Retrieval side: [Document parsing and extraction](../02-retrieval-and-agents/31-document-parsing-and-extraction.md), [Chunking strategy](../02-retrieval-and-agents/04-chunking-strategies.md)  
- Delivery: [Anti-patterns and pitfalls](../../02-delivery-methodology/anti-patterns-and-pitfalls.md)  
- Interview coding: [Coding and Learning rounds](../../04-interviews/coding-and-learning-rounds.md)

## Going deeper: how to write a parsing contract

### Minimal schema contract

```text
record_id: stable primary key (or hash)
source: file/table/topic + offset
parsed_at / parser_version
fields: business fields after type coercion
quality_flags: enum (truncated_field, coerced_number, ...)
```

Downstream must not read the raw byte column directly as ground truth; when the original text is needed, go through `raw_ref`.

### Three layers of validation

1. **Syntax layer**: can it be split into lines/objects?  
2. **Type layer**: coercion and ranges  
3. **Business layer**: foreign keys exist, amounts balance, state machine transitions are legal  

A layer-3 failure does not have to mean dropping the record — it can go to a "human queue" and freeze automated actions.

### Common misconceptions

- Using averages to hide the long tail of bad rows (one P99 file ruins a day of batch processing).  
- Using "have the model fix the CSV" in an LLM prompt as production parsing — not auditable, not regression-testable.  
- Cleaning that washes away the primary key, so replays cannot be aligned.

## Recap

The deliverable of dirty data parsing is not "it can read it", but: **a measurable success rate, isolatable failures, replayable versions**. The next note covers how to split parsing from business logic into testable boundaries.

## References and sources

- Original synthesis: failure modes of on-site exports/logs/JSONL and quarantine practice (this note)  
- Related notes in this knowledge base on document parsing and RAG corpus governance  
- Standard-library practice such as Python csv and line-by-line JSONL decoding (see the official documentation)
