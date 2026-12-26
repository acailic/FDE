<!-- en-source: docs/05-能力补强/企业网络与私有连接白话.md sha256:a6c4e89212c522a1537da45240da93b35fac2ccf8e25ba5e3d7e5cfae2eabf69 -->
# Enterprise networking and private connectivity in plain language

Customers often say: "Data can't leave our network / we need a dedicated line / we need private deployment." This note helps the FDE **translate vague compliance language into concrete options** and collaborate with cloud/network/security engineers — the goal is not a networking certification, but **asking the right questions, drawing the right diagram, and driving written decisions**.

Related: [Enterprise SSO and permissions](./enterprise-sso-and-permission-model.md), [Air-gapped and tactical edge](./air-gap-and-tactical-edge-deployment.md), [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md), [GCP cloud architecture](./gcp-cloud-architecture-and-infrastructure.md).

---

## 1. First unpack the three meanings of "can't go out"

The same sentence can hide completely different solutions:

| What the customer means by "can't go out" | Actual meaning | Common technical/contractual means |
|--------------------|----------|-------------------|
| Traffic doesn't traverse the public internet | Link isolation | VPC, private link, dedicated line, dedicated regions |
| Data must not be trained on or retained by the model vendor | Data processing terms | Zero data retention, enterprise agreements, dedicated endpoints |
| Data must not leave a given country / data center | Residency and sovereignty | Region locking, local deployment, air-gapping |

**During discovery, pin down which one it is (or which combination)** before discussing architecture. Put it in the decision memo to avoid verbal misunderstandings.

---

## 2. Common requirements and how to meet them

| What the customer says | Likely real need | Common means | FDE watch-out |
|------------|--------------|----------|----------|
| Can't touch the public internet | Traffic bypasses the public internet | Resources inside a VPC, Private Link, dedicated line | Draw separately where model inference happens |
| Can't go to third parties | Ban external model vendors or ban training | Local/dedicated models, or contracts + technical controls | Does "third party" include logging and outsourced labeling? |
| Fixed egress | Firewall allowlisting | NAT with fixed IPs / egress gateway | Needs ops cooperation for requests and change windows |
| Wants a dedicated cloud | Strong isolation | Vendor dedicated regions / private deployment suites | Spell out version lag and patching responsibility |
| Wants to audit everything | Traceability | Centralized logs, immutable storage, records chained by ticket ID | Do prompts contain PII? |
| Wants a dedicated line | Stable low latency or compliance | Interconnect / ExpressRoute, etc. | Lead time is often weeks — don't promise next week |

---

## 3. Typical topology for an AI application

```text
User → Enterprise SSO → AI app (VPC)
              → vector DB/DB (VPC)
              → tools/business APIs (VPC or private link)
              → model inference (pick one of three, write it into the design):
                    A) private model in the same VPC/data center
                    B) over private link to a vendor dedicated endpoint
                    C) controlled egress to a public API (contract + DLP + fixed egress)
```

### At minimum, mark in the design doc

1. The chosen inference path (A/B/C)  
2. Data residency region  
3. Where logs land and how long they are kept  
4. Secrets and where the KMS lives  
5. Whether the degraded failure mode still meets residency (e.g. degrading to "retrieval only, no generation")  

---

## 4. How to ask questions in a network/security meeting

Run it as a meeting about options, not a meeting where you get vetoed:

1. Which data categories may egress to the model vendor? Give 3 example fields  
2. Is egress banned outright, or allowed with DLP/masking?  
3. Must DNS and mirror sources stay on the internal network?  
4. Is there already budget and a ticket for Private Link / a dedicated line?  
5. Who issues certificates and PKI?  
6. What are the production change windows and rollback requirements?  

Output: **a one-page topology + a list of open questions + who needs to decide**.

---

## 5. FDE checklist

### Data and compliance

- [ ] Data classification: public / internal / confidential / restricted  
- [ ] The three meanings of "can't go out" clarified in writing  
- [ ] Which categories may go to the model vendor; whether training is banned  
- [ ] The vendor's subprocessor list has cleared legal review  

### Operations and secrets

- [ ] Where logs are stored, how long they are kept, who can query them  
- [ ] Where secrets are rotated; whether any ever entered the repo  
- [ ] Whether images and package sources are internalized  

### Resilience

- [ ] The degraded failure path is still compliant  
- [ ] Rollback doesn't depend on "temporarily opening up the public internet"  

---

## 6. The "private deployment" decision

Work through the [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md):

Many compliance requirements can be met with **RAG + a gateway + log controls + enterprise contracts + region locking** — you don't have to jump straight to private-deploying the whole stack.

| Option | Strengths | Cost |
|------|------|------|
| Public API + strong contract/gateway | Fast, newest models | Egress negotiations with legal |
| Dedicated endpoint / VPC integration | Balanced | Vendor and network dependencies |
| Local/private models | Strong residency | Operations, hardware, quality and versions |
| Air-gapped | Strongest isolation | Delivery and sync are extremely heavy; see the air-gap note |

**Write down the trade-offs**: cost, time-to-value, quality, who owns operations, upgrade frequency — let the sponsor pick the option instead of engineering silently carrying the heaviest one.

---

## 7. Mini scenario exercise

**Scenario**: the customer says "data can't leave our network, but we want your strongest cloud model, and the demo is next week."

**Reference decomposition**:

1. Clarify whether "can't go out" means link isolation, training, or cross-border transfer  
2. If they only mean "no training" → negotiate dedicated endpoints and contracts; draw controlled egress  
3. If all egress is truly banned → local models, or shrink the demo to masked sample data + be honest about the gap  
4. Refuse the impossible triangle of "air-gapped and strongest cloud model and next week"; hand over an options memo  

---

## 8. Do this right after reading

- [ ] Use this note's tables to translate your current project's networking requirements  
- [ ] Draw the A/B/C inference path diagram and mark residency  
- [ ] List the 5 questions you'll ask security  

## References and sources

This note is an original plain-language piece; implementation details defer to the customer's cloud vendor and security baseline documentation.
