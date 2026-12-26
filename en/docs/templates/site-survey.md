<!-- en-source: docs/templates/现场勘察SiteSurvey.md sha256:eb31abfab86f4d7545c6187cce2ddd0ad23c7883db617190928f8f750e1f03df -->
# Site survey: [customer] - [project]

> The "ground-truth document" to complete within 1–2 weeks of arriving on site. The earlier you write it down clearly, the fewer week-10 blow-ups.  
> See also: [Enterprise networks in plain language](../05-skill-building/plain-language-enterprise-network-and-private-connectivity.md), [SSO](../05-skill-building/enterprise-sso-and-permission-model.md).

**Date:** YYYY-MM-DD  
**Lead FDE:**  
**Participants:**  
**Classification / sharing scope:**  

---

## 1. Data landscape (ground truth)

| Item | Notes |
|----|------|
| Source systems | (SQL Server / SAP / SharePoint / object storage...) |
| Volume and growth | |
| Residency and sovereignty | |
| Structured vs unstructured ratio | |
| Known quality issues | (missing primary keys, no timestamps, scanned documents...) |
| Official metric definitions / metric dictionary in place | |

**Sampling plan:** Which tables/directories have you looked at? Which have you not?

---

## 2. Technical and security constraints

| Item | Notes | Blocking? |
|----|------|--------|
| Identity (IdP, protocols, group source) | | |
| Network (public internet / dedicated line / Private Link / air-gapped) | | |
| Outbound allowlist | | |
| VPC SC / equivalent isolation | | |
| Keys and HSM | | |
| Log egress rules | | |
| Model vendor / sub-processors approved | | |

---

## 3. Organization and access

| Role | Person | Can grant permissions/data? | Attitude |
|------|-----|------------------|------|
| Sponsor | | | |
| IT/security | | | |
| Data owner | | | |
| End-user representative | | | |

**Accounts and environments:** Are dev/staging/production separated? Who requests them, and for how long?

---

## 4. Delta (gaps)

| Product out of the box | Customer reality | Proposed glue | Effort gut feel |
|----------|----------|----------|------------|
| | | | S/M/L |

---

## 5. Quick wins this week (Week 1–2)

- Goal:  
- Success criteria:  
- Demo audience:  

---

## 6. Risk register (first draft)

| ID | Risk | Early signal | Mitigation |
|----|------|----------|------|
| | | | |

---

## 7. Photos / appendix links

- Architecture whiteboard photo:  
- Network diagram:  
- Note on areas where photography is prohibited:  

---

## 8. Distribution and confirmation

- [ ] Sent to the customer's technical owner  
- [ ] Points of dispute flagged  
- [ ] Linked to problem statement v0  
