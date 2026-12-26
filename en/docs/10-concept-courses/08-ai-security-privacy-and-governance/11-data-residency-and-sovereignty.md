<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/11-数据驻留与主权.md sha256:320a05a889027fbbe4be29cf0be2cb36b1134505f6a9950df89002736ff9c1b4 -->
# Data residency and sovereignty

One-line intuition: residency asks "where does the data sit"; sovereignty asks "who has jurisdiction, and is the cross-border flow legal" — AI pulls prompts, logs, embeddings and vendor sub-processors all into the picture.

## Intuition

**Data residency**: data storage and processing happen inside an agreed geographic region (e.g. "EU region only").

**Data sovereignty**: puts more weight on legal jurisdiction and control — even when the data is physically in one country, who can access it, law-enforcement requests, and the nationality/location of operations staff can all trigger compliance questions. Read the contract and the architecture together.

The data plane along the AI path:

| Asset | Commonly overlooked |
|------|----------|
| Prompts and answers | Vendor retention/logs |
| Vector index | Replica regions |
| Eval sets | Laptops and object storage |
| Fine-tuned weights | May contain traces of the data |
| Support exports | Ticket attachments crossing the border |

```mermaid
flowchart LR
  User[User] --> App[Application zone]
  App --> LLM[Model inference zone]
  App --> Idx[Index zone]
  App --> Log[Log zone]
  LLM --> Sub[Sub-processor]
```

The deployment model (SaaS / BYOC / on-prem / air-gapped) directly determines how strong a residency commitment you can default to.

## Worked example (numbers/scenarios)

**Scenario A: the customer demands "no data leaves the country"**

Check: API endpoint region, backup regions, DR, support staff remote access, CDN, error-reporting SaaS. Any single link outside the country requires either disclosure or an architecture change.

**Scenario B: the vector store in region A, the originals in object storage in region B**

The residency story breaks. Unify the region or split tenants.

**Scenario C: an open-source model in the customer's VPC**

The raw documents never leave the VPC, but if the model is pulled from an overseas image registry or telemetry phones home, it can still be a violation — the supply chain goes on the map too.

| Commitment level | Typical means |
|----------|----------|
| Soft preference | Pick regional endpoints |
| Contractual residency | Region pinning + audit rights |
| Strong control | BYOC/on-prem + outbound disabled |
| Air-gapped | No external connectivity; updates via manual media |

## Trade-offs interviewers ask about

1. **Does encryption equal residency compliance?**  
   - Encryption matters a lot, but it does not automatically satisfy residency/cross-border law.  

2. **Is EU personal data simply not allowed to leave the EU?**  
   - It depends on the mechanism (adequacy, clauses and so on) — hand it to legal; engineering provides the options.  

3. **Multi-region active-active?**  
   - Better availability, harder residency; or pin tenants to regions.  

4. **And federated learning?**  
   - FL addresses "training data leaving home" type problems; inference and logs still need a residency design.  

## How FDEs use this in the field

1. Draw the "data export map" including every sub-processor.  
2. Write clearly in the SOW: regions, backups, support access, whether training uses customer data.  
3. Eval and CI data follow residency rules too; do not make personal laptops the exception.  
4. Fold vendor questionnaires into the selection score.  
5. Sound bite: "Residency is architecture + contract + operations pulling together."

## Related notes in this knowledge base

- Same track: [PII handling and redaction](./02-pii-handling-and-masking.md), [Federated learning](./05-federated-learning.md), [AI governance: SOC2 and EU AI Act](./08-ai-governance-soc2-eu-ai-act.md), [Multi-tenancy and data isolation](./06-multi-tenancy-and-data-isolation.md)  
- Deployment: [Deployment models: SaaS, BYOC, on-prem, air-gapped](../04-production-system-design/18-deployment-models-saas-byoc-onprem-air-gapped.md), [VPC and air-gapped deployment](../04-production-system-design/08-vpc-and-air-gapped-deployment.md)

## Going deeper: sub-processors and support access

### Sub-processor inventory
Model APIs, log SaaS, email, error tracking, ticketing — mark the region and the data category for each one.

### Support access
Can the overseas L2 open a tunnel into production? If not, you need in-region support or customer-held operations.

### The training-use switch
Write "not used for training by default" firmly into the contract; back it up technically with per-tenant keys and retention policies.

### The DR contradiction
Off-site disaster recovery vs residency — have compliance choose in advance: availability first or region first.

### Recap
The residency map only counts when it is drawn completely; one missed telemetry SDK can break the whole thing.

## Quick checklist and one-week rollout

### 60-second self-check on arrival
-  Are the success criteria measurable and alertable?
- When something fails, can downstream be blocked or degraded instead of failing silently?
- Do the key artifacts have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls built in the same iteration as the feature, rather than a sticker slapped on at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the sources of truth, identities and boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Ship the minimal control or a pipeline slice |
| D4 | Validate with realistic volumes / red-team samples |
| D5 | Write the runbook, the customer talking points and the residual risks |

### The 60-second interview version
First give the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally the rollback/gates. An FDE earns points through operability, not through stacking buzzwords.

### Common anti-patterns (repeated)
- Only a happy-path demo, no negative tests  
- Retries/automation amplify the incident (no idempotency or no kill switch)  
- Treating the prompt/documentation as the only enforcement point  
- Metrics that cannot be computed, or that nobody watches  
- Cost, quality and safety split into three voices that contradict each other  

### Handoff line to upstream and downstream
"What this concept page hands over is a gate that can be written into the SOW and an operations guide someone can go on call with; the next note keeps filling in the adjacent capabilities."

## References and sources

- Original synthesis: an engineering checklist for residency/sovereignty on the AI data plane (this note).  
- This knowledge base's note on deployment models.  
- The legal mechanisms for cross-border transfers are interpreted by legal counsel.  
- Reminder: a verbal "we use such-and-such cloud's domestic region" is not evidence; look at the actual resource configuration.
