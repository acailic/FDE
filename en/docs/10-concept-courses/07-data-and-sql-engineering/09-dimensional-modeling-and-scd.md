<!-- en-source: docs/10-概念课程/07-数据与SQL工程/09-维度建模与SCD.md sha256:174695df607658dd6cb9eb6d1da4918a49c8c446ac86d752ed3d52f339599067 -->
# Dimensional modeling and SCD

One-line intuition: dimensional modeling splits a business process into "facts (measures) + dimensions (descriptions)"; SCD answers "when a dimension changes, do historical reports still want the old label".

## Intuition

**Star schema**: at the center sits the fact table (order lines, payment events), surrounded by dimensions (customer, product, store, date). Analysis-friendly: filters go through dimensions, aggregation through facts.

**Snowflake schema** normalizes the dimensions further; it saves storage but adds joins. Modern warehouse storage is cheap, so designs usually lean star schema or wide dimensions.

**OBT (One Big Table)** — one big wide table lowers consumption complexity, but refreshing it and keeping definitions consistent is costly — good for a specific consumer, not fit to be the only truth.

Common **SCD (slowly changing dimension)** types:

| Type | Strategy | Example |
|------|------|-----|
| SCD1 | Overwrite in place | Customer changes email; the old email is not kept |
| SCD2 | Add a row + validity interval | Customer changes membership tier; historical orders still carry the old tier |
| SCD3 | Keep limited history columns | `prev_segment` + `current_segment` |

```mermaid
flowchart LR
  F[Facts orders] --> D1[Dimension customer SCD2]
  F --> D2[Dimension product]
  F --> D3[Dimension date]
```

AI/FDE point: an Agent answering "what tier was this customer last year" depends on SCD2; with only SCD1, history is flattened. The metric-definition documentation must state clearly which type is in use.

## Worked example (numbers/scenarios)

**Scenario A: membership tier change**

Customer C1 moves from silver to gold on 2026-01-15.

| SCD | Tier attributed to 2026-01 orders |
|-----|----------------------|
| SCD1 | All become gold (including early January) |
| SCD2 | Silver for 1/1–1/14; gold after that |

Finance pays commission on the tier at order time, so SCD2 is mandatory and the fact table must carry `customer_sk` (surrogate key) rather than joining raw on the natural key.

**Scenario B: preparing "currently valid product documentation" for RAG**

Use SCD2 on the document dimension: `valid_from/valid_to`; retrieval defaults to `valid_to IS NULL` (current). Audit-style Q&A can query historical versions.

**Scenario C: the date dimension**

Don't join on string dates everywhere; standardize on `date_key`. Fiscal year, promo week, business-day flags and similar attributes go into the date dimension, so no metric has to rewrite calendar logic.

| Modeling choice | Fits | Risk |
|----------|------|------|
| Star | BI, metrics, controlled AI | Dimension tables need governance |
| OBT | Fast consumption for a single application | Definitions fork |
| Snowflake | Strongly normalized enterprise models | Complex joins |

## Trade-offs interviewers ask about

1. **How do you set fact-table grain?**  
   - First write down what business process one row represents (order line vs order header).  
   - Get the grain wrong and every downstream metric drifts.

2. **Natural keys vs surrogate keys**  
   - When source-system keys change or get reused, surrogate keys + mapping are safer.  
   - SCD2 almost always needs surrogate keys.

3. **Degenerate dimensions (putting the order number into the fact)?**  
   - Fine; just don't build an empty dimension for every code.

4. **How does this relate to a normalized 3NF operational database?**  
   - OLTP optimizes for correct writes; dimensional models optimize for analytical reads. One is usually ETL/ELT'd out of the other; neither replaces the other.

## How FDEs use this in the field

1. On intake, look for the "metric dictionary" first: is there a fact-grain and SCD convention? If not, don't rush to wire up AI.  
2. Name the authoritative dimensions: who decides for customer, organization, and master data.  
3. For conversational analytics, agree up front on the default: "current dimension" or "historical truth dimension".  
4. In a POC, a narrow star-schema subject area (one process) beats a kitchen-sink OBT.  
5. Quality rules: SCD2 intervals with no overlaps and no gaps; a fact orphan-key rate of 0.

Pitch line: "Set the grain and the dimension-change strategy first; talk dashboards and Agents after that."

## Related notes in this knowledge base

- Same track: [01-SQL window functions](./01-sql-window-functions.md), [07-lakehouse Delta and medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md), [04-ETL-vs-ELT](./04-etl-vs-elt.md), [02-data quality and validation](./02-data-quality-and-validation.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Ontology comparison: [04-production system design/10-Ontology semantic layer](../04-production-system-design/10-ontology-semantic-layer.md)  
- Text-to-SQL: [02-retrieval and Agents/30-Text-to-SQL](../02-retrieval-and-agents/30-text-to-sql.md)

## Going deeper: surrogate keys, bridges, and AI metric definitions

### Many-to-many
User↔permission-group and order↔promotion relationships often need bridge tables. If Text-to-SQL can't see the bridge, it will blow up the computation or compute it wrong — the semantic layer must expose the correct path.

### Late-arriving facts
The fact arrives before its dimension: route to an "unknown" member or hold it pending? Pick one approach and monitor the orphan rate.

### SCD2 query patterns
"Current": `is_current` or `valid_to IS NULL`  
"As of a point in time": `as_of` falls within `[valid_from, valid_to)`  

The AI's default query pattern must be written into the system prompt and the view comments.

### The three-line metric dictionary
1. Fact grain  
2. Dimension change types  
3. Null and unknown-member semantics  

### Recap
The dimensional model is the technical answer to metric politics; the SCD type needs business sign-off, not just an ETL preference.

## Quick checklist and a one-week rollout

### 60-second intake self-check
-  Are the success criteria measurable and alertable?
- When something fails, can it block downstream or degrade instead of failing silently?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls delivered in the same iteration as features, rather than slapped on at go-live?

### Suggested weekly rhythm
| Day | Action |
|----|------|
| D1 | Sketch the current state and the blast radius; name authoritative sources/identities/boundaries |
| D2 | Set minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Ship the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer communication points, and residual risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls and observable evidence, and finally the rollback/gates. FDE credit comes from being operable, not from stacking buzzwords.

### Common anti-patterns (repeated)
- A happy-path-only demo with no negative tests  
- Retries/automation amplifying incidents (missing idempotency or a kill switch)  
- Treating the prompt/documentation as the only enforcement point  
- Metrics that cannot be computed, or that nobody watches  
- Cost, quality, and security speaking as three mutually contradicting mouths  

### Handoff line for upstream and downstream
"The exit of this concept page is gates that can be written into an SOW and operating instructions someone can go on call with; the next note keeps filling in adjacent capabilities."

## References and sources

- Original synthesis: field trade-offs of star schema/SCD in metrics and AI historical Q&A (this note).  
- Classic dimensional modeling ideas (Kimball-style terms used as common vocabulary; not a point-by-point restatement of the textbook).  
- The data engineering foundations and semantic-layer notes in this knowledge base.  
- Reminder: the SCD type is a product decision, not a purely technical preference.
