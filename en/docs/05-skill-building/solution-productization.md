<!-- en-source: docs/05-能力补强/解决方案产品化.md sha256:3ac8d24ac37d326b567fefd265b77b020e1a2490a079889edb756e5ec2af18cd -->
# Solution productization (Packaging)

If forward-deployed success cannot be replicated, neither the company nor the customer is sustainable: you become "the only person who can fix it", sales cannot scale, and the product never gets a real signal. This note covers how to harvest a one-off project into a **sellable, deliverable, upgradeable solution package**.

Connects to: [the competency model](../01-understanding-the-role/capability-model-and-growth-path.md), [the Review stage](../02-delivery-methodology/discover-design-deploy-review.md), [change management](./change-management-and-training-design.md).

---

## 1. Why productize

| Symptoms of not productizing | Consequences |
|----------------|------|
| Every customer starts discovery from zero, with zero documentation | Delivery timelines and gross margin go out of control |
| Knowledge lives in the hero's head | A vacation or resignation becomes an incident |
| Custom branches fork without end | No way to upgrade; security patches fall behind |
| Field insights never flow back | The core product is forever one step behind the customer |
| Sales promises "we can do anything" | Scope explodes, brand overdrawn |

**Productization is not "stop customizing"** — it means: the standard path covers 80%, customization goes through configuration/plugins, and extreme requirements go through upcharges and scheduling.

---

## 2. What "packaged" means

| Dimension | Project mode (unpackaged) | Productized solution |
|------|----------------|----------------|
| Scope | Negotiated from zero every time | Standard scope, exclusions, upcharge menu |
| Deliverables | One person's brain + chat logs | Templates, scripts/IaC, docs, training, evals |
| Evaluation | Ad hoc demo questions | Seed golden set + rubric + pass bar |
| People | Depends on the hero | A number two can deliver from the manual |
| Security answers | Rewritten every time | Standard data flow diagram + FAQ |
| Feedback | Scattered across chats | Structured requirements into the product backlog |
| Commercial | Cannot say what is being sold | Package name, tiers, one-page customer story |

### Maturity ladder (self-assessment)

| Level | State | Marks |
|------|------|------|
| L0 | One-off project | Only a code repository |
| L1 | Retellable | Has a README + problem statement template |
| L2 | Handoffable | Has runbooks, training, eval seeds |
| L3 | Resellable | Has applies/does-not-apply, a standard SOW attachment, reuse at a second customer |
| L4 | Productizable feedback loop | Configurable extension points + a formal product requirement has been chartered |

Personal goal for an FDE: push every successful pilot to at least **L2**; aim for **L3** on strategic solutions.

---

## 3. From pilot to solution package: six steps

```mermaid
flowchart LR
  Pilot[Pilot succeeds]
  Harvest[Harvest reusable parts]
  Bound[Write applicability boundaries]
  Package[Assemble directory and versions]
  Trial[Trial deployment at a second customer]
  Feedback[Flow back into the product]
  Pilot --> Harvest --> Bound --> Package --> Trial --> Feedback
```

1. **Harvest**: problem statement, architecture decisions, evals, training, gate checklists, known limitations  
2. **Abstract**: strip out customer-specific proper nouns; turn hardcoding into configuration  
3. **Draw boundaries**: state explicitly applies / does not apply / upcharge items  
4. **Assemble**: lay the package down on disk using the directory below and assign a version number  
5. **Trial**: deliver to a second customer using only the manual plus light coaching (tests whether it is truly replicable)  
6. **Flow back**: write recurring gaps up as product requirements, not just field patches  

---

## 4. Minimal solution package directory

```text
solution-name/
  README.md              # one-line value, applies/does not apply, version, contacts
  CHANGELOG.md           # version history
  discovery/             # interview guides, problem statement, success metric templates
  architecture/          # reference architecture diagrams, ADRs, decision tree links
  infra/                 # deployment steps, Terraform/Helm/scripts, environment variable table
  eval/                  # seed golden set, rubric, how to score, baseline numbers
  playbooks/             # runbooks, fault trees, rollback, on-call
  training/              # cheat sheets, screencast scripts, FAQ, admin manual
  security/              # data flows, threat model Q&A, permission model
  commercial/            # standard scope, exclusions, upcharge menu, one-page case study
  config.example/        # copyable configuration sample (no secrets)
```

### Sections a README must have

1. Whose problem it solves, and which problem (users + metrics)  
2. Applies / does not apply  
3. Standard delivery timeline and dependencies (customer-side owner, data, SSO)  
4. Quick start (the minimal deployment path)  
5. Version and support policy  

---

## 5. Applies / does not apply (write it harshly)

The more clearly you write it, the better it protects gross margin and brand.

**Example: enterprise policy Q&A assistant**

| Applies | Does not apply |
|------|--------|
| Policies/SOPs, with citations traceable to the source | Open-domain medical diagnosis, legal opinions replacing lawyers |
| Document ACLs exist, or an equivalent model can be built | "Wisdom out of thin air with no data source" |
| Errors can go to HITL / human escalation | High-stakes decisions that demand full automation and zero errors |
| A measurable pilot in a single business unit | "Go-live for the whole group in week one" with no gates |

**Upcharge menu example**

- Multi-language / multi-tenant  
- On-prem and air-gapped delivery  
- Deep write-back into obscure line-of-business systems  
- Co-building a custom eval set (expert annotation hours)  

---

## 6. Configuration vs forking: how to avoid "snowflake customers"

| Approach | Outcome |
|------|------|
| One long-lived branch per customer | Unmergeable after six months; a security-patch nightmare |
| Mainline + configuration (YAML/feature flags) | Upgradeable |
| Mainline + a formal plugin interface | Deep customization that still upgrades |
| Mainline + one-off scripts (marked discard) | Acceptable, but it goes on the debt list |

**Rules**

- Solution version `v1.2.0` ≠ customer environment name  
- Customer-specific logic: configuration first, plugins second, and only as a last resort "paid fork + an explicit sunset date"  
- Every customer's fork debt goes into the Review, with a retirement plan  

---

## 7. Commercial packaging (the one-pager to align with sales)

An FDE does not have to become a salesperson, but must provide **sellable language**:

```text
Name:
One-liner:
Target buyer (role):
Standard success metrics:
Standard timeline:
Customer must have:
Explicitly not doing:
Reference cases (anonymized):
```

Without the "explicitly not doing" line, sales oversells and engineering pays the bill.

---

## 8. A small composite case: from one customer to three

**Background**: a "reimbursement policy Q&A" pilot succeeded at customer A with a 45% adoption rate.

| Action | Result |
|------|------|
| Harvested an 80-question eval, training cheat sheets, the ACL data flow diagram | L2 |
| Abstracted the connector configuration, removed customer A's department names | Ready for customer B |
| Wrote does-not-apply for "confidential compensation documents, unclassified" | Blocked one high-risk deal |
| Customer B delivered with the package in 4 weeks (A had taken 10) | Replicability verified |
| Raised "document effectiveness window metadata" with the product team | Feedback loop succeeded |

For interview phrasing, see the end of this note.

---

## 9. Anti-patterns

| Anti-pattern | Symptom | Correction |
|--------|------|------|
| PPT productization | Slides only, no evals or runbooks | Fill out the directory to reach L2 |
| Pseudo-standardization | Named v1, but really a different branch per customer | Enforce a configuration review |
| Infinite promises | The applicability boundary says "we can do it all" | Rewrite the does-not-apply list |
| Code without training | The number two cannot deliver | Add training/ + a trial deployment |
| Never flows back to the product | The field reinvents the wheel | File 1–3 product requirements per quarter |
| Premature platformization | Building a grand middle platform for one customer | Reach L2/L3 first, then platformize |
| Premature generalization | Taking generic chat capabilities hunting for a problem | Nail one specific customer problem first, then abstract (see next section) |
| Hostage to services revenue | Short-term billable days look great; strategic vision lost | A written either/or: bet on the product vs sell services |

---

## 10. Zero to one to reusable: a public path example (OpenAI FDE)

> Supplemented from a close reading of the [OpenAI FDE interview](https://www.youtube.com/watch?v=cBD7_R-Cizg) (Colin Jarvis). Numbers and product names are as stated publicly; official sources take precedence; only the **transferable cadence** is extracted here.

| Stage | Approach (paraphrased) |
|------|----------------|
| A specific customer | Customer support could not scale by hand-writing 400 policy prompts → **parameterized instructions and tools**, with an eval per intent |
| Framework | An internal open-source framework (Swarm, as recounted) validated replicability |
| A second customer raises the stakes | More complex carrier scenarios (T-Mobile, as recounted) extended the same primitives |
| Productization | Co-built the Agent SDK / AgentKit and more with the product team, becoming a standard toolbox |

The cadence: **zero to one → do it 2–3 more times to reach roughly 50% reusability → then push the scaled-up business.**  
The FDE team does **zero-to-one heavy lifting** and by default does not stay long to run operations; customer engineering or partners take over.

### Three points for founders and leaders (same interview)

1. **Write down the goal first**: services revenue, or a bet on revenue from product success? Do not pretend you can have both.  
2. **Dare to say no to high-priced work that is not strategic** — it must eventually lead to a product or platform (or clearly to research and learning).  
3. Capacity can be laid out along two axes: **product hypotheses** (find design partners) × **big industry problems** (semiconductors, life sciences, and the like).

When picking problems, prioritize **high-value pain points with provable ROI** over fringe demo use cases (isomorphic to the Morgan Stanley-style "core business" selection; see [case 07](../06-industry-cases/07-morgan-stanley-openai.md)).

---

## 11. Field productization discipline (a cross-company consensus)

> Supplemented from [SPC](https://www.youtube.com/watch?v=hWuoH-ODDNc), [Factory](https://www.youtube.com/watch?v=wpOA-UXynoM), [Cognition](https://www.youtube.com/watch?v=RVxym6mmIns).

| Discipline | Practice |
|------|------|
| Fixed cost / recurring value | Ask: does it keep delivering recurring value at some fixed cost? (software economics vs consulting economics) |
| Learning flywheel | Every customer speeds up the next custom/agent delivery; meta-agents accelerate building new agents |
| Common obstacle → platform | "We are tired of handling this for every customer" → solve it once, in the platform |
| Pull the roadmap left | When the opportunity appears, build with a generalizable architecture first, not a one-off script |
| FDEs are the platform's first users | Only if they find it valuable and want to build on it is the platform truly tested |
| Expansion / contraction phases | Different startup stages need different FDE profiles; stay humble and rotate |
| Self-assembly | Organizations of tens of thousands of people and tens of thousands of repos cannot rely on manual installs; the deployment target is self-assembled |
| Everyone is GTM | The goal is customer success; when the forward-deployment boundary is blurry, define the work by outcomes, not department walls |

**A Palantir scar-tissue reminder:** FDEs once revolted because the platform was useless in the field — when founding a company, have a high-trust conversation to make sure you are not signing up for infinite consulting. As Jason summed up: FDE is a huge **feature**, not a bug — provided there is product feedback flow.

---

## 12. Checklist (before releasing v1.0)

- [ ] Applies/does not apply/upcharge items are aligned with sales or your manager  
- [ ] A second person (not the author) has completed a mock deployment from the manual  
- [ ] The eval seeds run, with baseline numbers  
- [ ] The security one-pager has passed internal review  
- [ ] Known limitations are visible to the customer  
- [ ] Version number and CHANGELOG are ready  
- [ ] At least one product feedback suggestion has been filed  
- [ ] You can state in one sentence what the recurring value is and what the fixed cost is  

---

## 13. How to tell it in interviews and promotion cases

Weak: "I have done many customer projects."  

Strong:

> I turned customer A's reimbursement policy Q&A pilot into an internal solution package (with evals, the ACL data flow, training, and applicability boundaries). Customer B's delivery timeline dropped from roughly 10 weeks to 4, and "document effectiveness windows" flowed back as a platform requirement. I explicitly declined an unclassified confidential-compensation scenario, avoiding compliance risk.

Prepare numbers: timelines, adoption rates, reuse counts, wrong deals blocked.

---

## 14. Do this right after reading

- [ ] Pick your most recent project and self-assess its level on the maturity ladder  
- [ ] Build an empty shell using this note's directory; fill in the README's applies/does not apply first  
- [ ] List 3 harvestable assets (eval / runbook / training) and complete them this week  
- [ ] Book a colleague to walk a mock deployment from the manual; note the sticking points  
- [ ] Use §10 to judge whether your company's FDE function is "services revenue" or a "product bet" — write it on one page  
- [ ] List three candidates for "common obstacle → belongs in the platform" this quarter  

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Body of this note | — | Original; aligned with the POC / anti-patterns notes |
| Awesome FDE Productized Consulting | See the persona note | Delta / feedback flow |
| YouTube — OpenAI FDE interview | https://www.youtube.com/watch?v=cBD7_R-Cizg | §10 productization path and founder advice |
| YouTube — SPC FDE feature | https://www.youtube.com/watch?v=hWuoH-ODDNc | §11 flywheel / pulling the roadmap left |
| YouTube — Factory Deployed | https://www.youtube.com/watch?v=wpOA-UXynoM | §11 self-assembly / refusing professional services |
| YouTube — Cognition on deployment engineering | https://www.youtube.com/watch?v=RVxym6mmIns | §11 the product ∩ problem loop |
