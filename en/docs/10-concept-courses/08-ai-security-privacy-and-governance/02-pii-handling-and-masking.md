<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/02-PII处理与脱敏.md sha256:c076122137f9deab12d976a79b04c3578aab98f06442ffe45384a74c11cebc9d -->
# PII handling and masking

One-sentence intuition: PII is not "having a privacy policy is enough" — you must identify, classify, minimize, mask/encrypt, and keep the paths into models and logs auditable.

## Intuition

**PII (Personally Identifiable Information)** identifies a person directly or indirectly: name, ID numbers, phone, email, precise location, face, and so on. Enterprises often extend the scope to **sensitive personal data** (health, finance) and **trade secrets**.

The processing chain:

| Step | Action |
|------|------|
| Discovery | Scan corpora, logs, training sets, prompt caches |
| Classification | Levels (public / internal / confidential / restricted) and regulatory labels |
| Minimization | Don't collect what you can avoid; aggregate instead of keeping row-level detail |
| Masking | Masking, hashing, tokenization, generalization, synthetic replacement |
| Purpose limitation | Training / eval / retrieval / support routing each get different policies |
| Retention | TTL, right to deletion, right-to-be-forgotten process |

```mermaid
flowchart LR
  Raw[Raw data] --> D[Discovery and classification]
  D --> M[Minimization]
  M --> T{Purpose}
  T -->|Retrieval| Tok[Tokenization + ACL]
  T -->|Logs| Mask[Masking]
  T -->|Training| Syn[Masked or synthetic]
```

**Masking is not anonymization**: reversible tokenization makes support lookups easy; true anonymity is hard and conflicts with utility. Choose the threat model before choosing the technique (insider misuse, outsourcing, model vendors, log leaks).

## Worked example (numbers and scenarios)

**Scenario A: support conversations into RAG**

- Before ingestion: mask phone numbers `138****5678`; keep ID numbers out of the index  
- Tokenize ticket numbers, with a reversible mapping in the support system  
- Build eval sets from synthetic conversations; never ship production data as-is  

**Scenario B: logs full of PII**

Model debugging dumped full prompts, including ID card numbers, into ELK. Incident response: narrow access, rotate credentials, purge the indexes, change the sampling log policy (a structured field whitelist).

**Scenario C: third-party model APIs**

Dual controls, contractual and technical: zero retention, regional endpoints, a DPA; still minimize prompts — vendor promises are not the only control.

| Technique | Reversible | Applies to |
|------|------|------|
| Masking | No | Display / logs |
| Hashing (salted) | No | Joining the same person without storing plaintext |
| Format-preserving tokenization | Yes (via a vault) | When data must flow back to the business |
| Generalization (city level) | No | Analytics |

## Trade-offs interviewers ask about

1. **Does encrypting everything equal compliance?**  
   - Encryption covers the confidentiality layer; purpose limitation, consent, deletion, and access control are still required.  

2. **Is automatic NER scrubbing of PII reliable?**  
   - As an aid, yes; highly sensitive domains need rules + models + sampling audits, with an accepted miss budget.  

3. **What about differential privacy?**  
   - Suited to statistical release / some training; not a silver bullet for masking conversations. See the next note.  

4. **An employee fine-tuned on production emails?**  
   - A classic violation path; training data needs access gating.  

## How FDEs use this in the field

1. Data map: which systems and AI paths PII appears in.  
2. Classification labels go into metadata; RAG permissions and residency depend on them.  
3. Default: production logs contain no full raw prompts, or only pass through a masking pipeline.  
4. Before customer legal / security reviews, prepare a "data-flow diagram + masking notes".  
5. Talking point: "Every field entering the model needs a purpose and a level."

## Related notes in this knowledge base

- Same track: [03-Differential privacy](./03-differential-privacy.md), [11-Data residency and sovereignty](./11-data-residency-and-sovereignty.md), [04-Audit trails and traceability](./04-audit-trails-and-traceability.md), [15-Secrets management](./15-secrets-management.md)  
- OWASP: [../../07-外文精读/07-OWASP-LLM应用风险Top10.md](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)  
- Permissioned RAG: [02-Retrieval and Agents/18-Permission-aware RAG](../02-retrieval-and-agents/18-permission-aware-rag.md)

## Going deeper: the purpose matrix and the right to deletion

### Purpose × control matrix
| Purpose | Plaintext? | Controls |
|------|--------|------|
| Live support screen | Partial | Masking + ticket permissions |
| RAG index | Ideally no | Tokenize / strip |
| Model training | No | Mask / synthesize / refuse |
| Debug logs | No | Sampling + field whitelist |

### Right to be forgotten and correction
When users exercise deletion: are index chunks, backups, eval sets, and fine-tuning corpora covered? The process needs a checklist and an SLA.

### Vendor data flows
DPAs, sub-processors, retention periods, regions — cross-reference the residency note.

### Over-masking
Over-masking leaves support unable to verify a caller's identity; token-vault availability goes into the SLO.

### Recap
PII work is a data map plus a purpose matrix; technical masking is only one cell of it.

## Quick checklist and a one-week rollout

### 60-second self-check when you arrive
- Are success criteria measurable and alertable?
- On failure, can you block downstream or degrade instead of failing silently?
- Do key artifacts have a clear owner and a version?
- Is there a demonstrable rollback / rerun path?
- Are security and privacy controls shipped in the same iteration as the feature, rather than stickers at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the authoritative sources / identity / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Implement the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer talking points, and open risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally rollback / gating. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (stressed again)
- Only happy-path demos, no negative tests  
- Retries / automation amplifying incidents (missing idempotency or a kill switch)  
- Treating prompts / documents as the only enforcement point  
- Metrics that cannot be computed or that nobody watches  
- Cost, quality, and security as three mutually contradictory voices  

### Handoff line to upstream and downstream
"The exit from this concept note is a gate that can be written into an SOW and an operations manual someone can go on call with; the next note continues to fill in adjacent capabilities."

## References and sources

- Original synthesis: Making PII discovery-classification-minimization-masking work on AI paths (this note).  
- Concept-level coverage of national privacy laws (GDPR / PIPL etc.; defer to legal interpretation).  
- The data-related risks in this knowledge base's close reading of OWASP LLM.  
- Reminder: the FDE gives technical solutions, not legal opinions; escalate to legal / the DPO.
