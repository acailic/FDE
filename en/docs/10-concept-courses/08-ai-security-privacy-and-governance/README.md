<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/README.md sha256:b6b21e15a1e33350314894c42436eea9f4b0dbcfe37b63af00b8c169854901be -->
# AI security, privacy, and governance (concept course)

This directory contains **original concept notes in Chinese**, aimed at security, privacy, identity, and governance gates in FDE delivery. It complements [a close reading of the OWASP LLM application risks Top 10](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md) and [Enterprise SSO and the permission model](../../05-skill-building/enterprise-sso-and-permission-model.md): the close reading and the capability notes lean toward material depth, while this course leans toward conceptual decisions and field talking points. The spoken counterpart is [`docs/09-面试题/08-AI安全隐私与治理/`](../../09-interview-questions/README.md#_8-ai-security-privacy-and-governance) (injection, poisoning, red teaming, PII, GDPR/HIPAA, on-premises deployment, and more).

| # | Title | File |
|------|------|------|
| 01 | Prompt injection and defense | [01 Prompt injection and defense](./01-prompt-injection-and-defense.md) |
| 02 | PII handling and masking | [02 PII handling and masking](./02-pii-handling-and-masking.md) |
| 03 | Differential privacy | [03 Differential privacy](./03-differential-privacy.md) |
| 04 | Audit trails and traceability | [04 Audit trails and traceability](./04-audit-trails-and-traceability.md) |
| 05 | Federated learning | [05 Federated learning](./05-federated-learning.md) |
| 06 | Multi-tenancy and data isolation | [06 Multi-tenancy and data isolation](./06-multi-tenancy-and-data-isolation.md) |
| 07 | Mechanistic interpretability | [07 Mechanistic interpretability](./07-mechanistic-interpretability.md) |
| 08 | AI governance: SOC2 and EU AI Act | [08 AI governance: SOC2 and EU AI Act](./08-ai-governance-soc2-eu-ai-act.md) |
| 09 | Enterprise SSO: SAML and OIDC | [09 Enterprise SSO: SAML and OIDC](./09-enterprise-sso-saml-oidc.md) |
| 10 | RBAC, ABAC and agent runtime identity | [10 RBAC, ABAC and agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md) |
| 11 | Data residency and sovereignty | [11 Data residency and sovereignty](./11-data-residency-and-sovereignty.md) |
| 12 | IAM and least privilege | [12 IAM and least privilege](./12-iam-and-least-privilege.md) |
| 13 | OAuth2, JWT, and service credentials | [13 OAuth2, JWT, and service credentials](./13-oauth2-jwt-and-service-credentials.md) |
| 14 | AI incident response | [14 AI incident response](./14-ai-incident-response.md) |
| 15 | Secrets management | [15 Secrets management](./15-secrets-management.md) |
| 16 | Agent sandboxing and execution isolation | [16 Agent sandboxing and execution isolation](./16-agent-sandboxing-and-execution-isolation.md) |

> All 16 notes have been extended with Gate / Jail / Path Jail and their diagrams; see [32-Agent-Harness open-source practices compared](../02-retrieval-and-agents/32-agent-harness-open-source-comparison.md) for the master comparison table.

## Suggested reading order

1. **Attack surface and data**: 01 → 02 → 15 → 16 → 14  
2. **Identity and isolation**: 09 → 10 → 12 → 13 → 06 → 11  
3. **Governance and advanced topics**: 04 → 08 → 07 → 03 → 05  

## Structure

Every note follows the same seven sections: one-line intuition → Intuition → Worked example → Trade-offs interviewers ask about → How FDEs use this in the field → Related notes in this knowledge base → References and sources.
