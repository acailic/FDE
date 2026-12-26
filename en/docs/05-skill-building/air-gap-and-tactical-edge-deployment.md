<!-- en-source: docs/05-能力补强/气隙与战术边缘部署.md sha256:4fe2eb8be1ea729712ca206f68d4252388ff42e15acdaf468cb9fc4985f67963 -->
# Air-gapped and tactical edge deployment

> Adapted and expanded from Awesome FDE, "Air-Gapped & Tactical Edge".  
> The hardest forward-deployed work happens where the internet cannot reach: classified compartments, ships, forward operating bases, offline production lines, tightly regulated on-prem enclaves. The standard cloud playbook breaks down — you have to **ship the platform in**.

Related: [Enterprise networking in plain language](./plain-language-enterprise-network-and-private-connectivity.md), [GCP architecture](./gcp-cloud-architecture-and-infrastructure.md), [Productionization checklist](../03-ai-in-production/productionization-checklist.md).

---

## 1. When you are truly doing air-gapped / edge

| Signal | What it means |
|------|------|
| Hosts cannot reach public package sources | Internal mirrors are mandatory |
| Model weights cannot be pulled over the Internet | Physical delivery + verification |
| Cross-classification transfers require approval | CDS / data diode cycles are measured in months |
| "Let's just run it on-prem for now" | May be deep distrust of the cloud — write the constraints down |

**Ask these in discovery week 1**: classification, accreditation path, delivery method, who signs off. Finding out in week 12 is a project incident.

---

## 2. Compliance foundations (before writing code)

| Concept | Meaning (brief) |
|------|----------------|
| **ATO** | An authorizing official permits the system to run on their network; usually via NIST RMF, can take 6–18 months |
| **DoD Impact Levels** | IL2–IL6, determine the cloud and network enclave |
| **FedRAMP** | Federal civilian; many GenAI offerings are only Moderate — may be a hard blocker |
| **STIG** | Hardening checklists; non-compliant CI artifacts will not pass an ATO |
| **ITAR / EAR** | Export controls; the weights themselves may be controlled |
| **CMMC 2.0** | Defense contractor certification; in practice usually aligned to NIST SP 800-171 |

Domestic tightly regulated / private-network customers may not use these acronyms, but the **equivalent questions** are the same: who accredits, what baseline, how it is audited, how it is patched.

---

## 3. Offline model weights and package mirrors

| Item | Approach |
|----|------|
| Weights | Encrypted media; SHA-256; prefer safetensors |
| Provenance | Origin, license, training-data evidence |
| Package mirrors | Internal PyPI/npm/APT; public installs forbidden |
| CVEs | Trivy/Grype + offline NVD; scan before admission |

"We downloaded it from HuggingFace" — usually not an acceptable answer in an audit.

---

## 4. Hardened containers and the supply chain

- Customer-designated sources (e.g. Iron Bank) first  
- Harbor + Cosign signing; Kyverno/OPA rejects unsigned images  
- distroless / chainguard base images  
- SBOMs and reproducible builds (as the customer requires)  

---

## 5. Cross-domain and synchronization

| Pattern | Purpose |
|------|------|
| Data diode | Physically one-way (weights in / telemetry out) |
| CDS | Cross-classification; approval can take months — put it on the plan during discovery |
| Manifest-based sync | Signed manifests + human sign-off + audit; no sneaky background syncing |
| Outbound DLP | Scrub PII/coordinates/sensitive keywords before data reaches the lower side |

---

## 6. Edge runtimes

| Component | Purpose |
|------|------|
| K3s / MicroK8s / k0s | Lightweight K8s that survives disconnection |
| Distributed Cloud / bare-metal distributions | Managed-like experience inside the data center |
| Ollama / vLLM / llama.cpp / TensorRT-LLM | Local inference |
| Fluent Bit + local WAL | Cache while offline, forward once connected |

**Capacity planning**: quantify models, context length, concurrency — edge hardware is usually the bottleneck, not "adding one more agent".

---

## 7. Air-gap-specific failure modes

| Failure | Mitigation |
|------|------|
| Clock drift | Chrony/PTP on day one |
| Certificate rotation | PKI inside the enclave |
| Secrets | Vault+HSM or SOPS |
| First boot | Signed sneakernet ISO, designed in week 1 |
| Patch lag | Manifest-based patch trains + windows |
| "Just plug in a network cable for now" | Forbidden in writing; violations are audited |

---

## 8. The FDE 12-week cadence (illustrative)

| Phase | Focus |
|------|------|
| W1–2 | Classification, ATO/baseline, delivery path, hardware inventory |
| W3–4 | Mirrors and weights on site, verification, PKI/time |
| W5–8 | Application deployment, offline evals, red team |
| W9–10 | Training, runbooks, on-call |
| W11–12 | Gates, sign-off materials, known limitations |

Network and accreditation delays are outside your control — **build explicit buffer into the schedule**.

---

## 9. Recommended resources

| Resource | Link |
|------|------|
| DoD Platform One | https://p1.dso.mil/ |
| NIST SP 800-171 | https://csrc.nist.gov/pubs/sp/800/171/r2/final |
| DevSecOps Reference | https://public.cyber.mil/devsecops/ |
| Sigstore | https://www.sigstore.dev/ |
| K3s Air-Gap | https://docs.k3s.io/installation/airgap |
| Anduril Lattice | https://www.anduril.com/lattice/ |

---

## 10. Do this right after reading

- [ ] Answer on one page: classification? delivery? mirrors? PKI? patching?  
- [ ] List the 5 things that would fail outright under the cloud playbook  
- [ ] Put CDS/data diode cycles into the risk register  

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Awesome FDE — Air-Gapped | Curated digest | Chinese expansion |
| Public documents in the table above | — | Further reading |
