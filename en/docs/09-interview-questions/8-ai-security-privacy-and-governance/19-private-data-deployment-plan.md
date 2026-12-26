<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/19.数据私有化部署方案.md sha256:9806f0a38f43584efc000270271381d2a5a5a488496c2318ee4636e1f5524abc -->
# Private data deployment plan (complete translation of the original: nothing omitted, nothing left out)
The customer says: “Our data cannot leave our environment.” Walk me through the deployment options and what each one actually achieves.

To four different stakeholders, “our data cannot leave our environment” means four completely different things. The FDE's core skill is decomposing that vague demand into real requirements, and knowing exactly which deployment tier each real requirement maps to.



---
### Question 19
The customer says: “Our data cannot leave our environment.” Walk me through the deployment options and what each one actually achieves.


**TL;DR:**
Decompose “our data cannot leave our environment” into four kinds of demands: data residency, tenant isolation, network boundary, and provider trust; then match the real requirement to the cheapest of the four tiers below: a governed SaaS API, region-locked deployment, deployment into the customer's own cloud, or on-prem/air-gapped offline deployment. First ask which regulation or contract clause drives the requirement: in a GDPR scenario, Tier 2 plus a data processing agreement (DPA) usually satisfies it; but for ITAR or classified work, Tier 4 is mandatory. Classify by data instead of choosing one deployment mode across the board, and put the costs on the table explicitly.

---
## How to think about it
Do not accept the sentence at face value — decompose it. “Data cannot flow out” can mean:
- Data residency (restricted to a jurisdiction)
- Tenant isolation (no shared infrastructure with other customers)
- Network boundary (no data leaving over the public internet)
- Provider trust (no third party may ever see the plaintext)

Each demand maps to a different deployment tier, with enormous differences in cost and capability loss. The FDE's job is to match the real requirement (mostly regulatory, sometimes just management's risk appetite) to the **cheapest deployment tier that still satisfies it**.

## How to build the strong answer
Lay out the full spectrum of options first, then negotiate the right position with the customer.

```mermaid
flowchart LR
    A["Tier 1<br/>SaaS API + governance<br/>ZDR zero data retention, DPA data processing agreement"] --> B["Tier 2<br/>region lock + data residency"]
    B --> C["Tier 3<br/>customer's own cloud<br/>Bedrock/Azure, inside the customer's tenant"]
    C --> D["Tier 4<br/>on-prem / air-gapped offline open-weight models"]

    noteTop["Newest model versions, zero ops burden"]
    noteBottom["The only tier where no third party can ever see plaintext"]
    noteRight["Cost and ops effort rise<br/>model capability and version freshness fall"]

    %% dashed annotations
    A -.-> noteTop -.-> D
    D -.-> noteBottom -.-> noteRight

    %% highlight style (Tier 3 blue fill)
    classDef tier3 fill:#e6f0ff,stroke:#4477bb,stroke-width:2px
    class C tier3
```




> Diagram notes:
> Tier 1: a governed SaaS API → Tier 2: region lock + data residency → Tier 3: the customer's own cloud (Bedrock/Azure, running in the customer's own tenant) → Tier 4: on-prem/air-gapped offline deployment, open-weight models
> Moving right: cost and ops effort rise; model capability and version freshness fall
> Tier 3 (highlighted blue) is the workhorse for banking and healthcare: “our tenant, our keys, no public internet,” while still getting models close to the frontier.

The tiers differ enormously in cost and capability; make the gap concrete. Only by spelling out the cost difference between what the customer wants and what is **actually required** does the decomposition become valuable.
- Tier 1: a few cents per call, models usable the same day, zero ops burden
- Tier 4: serving a 70B-class model takes hundreds of thousands of dollars in GPU hardware plus an MLOps team you have to staff; capability trails the newest frontier APIs by 6–12 months; cost per unit of work easily lands 2–3 orders of magnitude higher, with clearly weaker model capability.

The gap is exactly why we decompose the requirement:

If “data cannot leave the environment” is at bottom just a GDPR data residency requirement, Tier 2 plus a data processing agreement (DPA) satisfies it at near-Tier-1 cost; jumping straight to Tier 4 without thinking burns a year and a huge budget over-satisfying a requirement that a region selection and a contract could meet.

Conversely, if the requirement traces back to ITAR or classified work, only Tier 4 is lawful, and no amount of Tier 1 savings makes it worth considering.

Putting each tier's cost on the table turns “which option do we want,” a matter of preference, into an engineering question the customer can decide rationally.

### Tier 1: a governed SaaS API
Enterprise agreements (the provider is forbidden to train on customer data), TLS for the full transport path, encryption at rest, optional zero data retention. You get the newest models with zero infrastructure burden on the customer. For customers whose objection is mostly a matter of reassurance, a clearly explained data-flow diagram is enough to put them at ease.

### Tier 2: region-locked processing
Inference and data storage are pinned to a specified jurisdiction (EU endpoints, in-region cloud deployments), delivering data residency.

The key question that proves whether this is real: can support and operations staff in other jurisdictions access the data? Data at rest in Frankfurt that an engineer in California can read is a cross-border transfer, and a rigorous DPO will catch the risk. Always get the provider's answer in writing.

### Tier 3: deployment into the customer's own cloud
Model serving runs inside the customer's own cloud tenant: Azure OpenAI deployed on the customer's own subscription, Claude via Bedrock in the customer's AWS account, or the equivalent on GCP Vertex. Prompts never pass through provider infrastructure; traffic flows over private connectivity (PrivateLink-style dedicated lines).

This is the workhorse for banking and healthcare: no public internet, a dedicated tenant, keys held by us, with model capability close to the frontier.

The cost: new model versions arrive later than on the provider's native API; capacity planning becomes the customer's own responsibility; operational complexity rises noticeably.

### Tier 4: on-prem / air-gapped offline open-weight models
Models are deployed on hardware fully controlled by the customer (open models like Llama, or licensed near-frontier models), with no external network connectivity at all.
This is the only option that genuinely delivers “no third party can ever see the plaintext data”.

Be honest about its real cost: a 70B-class deployment means a GPU cluster worth hundreds of thousands of dollars (or reserved capacity of the same size) plus an MLOps team that did not exist before; capability trails frontier APIs by 6–12 months; security updates, evaluations, and vulnerability patches are all on you; in an air-gapped offline environment, security patches can only be applied through a manual process, not pulled automatically.

Then a move that is very useful in negotiation: **classify the data, don't grade the deployment one-size-fits-all**.

Two things can run in parallel: a pilot on non-sensitive internal documents using Tier 2 or Tier 3, while an architecture review proceeds for the sensitive data. Most “the data absolutely cannot leave, non-negotiable” positions soften once the requirement is decomposed properly and the people who actually own compliance review are brought in.

Ask the question that cuts to the core early: “Which regulation or contract clause is this requirement from?”

If the answer is GDPR, Tier 2 plus a DPA is usually enough; if it is ITAR or classified work, only Tier 4 will do — don't waste time trying other paths.

---
## Follow-up questions interviewers will most likely ask
- The customer demands Tier 4, but they have no machine learning team. Do you take the deal?
Lay out the full cost honestly, propose starting at Tier 3, and keep a contractual path to upgrade to Tier 4 later; take the order while hiding the risk and in month four their unmaintained operations become your incident. The point this role-play tests is whether you can candidly flag deal risk.
- As you move down the tiers, which capabilities degrade?
Model quality, model freshness, hosted guardrail capability, usage analytics, and elastic scaling all decline. Before locking in a tier, always re-run the customer's eval set on the Tier 3 and Tier 4 models; the capability gap is measurable.
- In Tier 3, where do embeddings and logs live?
Inside the same security boundary as the raw data. The vector store and application logs must obey the residency rules too; locking down only the inference traffic while shipping logs to a US observability SaaS is a design that will not pass compliance review.

## Common pitfalls
1. Hearing “data cannot flow out” and quoting an on-prem proposal straight away: over-designing because of a subjective customer concern, wasting 6 months, with the project often dying over cost in the end.
2. The opposite extreme: ignoring the requirement and breezing “everyone just uses the SaaS API” without decomposing it; if the requirement comes from a mandatory regulation, no amount of architecture diagrams helps.
3. Ignoring secondary data flows: logs, embeddings, evaluation traffic, support tickets — the vast majority of residency compliance schemes leak in exactly these places.
4. Quoting a deployment tier without mentioning cost and capability loss. Engineers who surface the trade-offs proactively are far more persuasive with the CISO.

---

Tier 3 has a residency leak point most designs miss: the control plane. Inference may run in the customer's tenant, but telemetry, autoscaling signals, and sometimes the orchestration layer itself call back to the provider's region. “Inference runs in our cloud” does not equal “no data ever leaves our cloud,” and a rigorous reviewer will always ask what the management plane sends back out.




I watched a design die exactly here, and it stuck with me: inference genuinely ran in the customer's tenant, but the model gateway sent per-request metadata to an analytics endpoint in the US. Observability data and control-plane egress must be locked down together; otherwise, at the metadata level, Tier 3 is actually no different from Tier 1.
