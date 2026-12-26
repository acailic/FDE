<!-- en-source: docs/10-概念课程/07-数据与SQL工程/04-ETL-vs-ELT.md sha256:775012b6701d48ed9223bbb1e685e99309a08508d90a759131e387816b275eb1 -->
# ETL vs ELT

One-sentence intuition: ETL transforms first, then loads; ELT lands first and relies on in-warehouse compute to transform — choose based on "where the compute is, where the compliance boundary is, and who owns the transformation logic".

## Intuition

| | ETL | ELT |
|--|-----|-----|
| Order | Extract → Transform → Load | Extract → Load → Transform |
| Where transformation happens | Middleware / a dedicated engine | SQL/Spark inside the target warehouse |
| Raw data | Often not retained, or retained only in part | The Bronze/raw layer is usually traceable |
| Typical era | Dominant when warehouse compute was expensive | More common after elastic cloud warehouses |

```mermaid
flowchart LR
  subgraph ETL
    E1[extract] --> T1[transform] --> L1[load]
  end
  subgraph ELT
    E2[extract] --> L2[load raw] --> T2[transform in warehouse]
  end
```

Modern lakehouse practice is often **ELT in form, medallion in spirit**: raw lands in Bronze, cleansing reaches Silver, metrics reach Gold. But some scenarios still require ETL: sensitive plaintext cannot leave the source, edge devices pre-aggregate, or the target is an API rather than a warehouse.

The key is not picking a side by acronym, but answering:

1. Where does the **authoritative transformation logic** live, and who reviews it?  
2. Can the **raw evidence** be traced back and audited?  
3. Is the **compute and cost** on a middle cluster or in the warehouse?  
4. Does the **latency** budget allow daily batches or near-real-time?

FDE vernacular: "Are we ELT or ETL?" The better answer draws out the data plane and the transformation plane and points to the compliance and replay constraints.

## Worked example (numbers/scenarios)

**Scenario A: cloud warehouse + dbt-style ELT**

- Extract: Fivetran / in-house CDC writes into `raw_*`  
- Transform: in-warehouse SQL models produce `stg_` / `mart_`  
- Benefits: analysts can read the SQL, transformations get PR review, raw data can be replayed  
- Cost: if `raw` has no lifecycle, storage and scan costs creep up

**Scenario B: strict-compliance ETL**

Medical-insurance fields may leave the network only after being masked inside the source VPC. Transform must therefore move forward: the outbound payload is already a minimized view. Any ELT inside the warehouse covers only non-sensitive subject areas.

**Scenario C: hybrid AI data prep**

| Step | Pattern | Why |
|------|------|------|
| Contract PDFs → text/tables | Pipeline-side ETL (parsing) | Unstructured data doesn't suit pure SQL |
| Parsed output → Silver entities | ELT/SQL | Linking, dedup, SCD |
| Silver → vector index | Job-style T | Embedding calls are side effects |

**A feel for the numbers**: for the same 2TB of raw logs, heavy transformation on an external cluster before loading versus loading it and transforming on demand produce completely different bill structures — the former pays for a fixed cluster, the latter pays for scans; model it by query pattern, not by gut feeling.

## Trade-offs interviewers ask about

1. **Why is ELT the common advice now?**  
   - Cloud warehouses decouple storage from compute, SQL engines are strong, and transformation logic wants versioning and testability.  
   - ELT isn't omnipotent: giant row-level Python logic may still need an external engine.

2. **Does ELT mean skipping data quality?**  
   - The opposite: after Load you need tests and contracts even more, or dirty data "moves in legally".

3. **Is repeated transformation wasteful?**  
   - ELT encourages keeping raw data so you can replay with redefined metrics; control cost with materialization and incremental models.  
   - "Scanning all of raw every time" is an implementation problem, not ELT's original sin.

4. **How does it relate to the lakehouse and Medallion?**  
   - Medallion is a layered quality narrative; ETL/ELT is about where transformation happens. They compose.

| Dimension | Leans ETL | Leans ELT |
|------|--------|--------|
| Egress compliance | Minimize at the source | In-warehouse access control + masked views |
| Team skills | Data engineering Java/Spark | Analytics engineering SQL |
| Replay | Depends on intermediate artifacts | Depends on raw + code |

## How FDEs use this in the field

1. In week one, map clearly: which fields cannot leave the source, and which may land in raw.  
2. For AI projects, default to negotiating for "traceable raw + controlled Silver views", instead of walking away with nothing but an unreplayable wide table.  
3. Transformation logic goes into Git; no Informatica click-flows that exist only on one teammate's desktop with no documentation.  
4. In cost meetings, separate "storing raw" from "dumb full-table scans" — use partitioning, clustering, and incrementals.  
5. Align verbally with the customer: ELT is not "no governance", it is "governance moved later, to in-warehouse contracts".

## Related notes in this knowledge base

- Same track: [02-Data quality and validation](./02-data-quality-and-validation.md), [07-Lakehouse Delta and the medallion architecture](./07-lakehouse-delta-and-medallion-architecture.md), [06-CDC: change data capture](./06-cdc-change-data-capture.md), [11-Spark internals and performance](./11-spark-internals-and-performance.md)  
- Foundations: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)  
- Security: [08-AI security, privacy and governance/02-PII handling and masking](../08-ai-security-privacy-and-governance/02-pii-handling-and-masking.md), [11-Data residency and sovereignty](../08-ai-security-privacy-and-governance/11-data-residency-and-sovereignty.md)

## Going deeper: transformation ownership and the cost model

### Who owns the SQL?
ELT exposes transformations to more analysts; the benefit is speed, the risk is divergent metric definitions. Governance tools: domain model repos, code review, release environments (dev/staging/prod), a certified metric layer.

### Raw-layer lifecycle
Keeping raw forever becomes a second line item on the finance sheet. Set TTLs by regulation and replay needs: for example, raw files 90–180 days, Bronze tables longer but moved to cold storage.

### Hybrid reality checklist
| Question | Leaning |
|------|------|
| Must data be masked before egress? | Move ETL forward |
| Frequent metric redefinitions and replays? | ELT + raw |
| Heavy Python/ML features? | External engine + write back to the warehouse |
| Only an API product? | Maybe no warehouse at all |

### The AI document-parsing special case
PDF→structured is almost always a pipeline job (ETL flavor), and entity merging afterwards uses SQL (ELT flavor). Don't be dogmatic about a single label.

### Recap
Arguing over the acronym is worth less than marking the "sensitive boundary" and the "transformation Git path" on a whiteboard.

## References and sources

- Original synthesis: comparing ETL/ELT across compliance, cost, and replay (this note).  
- This knowledge base: the Medallion section of [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md).  
- Cloud-warehouse and dbt-style analytics engineering practice (conceptual reference, not tied to a single vendor).  
- Reminder: an architecture diagram beats an acronym debate; marking the sensitive-data boundary on the diagram is what passes.
