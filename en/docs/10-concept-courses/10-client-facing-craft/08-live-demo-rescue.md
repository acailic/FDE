<!-- en-source: docs/10-概念课程/10-客户面手艺/08-现场Demo翻车救援.md sha256:aec70244af8aebfc09866c2044a8d568958681d1bf16d45c7fd339a768fe12c1 -->
# 08 · Live demo rescue

One-sentence intuition: demos will crash; professionalism is not about never failing but about **protecting trust within ten seconds** — honestly naming the problem, switching to the backup path, taking back the narrative, then fixing the root cause offline.

## Intuition

A live demo is a high-leverage trust event. Crash types:

| Type | Example |
|------|-----|
| Environment | VPN, certificates, firewall |
| Data | Empty index, permission denied |
| Model | Timeout, refusal, gibberish |
| Product | Button hangs, SSE drops |
| Human factors | A question that was never tested gets asked |

**Rescue principles:**

1. **Don't pretend nothing happened** — the audience has eyes  
2. **Name the problem's layer** — network / application / model  
3. **Switch to the fallback plan** — screen recording, a read-only backup environment, scripted Q&A  
4. **Reclaim the goal** — what is the learning we need to validate today  
5. **Commit to follow-up** — when you will deliver the root cause and evidence of the fix  

```mermaid
sequenceDiagram
  participant A as You
  participant R as Audience
  Note over A: An anomaly appears
  A->>R: Name the symptom + layer hypothesis
  A->>A: Switch to the backup path
  A->>R: Complete the original narrative with the backup
  A->>R: Note the repro and the follow-up time
```

## Worked example (numbers / scenarios)

**Scenario A: the model hallucinates live**

Ask about a sensitive policy and the answer comes back confident but without citations.  
Rescue script: "This answer is missing citations; by our guardrails it should refuse to answer or give a source — let me switch to the mode with forced citations / a golden question. This is exactly the point acceptance is meant to enforce."  
Then demonstrate it: a refusal, or a correct citation. Turn the incident into a showcase of "guardrail value" instead of covering it up.

**Scenario B: the VPN drops**

Confirm within three seconds; switch to the local screen recording + narrate the architecture; don't spend twenty minutes live fighting the network. Afterwards, send the environment checklist to the customer's IT.

**Scenario C: a random hard question from the audience**

"A great boundary question; it's outside today's pilot scope, so I'm noting it down as a golden bad case. Let's go back to acceptance scenario A." — protects the scope while respecting the person.

**Scenario D: a wrong answer got cached**

Retry with the cache bypassed; if it is still wrong, show the retrieval evidence in the logs and invite them to look together — transparency beats blaming the vendor.

## Trade-offs interviewers ask about

1. **Keep debugging?**  
   - More than ~2 minutes without progress → switch to the fallback. Interviewers and clients alike hate silent keyboard pounding.  

2. **Blame the client's network?**  
   - You can state the facts, but pair them with a solution and joint check items; pure blame-shifting loses points.  

3. **Does one crash mean a failed project?**  
   - One demo ≠ a pilot conclusion; let the acceptance data speak.  

4. **Should you use humor?**  
   - Mild is fine; too much self-deprecation looks unprofessional. Calm structure comes first.

## How FDEs use this in the field

**Before (mandatory):**

- Main path + backup path + screen recording  
- The 5 golden questions must pass; no improvising on the production account  
- Check: clock, certificates, quotas, feature flags, cache versions  
- Roles: one person runs the demo, one observer manages the room  

**During:**

- Have the timeout script template memorized  
- Being able to draw the architecture on a whiteboard proves you understand the system and don't just know how to click the UI  

**Within 24h after:**

- Root cause, whether it is acceptance-related, the fix, prevention of recurrence  
- Thank the people who pointed out problems (see the stakeholder note)  

## Related notes in this knowledge base

- Same track: [03 Pilot acceptance criteria](./03-pilot-acceptance-criteria.md), [07 Stakeholder management](./07-stakeholder-management.md), [04 Explaining trade-offs to non-engineers](./04-explaining-trade-offs-to-non-engineers.md)  
- Delivery: [Anti-patterns and pitfalls](../../02-delivery-methodology/anti-patterns-and-pitfalls.md), [Customer communication and resistance handling](../../02-delivery-methodology/customer-communication-and-resistance-handling.md)  
- Engineering: [08 Concurrency and the GIL](../09-coding-and-engineering-craft/08-concurrency-and-gil.md) is not directly related, but [Caching and eviction](../09-coding-and-engineering-craft/07-caching-and-eviction.md) and [Testability](../09-coding-and-engineering-craft/02-testability-and-dependency-injection.md) lower the crash rate  
- Interviews: [Take-home and demo](../../04-interviews/take-home-and-demo.md), [Client simulation drills](../../04-interviews/customer-simulation-drills.md), [Behavioral STAR question bank](../../04-interviews/behavioral-interview-star-question-bank.md)

## Going deeper: scripts and checklists

### The ten-second script skeleton

"What I am seeing is [symptom]. Most likely it is at the [layer]. I will first switch to [backup] to finish the [learning goal] we need to validate today, and then give you the root cause by [time]."

### The 15-minute pre-demo checklist

- [ ] The backup environment can be logged into  
- [ ] The screen recording plays  
- [ ] The golden Q&A has been run through once  
- [ ] Quotas and region are correct  
- [ ] Feature flags and prompt version confirmed  
- [ ] Observer network and account are independent  

### Anti-patterns

- The "hold on, it does this sometimes" refresh loop.  
- Blaming the audience for asking off-target questions.  
- After a crash, atoning with overtime and extra scope — fix the gate instead of making a sacrifice.

### Writing the crash into STAR

Situation - crash - your rescue actions - trust outcome / process improvement. Excellent material for the "failure" interview question.

## Recap

Rescue skill is the final stress test of client-facing craft: protect trust, hold the scope, leave evidence. The eight notes of this track walk from discovery to the live scene, and can be cross-drilled with the delivery methodology and the interview client simulations.

## References and sources

- Original synthesis: demo crash layers, scripts, and fallback plans (this note)  
- This knowledge base's take-home and demo, client simulation, behavioral STAR  
- An expansion of the client scenarios in the public concept map (including behavioral questions of the demo-crash type)
