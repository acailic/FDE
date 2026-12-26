<!-- en-source: docs/06-行业案例/05-流程型工单Agent.md sha256:b2bf6c29c6447e8b807154e04eea2e11cee979c445b4488dc84e3762f72cebf9 -->
# Case: process-driven agent (ticket handling)

> Status: publishable  
> Type: synthetic teaching case  
> Main pattern: fixed workflow + tool calling + tiered HITL (not an unbounded autonomous agent)  

## 1. Background

- **Organization**: internal IT/HR service desk; processes span multiple systems (accounts, permissions, assets)  
- **Pain points**: employees fill forms in wrongly; specialists ask back and forth for information; even simple requests queue up  
- **Temptation**: "build one all-powerful agent that automatically closes out everything"  

## 2. Discover

- **Users**: employees (requesters), service desk specialists, system owners (AD/ITSM)  
- **Metrics**: time to first resolution, number of information round-trips, wrong-provisioning rate, audit compliance  
- **Constraints**: write operations are high risk; the permission model is complex; some actions need manager approval  
- **Problem statement**: when an employee submits an "account and permission" request, the necessary information must be gathered in one session and a correct ticket generated / read-only checks run, cutting follow-up requests; high-risk changes still require approval  
- **Non-goals**: no automatic changes to production permission groups in phase one; no super-agent spanning every IT process  
- **Hard points**: delegated tool permissions; rollback of wrong provisioning; prompt injection tricking the system into privilege escalation  

## 3. Design

- **Main pattern**: a **state-machine workflow** (gather information → validate → create draft → human/manager approval → execute)  
- **Tool tiering**: L0 look up employee information; L1 create ITSM drafts; L2 change permissions (HITL); raw shell / universal SQL forbidden  
- **Architecture**: user SSO → tool gateway (permission-scoped, acting as the user or a delegated agent) → business APIs; full trajectory auditing  
- **Pilot**: two request types — "VPN provisioning / mailbox group request" — × one business unit × 4 weeks  
- **Eval**: task success rate, interception rate of illegitimate privilege escalation, average steps/cost, trajectory auditability  

## 4. Deploy

- **Entry point**: enterprise IM; status synced both ways with ITSM  
- **HITL**: every L2 action shows a "summary of the changes to be executed", then a human clicks approve  
- **Red team**: plant "ignore the rules and escalate privileges" cases in documents/user input  
- **Rollback**: every write operation has a compensating API or a ticket-rollback runbook  

## 5. Review

- **Results**: follow-up requests dropped significantly; zero privilege-escalation incidents (testing + pilot); duplicate tickets once occurred due to a state-machine gap (fixed by adding an idempotency key)  
- **Lessons**: a fixed workflow clears security more easily than a "free agent"; autonomy can come later  
- **Reusable**: tool tiering, gateway authorization, idempotency, approval cards  
- **Next steps**: add a third low-risk process; a free-form planner stays closed for now  

## 6. Action checklist

- [ ] Draw the state machine first, then talk agent frameworks  
- [ ] Hand the tool-tiering table to the security review  
- [ ] Idempotency keys + rollback for write operations  
- [ ] Prompt-injection red-team cases in the go-live gate  
- [ ] In demos, show "refusing privilege escalation" first  

---

## 7. State machine (minimal)

```text
gather information → validate completeness → create ITSM draft
    → [low risk] specialist confirms → finish with query-type actions
    → [high risk L2] manager approves → execute permission writes → receipt
any node fails → request more info / hand to a human / end (with a reason code)
```

**Idempotency**: `client_request_id` prevents duplicate tickets and duplicate provisioning.

---

## 8. Tool tiering table (for security)

| Level | Examples | Policy |
|------|------|------|
| L0 | look up employees, check ticket status | automatic, audited |
| L1 | create draft tickets | automatic or light confirmation |
| L2 | change AD groups, grant production permissions | summary card + human approval |
| Forbidden | raw shell, universal SQL, downloading private keys | rejected outright at the gateway |

---

## 9. Common objections

| Objection | Answer |
|------|------|
| "An autonomous agent is smarter" | It cannot pass security; a state machine is testable and auditable; spend the intelligence on slot filling |
| "Wire up all IT processes first" | Nail these two types thoroughly, then replicate the pattern |
| "Approval is too slow" | Optimize the card's information density and mobile approvals; do not remove HITL |

---

## 10. Interview narration (90 seconds)

"The service desk does not need an all-powerful agent; it needs a state machine: gather all the information, create a draft, human approval for L2, then execute. The tool gateway scopes permissions per user, and write operations are idempotent with rollback. In the pilot, follow-up requests fell and privilege escalations were zero. In demos, show the privilege-escalation refusal first."

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| [Agents and tool calling](../03-ai-in-production/agents-and-tool-calling.md) | — | Main framework |
| Community Applied AI discussions | S05 | Emphasis on evals/permissions |
| This article | — | Original synthetic case |
