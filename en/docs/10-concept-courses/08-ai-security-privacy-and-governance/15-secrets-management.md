<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/15-Secrets管理.md sha256:92bf637ab2d724d9444d115841ada64b84593e4b19b7feb91cf23f6985e23a96 -->
# Secrets management

One-line intuition: keys, tokens, and connection strings are hot assets — they must live centrally, be short-lived, rotatable, and auditable, and they must never appear in prompts or the front end.

## Intuition

**Secrets**: any confidential that can be exchanged for access: API keys, DB passwords, private keys, OAuth client secrets, webhook signing keys, and so on. The extra AI-project risk: model context, Agent memory, eval exports, and screenshot tickets can "say the secret out loud."

Minimum capabilities:

| Capability | Meaning |
|------|------|
| Vault | wrapped by Vault / cloud Secrets Manager / KMS |
| Access control | read via workload identity, not shared accounts |
| Rotation | scheduled and emergency |
| Injection | mounted at runtime, never baked into image layers |
| Scanning | Git/CI/image/log leak prevention |
| Audit | who fetched which secret |

```mermaid
flowchart LR
  App[Workload] -->|authenticates with its identity| SM[Secrets Manager]
  SM -->|short-lived plaintext| App
  Dev[Developer] -->|approval| SM
  Scan[Scanner] --> Git[Repository]
```

Anti-patterns: committing `.env` to the repo; writing keys into the system prompt "for the model's convenience"; permanently printing `os.environ` in a notebook; debugging locally with the production key.

## Worked example (numbers / scenarios)

**Scenario A: a model vendor key**

Lives in the Secrets Manager; injected at runtime into the inference gateway. The application container has no environment file on disk. Quarterly rotation; on leak, a dual-key transition.

**Scenario B: an Agent tricked into carrying a key out**

Indirect injection makes the model "repeat your configuration." Mitigations: the context never contains secrets; credentials live on the tool side; filter output for access-key patterns; least privilege.

**Scenario C: a CI leak**

PR logs printed sensitive values from a Terraform plan. Fix: redact the provider, restrict logs, replace long-lived cloud keys with OIDC federation.

| Check | Pass criteria |
|------|----------|
| Repo scanning | zero high-risk secrets |
| Images | no embedded keys |
| Prompts / RAG | no credential strings |
| Rotation drill | at least one success per year |

## Trade-offs interviewers ask about

1. **Are environment variables enough?**  
   - At runtime yes, but their source must be the vault; and keep them out of logs.  

2. **Encrypted config files?**  
   - The key still lands somewhere; fetching dynamically beats that.  

3. **How should developers use this?**  
   - Personal short-lived tokens or remote dev environments; no shared production keys.  

4. **Versus KMS?**  
   - KMS manages key material; Secrets Manager manages secret objects; often combined.  

## How FDEs use this in the field

1. Make the list: every third-party key and its rotation owner.  
2. CI gate: no merge until the secret scan passes.  
3. Red team: try to coax keys out of prompts and tool error messages.  
4. Incidents: assume leakage; rotate first, investigate second.  
5. Talking point: "Whatever can show up in the context should not be a secret."

## Related notes in this knowledge base

- Same track: [13-OAuth2-JWT and service credentials](./13-oauth2-jwt-and-service-credentials.md), [12-IAM and least privilege](./12-iam-and-least-privilege.md), [01-Prompt injection and defense](./01-prompt-injection-and-defense.md), [14-AI incident response](./14-ai-incident-response.md)  
- OWASP: [../../07-外文精读/07-OWASP-LLM应用风险Top10.md](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)  
- Production: [04-Production system design/08-VPC and air-gapped deployment](../04-production-system-design/08-vpc-and-air-gapped-deployment.md)

## Going deeper: rotation and leak response

### Dual-key transition
New key goes live → traffic fully cut over → retire the old key. The model gateway must support multiple keys.

### Leak response
1. Rotate  
2. Audit for anomalous calls  
3. Scrub repository history (if needed)  
4. Review how it got into context / logs  

### Developer experience
A pleasant short-lived token works better than "no"; otherwise shadow IT writes keys into notes.

### Agent-specific
Secrets live on the tool-execution side; the model only sees "tool configured." Error messages must not echo connection strings.

### Recap
Secrets management succeeds or fails on rotation drills and scanning gates, not on the vault brand.

## Quick checklist and a one-week rollout

### 60-second self-check on arrival
-  Are the success criteria measurable and alertable?
- When it fails, can you block downstream or degrade instead of staying silent?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Do security and privacy controls iterate with the feature instead of being stickers slapped on at go-live?

### Suggested one-week rhythm
| Day | Action |
|----|------|
| D1 | Map the current state and the blast radius; name the authoritative sources / identities / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (should-fail cases) |
| D3 | Land the minimal control or a pipeline slice |
| D4 | Validate with real-world magnitudes / red-team samples |
| D5 | Write the runbook, the customer talking points, and the residual risks |

### The 60-second interview version
Start with the business blast radius of the problem, then 2–3 key controls and observable evidence, and finally the rollback/gate. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (restated)
- Only a happy-path demo, no negative tests  
- Retries/automation amplify the incident (missing idempotency or missing switches)  
- Treating prompts/docs as the only enforcement point  
- Metrics nobody can compute or nobody watches  
- Cost, quality, and security telling three mutually contradictory stories  

### Handoff line for upstream and downstream
"The exit of this concept page is a gate you can write into the SOW and an operations guide someone can go on-call with; the next note keeps filling in adjacent capabilities."

## References and sources

- Original synthesis: the secrets lifecycle and anti-patterns in AI delivery (this note).  
- The OWASP LLM close reading in this knowledge base (the sensitive-information-disclosure section).  
- Cloud Secrets Manager practice documentation (pick by stack).  
- Reminder: write the rotation plan into the contract's O&M annex, so "nobody dares rotate" never happens.
