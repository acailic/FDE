<!-- en-source: docs/08-工具箱与清单/发现访谈提纲.md sha256:9bfe407c709480ddfc1574bc00c7e9c280a77235b56f75c01e2c4fdaadf02ef3 -->
# Discovery interview outline

Use alongside [Requirement discovery and problem decomposition](../02-delivery-methodology/discovery-and-problem-decomposition.md) and [Consulting mindset and the soft skills stack](../02-delivery-methodology/consulting-mindset-and-soft-skills-stack.md).  
After the interview, write the answers into [templates/discovery-interview-notes.md](../templates/discovery-interview-notes.md).

---

## 1. Preparation before the meeting

- [ ] Clarify the interviewee's role (frontline user / sponsor / IT / security / legal)  
- [ ] Find out which metric they are measured on (if you can learn it)  
- [ ] Ask whether you can observe the real system/tickets (anonymized)  
- [ ] Prepare the opening: "I'm not here to sell features — I'm here to understand how you work"  
- [ ] Block out 45–60 minutes; if you run over, book a second session instead of cramming  
- [ ] Bring pen and paper, or a shareable blank problem-statement draft  

**Emphasis by role**

| Role | Ask more about | Ask less about |
|------|------|------|
| Frontline | Steps, time spent, exceptions, tool back-and-forth | Strategic slogans |
| Sponsor | Success narratives, budget windows, politics | Overly detailed APIs |
| IT | Integrations, accounts, environments, change windows | "Can you hurry up" |
| Security/legal | Classification, residency, auditing, veto rights | Model parameter details |

---

## 2. Interview questions (take what you need)

### A. Workflow (must ask)

1. Walk me through the **most recent real** case end to end (not the ideal process).  
2. Which steps take the most time? Which go wrong most often?  
3. Which systems are involved? Where do you copy-paste back and forth?  
4. Are there exception rules that "only the veterans know"?  

### B. Success criteria

5. What numbers does your manager use to judge this team?  
6. If you could improve only one thing, which one? Why?  
7. What would make the pilot a success? What would count as a failure that should be stopped?  
8. Do you have baseline numbers (even rough ones)?  

### C. Risks and constraints

9. What were the consequences of the last serious mistake? Who carried the blame?  
10. Can data leave the intranet? What compliance requirements apply?  
11. Who can veto a launch? Has anything similar been vetoed before?  
12. Where is the line where a wrong answer or a missed step becomes "unacceptable"?  

### D. Organization and change

13. Who would use it daily? Who has merely "heard that AI is coming"?  
14. Why did similar tools in the past fail or get shelved?  
15. What limits are there on training and change windows?  
16. If you were out for two weeks, who could act as the internal Champion?  

### E. Data and systems (more for IT)

17. Which system is the System of Record?  
18. Refresh cadence, and known data-quality issues?  
19. Current identity and permission model (SSO/roles/document ACLs)?  
20. Is there a usable non-production environment and sample data?  

---

## 3. Follow-up phrasings (that work well)

- "Can you open the system and show me the record you just mentioned?"  
- "If the answer is wrong but looks plausible, what happens?"  
- "Why now? Why didn't this happen three months ago?"  
- "If the pilot could only take 20 people from your group, who would you pick first?"  

---

## 4. Note-taking during the interview

- Distinguish **their exact words** vs **your inference** (label inferences as such)  
- When you hear a solution ("we want a chatbot"), immediately climb back to the outcome metric  
- Record conflicting views side by side; don't take sides on the spot  
- Before you finish, read the problem-statement draft back and ask them to correct it  

---

## 5. Within 24 hours after the interview

- [ ] Send out the notes and ask them to confirm the problem statement  
- [ ] List the open questions and the next-step timebox  
- [ ] Update the risk register (including organizational risks)  
- [ ] If you find red flags such as "the data will only be ready in two weeks" → escalate to the sponsor  

The red-flag list is in [Consulting mindset](../02-delivery-methodology/consulting-mindset-and-soft-skills-stack.md).

---

## 6. Do this right after reading

- [ ] Pick a fictional customer and write the 8 questions you would ask  
- [ ] Use the template to fill in a mock set of interview notes  

## References and sources

This document is an original expansion of the outline.
