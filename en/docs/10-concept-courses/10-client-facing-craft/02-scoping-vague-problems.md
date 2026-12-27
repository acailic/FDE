<!-- en-source: docs/10-概念课程/10-客户面手艺/02-模糊问题定范围Scoping.md sha256:40f63bfdaed9b96364e94fe0e9949e957938314881864cb0dcf1b7fe0c3e218a -->
# 02 · Scoping vague problems

One-line intuition: scope is not a feature list — it is a **boundary contract**. Write down in/out, assumptions, interfaces and exit conditions, and a vague project stops growing by mood.

## Intuition

**Scoping** compresses the discovered problem into a deliverable slice: users, scenario, data, integration surface, success criteria, non-goals, risks. Vagueness is not the enemy; **vagueness without boundaries** is.

Good scope has:

| Element | What it does |
|------|------|
| Users and scenario | Blocks the "platform for everyone" fantasy |
| In / Out | Blocks silent contract changes |
| Assumptions | Falsifiable next week |
| Dependencies and interfaces | Exposes customer-side responsibilities |
| Acceptance | Connects to the pilot note |
| Timebox | Forces trade-offs |

```mermaid
flowchart TB
  Discovery[Discovery output] --> Slice[Pick one vertical slice]
  Slice --> InOut[In/Out table]
  InOut --> Assumptions[Assumptions and dependencies]
  Assumptions --> Accept[Acceptance draft]
  Accept --> Timebox[Timebox and exit]
```

Consistent with the Walking Skeleton: a narrow end-to-end path first, then widen.

## Worked example (numbers/scenarios)

**Scenario A: narrowing "enterprise knowledge base" down**

Too broad: all of SharePoint + email + ticketing.  
Scope v1:

- In: policy PDFs, 2 libraries at designated sites; read-only; cited answers; human feedback button  
- Out: email, automatic document edits, multilingual, mobile  
- Assumption: PDFs parse with 90% of pages readable (validate on a sample set)  
- Timebox: 4-week pilot  

**Scenario B: scope negotiation script**

Client: could you also wire in the ticketing system while you're at it?  
You: it can go to Out→Parked; otherwise the pilot turns from "validating retrieval trustworthiness" into "six months of integration". If the business truly must have it, swap in different acceptance metrics and a different schedule — an **explicit exchange**, never a silent yes.

**Scenario C: the Decomposition interview, "cut the city's 911 response time"**

Decide first: are you optimizing dispatch, routing, or on-scene arrival? Does the data even exist? Which one causal link can four weeks verify? — that is scoping out loud.

## Trade-offs interviewers ask about

1. **Saying no vs losing the deal**  
   - What you're saying no to is "not at this moment"; hand over Parked plus the conditions that would trigger it.  
   - Clients thank you for preventing a failed project (a common behavioral question).

2. **How detailed should scope be**  
   - Detailed down to the interface owner and the sample-data delivery date; not down to the pixels of every button.

3. **Technical scope vs organizational scope**  
   - What's usually missing is "who grants permissions on which weekday"; write it into dependencies.

4. **Fixed scope vs agile**  
   - Inside a pilot timebox the scope is hard; learning enters the next box through "hypothesis validation", not by adding endlessly inside the box.

## How FDEs use this in the field

- **Output template**: a one-page Scope (In/Out/assumptions/dependencies/acceptance/timebox).  
- **Change process**: any new In = acceptance or schedule changes in step — made explicit on the spot.  
- **Align with sales**: attach the Scope version number to the contract annex.  
- **Stand-up**: ask only "has the scope been punched through?"

## Related notes in this knowledge base

- Same track: [01 Requirements discovery](./01-requirements-discovery.md), [03 Pilot acceptance criteria](./03-pilot-acceptance-criteria.md), [05 Deployment decision rights](./05-deployment-decision-rights.md)  
- Delivery: [From POC to production](../../02-delivery-methodology/poc-to-production.md), [Anti-patterns and pitfalls](../../02-delivery-methodology/anti-patterns-and-pitfalls.md)  
- Production concepts: [Walking Skeleton thin slice](../04-production-system-design/11-walking-skeleton-thin-slice.md), [From POC to production](../04-production-system-design/01-from-poc-to-production.md)  
- Interviews: [Decomposition interview](../../04-interviews/decomposition-interview.md), [Client simulation drills](../../04-interviews/customer-simulation-drills.md)

## Going deeper: an In/Out table example

| Topic | In | Out / Parked |
|------|----|--------------|
| Users | 30 frontline agents | Self-service for the whole company |
| Data | Product knowledge bases A/B | Email archives |
| Action | Retrieve + draft | Auto-send |
| Deployment | Customer VPC, read-only | Air-gapped |
| Language | Chinese | Multilingual |

### Assumption log

```text
A1: weekly search volume < 5e4 — verify: watch the logs for one week
A2: legal accepts sending quoted snippets out to the LLM vendor — verify: written confirmation
A3: the average PDF parses — verify: 50 sample files
```

### Exit conditions

- Success exit: acceptance met → production proposal  
- Failure exit: hypothesis falsified → stop or re-frame the problem; no "two more weeks and a prayer"  
- Pause: a customer dependency undelivered past the agreed date  

## Recap

Scoping translates politics and technology into manageable boundaries. The next note turns the boundary into pilot acceptance — numbers and a script, not "everyone feels it's fine".

## Three opening lines for the scope review meeting

1. "Today we lock only the four-week pilot boundary, not the three-year platform."  
2. "For any newly added In, please also point to the Out you'd sacrifice or the delay you'd accept."  
3. "For the three items flagged red in the assumption table: if one is falsified within two weeks, we close out per the exit conditions."  

Turn these three lines into meeting etiquette and scope creep drops noticeably.

## References and sources

- Original synthesis: FDE pilot scoping and change exchange (this note)  
- In this knowledge base: From POC to production, Walking Skeleton, Decomposition  
- The anti-patterns in the delivery methodology (scope creep)
