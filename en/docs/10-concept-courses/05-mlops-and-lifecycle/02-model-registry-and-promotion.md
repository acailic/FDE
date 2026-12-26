<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/02-模型注册与晋级.md sha256:0b70974d69bd3a371ab7b581c5aec3be399e1fd804cf732e325383ed98cbd325 -->
# Model registry and promotion

One-line intuition: the registry is a model's "ID card and household registration"; promotion is controlled release through "dev → staging → production" — dropping straight onto live traffic from a laptop is forbidden.

## Intuition

The **model registry** turns "deployable artifacts" into first-class citizens: version numbers, metrics, lineage, approval status, and the artifacts they point to (weights, adapters, prompt packages, index handles).

**Promotion** is a state machine, not `cp model.bin /prod`.

| State (illustrative) | Meaning | Who can move it |
|--------------|------|--------|
| `Registered` | training/export complete, metadata present | training pipeline |
| `Staging` | passed the offline gates, ready for shadow/canary | CI + review |
| `Production` | live default or traffic bucket | change approval |
| `Archived` | rollback reference, no longer takes new traffic | ops |

In LLM delivery, "the model" is often a composite:

```text
ModelVersion =
  foundation_model_id + revision
  + LoRA/adapter_hash (optional)
  + prompt_template_version
  + tool_schema_version
  + retrieval_index_version (if bound)
  + eval_report_uri
```

Miss any field, and when something breaks you cannot answer: "which version broke last Wednesday?"

```mermaid
stateDiagram-v2
  [*] --> Registered
  Registered --> Staging: offline eval passed
  Staging --> Production: canary/approval passed
  Production --> Archived: superseded by a new version
  Staging --> Archived: gate failed or abandoned
  Production --> Staging: rollback candidate (optional)
```

## Worked example (numbers/scenarios)

**Scenario A: classic classification + feature pipeline**

A data scientist hands over `fraud_v3`. The registry entry contains: a training data snapshot ID, feature view version, AUC/recall, fairness slices, and the container image digest. Promotion rules: Staging requires AUC ≥0.92 with no recall regression in the high-value customer segment; Production requires a canary at 5% of traffic for 48h with no cost/latency red flags.

**Scenario B: the "system version" of an enterprise RAG**

The customer thinks "the GPT was swapped"; what you actually promoted is:

| Component | Old | New | Same promotion? |
|------|----|----|----------------|
| Chat model | vendor-A@2025-01 | vendor-A@2025-03 | yes |
| Prompt package | prompts@1.4 | prompts@1.5 | yes |
| Index | idx@2026-03-01 | unchanged | no (decoupled) |

Principle: **decouple promotions wherever they can be decoupled**; strongly coupled pieces (e.g. "the prompt assumes a tool field") ship as the same release bundle.

**Scenario C: a 12-minute rollback**

The production JSON breakage rate spikes. Runbook: switch routing from `Production: bundle-17` back to `bundle-16` (in the registry it is still a `Production` candidate, or `Archived` and hot-swappable). Without a registry, the team goes digging through object storage for "the file that is probably from last week" — that is the ROI of registration.

## Trade-offs interviewers ask about

1. **One registry for everything vs separate stores for prompts/indexes**  
   - A unified entry point helps auditing; separate stores allow independent cadences. Compromise: unified "Release Bundle" metadata, with the underlying storage kept separate.

2. **Semantic versioning vs monotonic build numbers**  
   - SemVer is friendly to people; build/digest is honest to machines. Communicate SemVer externally; treat the digest as the source of truth internally.

3. **Automatic promotion vs human approval**  
   - Low-risk, reversible, canaried → automatic; high-risk (payments, medical advice, permissions) → human in the loop.

4. **Registering weight files vs registering only the vendor model id**  
   - SaaS LLMs often ship no weights; you still register **model id + date/revision + a compatibility test report**.

## How FDEs use this in the field

- **Week one**: enforce "nothing enters staging without a registry entry"; models on shared drives are banned.  
- **Minimum fields**: version, creator, eval link, dependency versions, approver, rollback target.  
- **Permissions**: whoever can mark `Production` is separated from whoever can train (separation of duties).  
- **Customer demos**: showing "one click back to the old bundle" builds more trust than showing accuracy.  
- **Cloud alignment**: GCP Vertex Model Registry or a self-built artifact store both work; what matters is the process, not the brand. See [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md).

## Related notes in this knowledge base

- Same track: [03-Model CI/CD](./03-model-ci-cd.md), [06-Model versioning and migration](./06-model-versioning-and-migration.md), [07-Eval regression suites and CI gates](./07-eval-regression-suites-and-ci-gates.md)  
- Production: [From POC to production](../04-production-system-design/01-from-poc-to-production.md), [AB/canary/shadow testing](../03-evaluation-and-ml-fundamentals/10-ab-canary-shadow-testing.md)  
- In production: [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

## Recap

The registry answers "what is it"; promotion answers "what entitles it to go live". For an FDE, folding the composite system (model + prompt + tools + index) into a rollback-able bundle matters more than arguing MLflow vs a homegrown table. The next note embeds promotion in CI/CD.


## Going deeper: how to split a release bundle

### Promote bound together
- Prompt template + tool JSON schema (strongly coupled)
- Foundation revision + the LoRA trained on that foundation
- Constrained decoding grammar and the post-processing version

### Keep decoupled
- Vector index rebuilds (can roll independently)
- Pure presentation-layer copy
- Rate-limit numbers (config center)

### Approval and audit fields
At minimum, record: requester, approver, eval report URI, risk level, rollback target version, and change window. In a customer security review these fields are more useful than "we are careful".

### Field checklist
- [ ] The Staging/Production state machine is enforced in tooling, not by word of mouth
- [ ] The digest/bundle id that production points to can be queried in one click
- [ ] Rollback drill records (time, operator, blast radius)
- [ ] Prompt/model/index versions stamped onto every request log
- [ ] Permissions: a training account cannot mark Production on its own

### Common misconceptions
Treating a pickle exported from a notebook as registration; registering weights but not prompts; overwriting production in place so rollback becomes impossible.

## References and sources

- Original synthesis: a registry/promotion state machine and LLM bundle practices for FDEs.  
- Common MLOps-community practice around Model Registry and training-serving skew.  
- Cloud vendors' Model Registry documentation (concept level; implementation follows the customer's stack).  
- The rollback and change entries in this knowledge base's productionization checklist.
