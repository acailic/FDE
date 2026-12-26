<!-- en-source: docs/06-行业案例/04-合同单据审核HITL.md sha256:7768df97e0773a003b101ac97335edb24cd3df254650bf8b010110a1dc07f7f2 -->
# Case: contract / document review (HITL)

> Status: publishable  
> Type: synthetic teaching case  
> Main pattern: document understanding + rule/template comparison + mandatory human-in-the-loop  

## 1. Background

- **Organization**: legal + procurement at a manufacturing/retail company; high volume of supplier contracts  
- **Pain points**: first-review backlog; high-risk clauses missed; inconsistent standards among newcomers  
- **Cost of errors**: high (indemnification, exclusivity, auto-renewal, etc.)  

## 2. Discover

- **Users**: first-review attorneys/legal specialists; the business pushes for speed; the head of legal wants quality  
- **Metrics**: first-review time per person, high-risk miss rate, rework rate  
- **Constraints**: contracts never leave the domain; a complete audit trail required; model suggestions cannot replace signing accountability  
- **Problem statement**: during first review, legal needs the system to flag high-risk points that deviate from templates/policies and cite the source text, cutting first-read time without adding misses  
- **Non-goals**: no automated outbound rewriting and sending; no commercial negotiation strategy advice  
- **Hard points**: defining and labeling high-risk categories; PDF/scan quality; communicating the accountability boundary  

## 3. Design

- **Main pattern**: parse → chunk clauses → compare against templates/prohibited-and-restricted lists → model-assisted classification → **attorney confirmation** → write back to the CLM/document annotations  
- **Architecture**: private pipeline or dedicated environment; evidence highlighting; every suggestion bound to source-text offsets  
- **Pilot**: NDA + confidentiality + indemnification, three clause types × 1 legal team × 6 weeks  
- **Eval**: 200 expert-labeled passages; optimizing misses (recall) takes priority over false positives; attorney correction rate as the adoption metric  

## 4. Deploy

- **HITL**: every "high-risk" item requires human confirmation before moving to the next workflow node  
- **Training**: the tool is "a second pair of eyes", not "auto-approval"  
- **Audit**: who viewed which contract, the model's suggestions, and the human's final conclusion are all recorded  
- **Incidents**: if a miss reaches signing → immediately disable that category of automatic flags → root cause goes into the golden set  

## 5. Review

- **Results**: first-review time for the targeted clause types fell about 35%; misses under control on the test set; scanned documents remain the bottleneck  
- **Lessons**: the accountability narrative decides adoption more than model scores do  
- **Reusable**: clause-type chunking, miss-first rubric, mandatory HITL  
- **Next steps**: extend to intellectual-property clauses; add an OCR quality gate  

## 6. Action checklist

- [ ] A written accountability matrix: model suggestions are not legal advice  
- [ ] Label 1–2 high-risk categories first before talking about "the whole contract"  
- [ ] Co-create the recall-first rubric with the business  
- [ ] Source-text highlighting as mandatory UX  
- [ ] Decide the data-egress/private-deployment path early  

---

## 7. Accountability matrix (example)

| Role | Responsible for | Not responsible for |
|------|------|--------|
| Model/system | flagging candidate risk points and citing source text | legal advice, approving signatures |
| First-review attorney | confirming/rejecting every high-risk flag | treating the tool as a disclaimer |
| Head of legal | the rubric and the go-live gate | clicking through every item daily |
| FDE | recall, auditing, data egress, OCR quality | signing on the customer's behalf |

---

## 8. Rubric priorities

1. **Misses (false negatives)** take priority over false positives — missing one indemnification clause costs far more than one extra flag  
2. Attorney correction rate: too high means the noise is large; too low may mean nobody is using it  
3. A missing source-text offset counts as a defect, not a "successful suggestion"  

---

## 9. Common objections

| Objection | Answer |
|------|------|
| "One-click review of the whole contract" | Nail 1–2 categories such as NDAs/indemnification first; whole-contract coverage is a roadmap item, not Week 1 |
| "95% accuracy means it can auto-pass" | Signing accountability does not transfer; HITL is the core of the product |
| "Scanned documents can wait" | An OCR quality gate: bad scans go to the human queue, not to "reviewed" |

---

## 10. Interview narration (90 seconds)

"Errors in contract first review are costly, so I built it as mandatory HITL: parse, compare against the prohibited-and-restricted lists, highlight source text, and move downstream only after attorney confirmation. The rubric optimizes for misses. Pilot first-review time fell about 35%. The key lesson: the accountability narrative decides adoption, not model scores."

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md) / [Agents](../03-ai-in-production/agents-and-tool-calling.md) | — | HITL and pattern selection |
| This article | — | Original synthetic case |
