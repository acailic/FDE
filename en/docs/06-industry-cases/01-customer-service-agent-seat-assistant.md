<!-- en-source: docs/06-行业案例/01-客服坐席助手.md sha256:b88bf9a5e75b6d4d098fc9f25c366d6e66c3bc03861fe18b9c2fc53a1a8d9f70 -->
# Case: customer-service agent-seat assistant (not fully automated)

> Status: publishable  
> Type: synthetic teaching case (de-identified industry commonalities, not real customer details)  
> Main pattern: RAG + agent-seat assistant + shadow/confirmation mode  

## 1. Background

- **Organization type**: mid-to-large consumer brand, several thousand tickets a day, call center and online customer service side by side  
- **Business pain points**: long new-hire ramp-up; policy/campaign rules change constantly; FCR is unstable; queues at peak times  
- **Driving force**: management saw a competitor's "AI customer service" demo and demanded "cut human agents within three months"  

## 2. Discover

- **Real users**: frontline agents (daily use), QA reviewers, trainers; the sponsor is the VP of customer service  
- **Metrics**: FCR, AHT, escalation rate, CSAT; **not** "number of bot replies"  
- **Constraints**: the ticketing system (Zendesk or in-house) must be written back to; whether some customer data may leave the domain is still under discussion; automated outbound sending needs legal approval  
- **Problem statement**: when handling inquiries, frontline agents need fast **citable policy answers and suggested talk tracks**; today they rely on veteran agents mentoring them and searching the intranet, and the pain is that answers are slow to find and hard to find completely; success means new agents reach qualifying FCR sooner, with an error rate no higher than baseline  
- **Non-goals**: no fully automated outbound replies in phase one, and no full takeover of the voice channel  
- **Hard points**: (1) campaign rule versions and effective times; (2) compensation/refund risk caused by wrong answers; (3) zero adoption if agents do not trust it  

## 3. Design

- **Main pattern**: knowledge-base RAG + an agent-side "suggestion panel"; by default **nothing is auto-sent** to the customer  
- **Architecture highlights**:  
  - ticket context (summary/tags) → authorization → hybrid retrieval (policies/FAQ/high-quality historical tickets) → generate suggestion + mandatory citation → agent adopts with one click or edits, then sends  
  - high-risk intents (refunds, account closure, complaint escalation) route to fixed talk-track templates + a human confirmation checklist  
- **Pilot slice**: online text channel × one category (e.g. membership and points) × 2 agent teams × 4 weeks  
- **Eval pass bar**: a frozen set of 150 questions; citation accuracy ≥ 85%; hits on should-refuse/should-escalate cases ≥ 95%; suggestion adoption rate ≥ 30% during the pilot  

## 4. Deploy

- **Integration**: embedded in the agent workbench sidebar; writes back an "AI suggestion adopted" field  
- **HITL**: by default everything is sent by a human; in phase two, semi-automatic sending opens only for "low-risk, high-confidence, template-type" replies  
- **Training**: 30-minute onboarding + "how to report a wrong suggestion"; QA folds AI-related errors into its sampling audits  
- **Incident playbook**: a wrong compensation suggestion gets sent → immediately disable that intent route → postmortem goes into the golden set

## 5. Review (synthetic results)

- **Results**: adoption rate 41%; time for new agents in this category to reach standard fell from 6 weeks to 4; AHT slightly down; 2 cases found where expired campaign pages caused wrong suggestions (an effective-time filter has been added)  
- **Lessons**: the "full automation" management originally wanted is unacceptable without evals; the **agent-seat assistant** is far more likely to clear the security and adoption bars  
- **Reusable pattern**: shadow/confirmation → intent tiering → mandatory citations → adoption rate as the primary metric  
- **Product feedback**: need "campaign validity windows" as first-class metadata; a workbench SDK  
- **Next steps**: expand to a second category; still no auto-sending for open-domain chit-chat

## 6. Action checklist

- [ ] Veto "fully automated outbound replies in phase one" in writing and offer an alternative narrative  
- [ ] Build a golden set that includes should-escalate/should-refuse cases  
- [ ] Add `effective_from/to` at the retrieval layer  
- [ ] Put adoption rate, not reply counts, in the weekly report  
- [ ] Run one "wrong suggestion" drill end to end  

---

## 7. 12-week cadence (illustrative)

| Week | Focus |
|----|------|
| 1–2 | Discover: team interviews, metric baselines, written sign-off rejecting full automation |
| 3–4 | Knowledge chunking (membership/points) + validity-window metadata + golden set v0 |
| 5–6 | Sidebar prototype + ACL + mandatory citations; internal shadowing |
| 7–8 | Pilot with 2 teams; daily look at adoption and negative feedback |
| 9–10 | Harden high-risk intent routing; wrong-suggestion drill |
| 11–12 | Review: decision on expanding the category; fully automated sending still not opened up |

---

## 8. Common objections and answers

| Objection | Answer |
|------|------|
| "Competitors are already fully automated" | Compare error and complaint costs first; we use the assistant to make adoption and safety real, then discuss tiered automation |
| "Just hooking up a large model is enough" | Campaign rules are time-sensitive; without metadata and evals it will give wrong compensation answers |
| "Agents will get lazy and click adopt carelessly" | QA sampling audits + a mandatory confirmation checklist for high-risk cases; adoption does not mean absolution |

---

## 9. Interview narration (90 seconds)

"The customer wanted full automation to cut cost. I changed the success criteria to FCR/adoption rate, with no auto-sending by default. Permission-scoped RAG + citations + escalation for high-risk cases. Pilot adoption hit 41%, new-agent ramp-up shortened, and the expired-campaign-page incident pushed through validity-window metadata. The reusable pattern is shadow confirmation → intent tiering → mandatory citations."

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Delivery / AI-in-production chapters of this knowledge base | `docs/02` `docs/03` | Method reuse |
| This article | — | Original synthetic case |
