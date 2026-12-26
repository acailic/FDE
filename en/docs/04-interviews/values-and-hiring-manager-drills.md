<!-- en-source: docs/04-面试通关/价值观与招聘经理操练.md sha256:6c7a40342431995780458605c0a8687cdfd29f7e65faf6189d5ef1e624aa07e2 -->
# Values & Hiring-Manager Drills

> Original source: the Values & Hiring-Manager Drills section of The Forward Deployed — Interview Practice (https://www.theforwarddeployed.io/interview-practice), fully translated and adapted. This page is the **drill layer** for "行为面STAR题库.md" (the behavioral STAR question bank): the question bank gives the question types and story cards, while this page gives the concrete drill protocols for the values round and the hiring-manager conversation, the four parts of a failure story, and the Bad/Good/Great comparisons — the two complement each other without overlapping.

Two rounds of the FDE interview loop get the least deliberate preparation from engineers, and both can fail you: one is the values round, where "why do you want to work here?" and the failure question live; the other is the hiring-manager conversation, the round the process documentation ends with. The values round tests whether your reason is specific to this one company, and whether your failure story stays a failure under the pressure of follow-ups. The hiring-manager conversation tests whether the ownership claimed on your résumé holds up when you are pressed on decisions, trade-offs, and results. The Interview Method is the source of both question types, along with candid hints about how far to take each answer; this page is the source of the reps.

## A failure story that survives follow-ups

The failure question is documented, and so is its intent. Palantir's own interview advice says it plainly: "We are not fishing for a success story. We want to hear a real failure." That instruction sounds easy to follow and is constantly violated, because most rehearsed failure stories are engineered to make the teller look good, and one follow-up is enough to collapse them.

Start with selection. Pick a real failure where your decision caused the cost. A production incident you merely helped respond to is a "war story"; a project that died around you is a "weather report". This round wants the decision you made that turned out to be wrong. Once you have it, the story needs four parts, told in order:

1. **The decision you made at the time.** What you chose and what you knew then: the information you had, the pressure you were under, the alternatives you passed up. Do not let hindsight leak into the telling — if the opening reveals that you already knew how it ends, the ownership later sounds recited.
2. **The cost, as it landed.** What the decision broke, said concretely: a customer running on bad data, a date that slipped, a team that spent a week cleaning up. A failure with no concrete cost is a "close call", and a "close call" reads as a disguised success.
3. **What you did at the time.** How you found out, what you triaged first, who you told when. This is where competence lives — owning a failure and handling it well are compatible, and the round is listening for both.
4. **What you changed permanently.** Something that survived the incident and travels with you: a check you now run before decisions of this kind, a question you now ask that you skipped back then. A resolution to "be more careful from now on" is this part's absence.

## Sample drill dialogue

The candidate answers in the ladder of responses and follow-up dialogue below are invented for practice.

## Bad / Good / Great — telling the failure story

**Bad — a disguised success.** "My biggest failure is that I work too hard and hold my own code to too high a standard." Or its stealthier cousin — the "circumstances caused the failure" story: the vendor dropped the ball, the requirements changed under your feet, the reorganization killed the project. Both reject the premise of the question — the interviewer asked for your own decision that cost you something, and heard a boast or a weather report. Against advice as explicit as the quotation above, this answer also says: you do not believe the company actually means what it says.

**Good — a real failure that stops at platitudes.** "I committed to a migration date without checking data quality first. We slipped a month, the customer escalated. The lesson I learned is to communicate earlier and validate assumptions ahead of time." The decision is real, the cost is real, the telling is honest — already better than most answers this round hears. But the ending gives back what the opening earned: "communicate earlier" and "validate assumptions" are lessons nobody could fail to draw, so they carry no evidence that you, specifically, changed.

**Great — the decision, a claimed cost, and a change that survives follow-ups.** "I delivered a customer's data migration with no rollback path. The rollback plan was on my own checklist; I cut it because the dry run was clean and we were behind schedule, and I judged the risk acceptable. That was the wrong call. The migration broke a slice of records the dry run had never covered, the customer's team worked a full day on bad data, they lost nearly a week to reconciliation, and I rebuilt the state by hand. Two things changed and stayed changed: I write the rollback steps before every migration now; and I treat a clean dry run as a fact about 'dry-run coverage', not a fact about 'the migration itself'." What separates this answer from "Good" is what it survives. Asked "with what you knew at the time, was the better decision even available?", this candidate can say yes without shifting ground: the checklist item was already there, the coverage question was askable then, and the permanent change is exactly the mechanism that would have caught it. "Good" tells the truth about the past; "Great" shows the interviewer the mechanism that prevents a repeat.

## Follow-up questions you may hit

A good interviewer hands you an exit, and the exit itself is the test.

**Interviewer:** "To be fair, this sounds like a process failure rather than you — nothing required a rollback plan to exist, and no review caught its absence."

**You:** "The process gap was real, and I knew it when I made the decision — the rollback plan was on my own checklist, and I deleted it to protect the date. If a mandatory step had existed, I would have asked for an exception that week too; the pressure came from me. The gap made the mistake possible. My judgment made it happen, which is why the fix I left behind belongs to me and travels with me, instead of living in some team's process documentation."

The move: decline the exit. An interviewer who offers to reattribute your failure to the process is checking whether the ownership in your story is decoration; accepting the reattribution flips the "Great" answer back into the "Bad" tier's disguised success in one sentence. You can concede that the process gap was real — it usually was — while holding on to the decision, and thereby holding on to the failure being yours.

## Rep Kit

The previous section printed its answers, so after one read it drills nothing. The two protocols below are answerless drills. Paste each one verbatim into an AI chat of sufficient capability. The first drills the values round: it checks your "why here" against the Bad/Good/Great from The Interview Method, and your failure story against the four parts above. The second drills the hiring-manager conversation — the process documentation describes it as the round that closes the loop, and its material is your own résumé.

### The values-round interviewer

```
You are the interviewer for the values round of a Forward Deployed Engineer interview process.
Persona: warm, unhurried, unmoved by rehearsed answers. Ask one question at a time.

Rules:
1. First ask which company I am interviewing with, and do not start until I name it.
   Run one complete rep at a time: ask "why here?" first,
   then the failure story, and give the score only when I ask for it.
2. Open with "Why do you want to work here?". Then press on its genericness:
   take my strongest sentence and my overall argument and ask whether each item
   would still hold with another company's name swapped in. If any item still holds,
   point it out, have me replace it, and continue. If I state an argument about where I create
   value, press it once — attack its weakest link — then continue.
3. Then have me tell a failure story — a real one, mine, with a cost.
   If what I give you is a disguised strength, a story where only the circumstances failed, or
   "I can't think of one", say so, and require a different story before the follow-ups.
   For the real one, follow up exactly twice:
   a. Offer me an exit: suggest the failure was really the process, the circumstances, or a disguised success.
      If I take the exit and reframe the story, dock me for it.
   b. Press on the cost: "What did it cost you, specifically?" Accept only concrete costs —
      time, money, a customer, one person's trust.
4. When I say "score me", mark PASS or FAIL on each of the four criteria below,
   quoting a specific sentence of mine for each: (a) whether my "why here" is specific to this
   company and names real products and customers (or a specific deployment or customer segment);
   (b) whether I stated an argument about where I create value that you could press,
   and whether it survived your press; (c) whether I named a cost of this job and
   accepted it knowingly; (d) whether my failure stayed a failure under two follow-ups.
   Score strictly: a typical first rep fails at least two of them — if none fail,
   re-examine before praising, and never soften the score because I argue with you.
5. At the end, give only one thing to fix on the next rep. Then offer another rep:
   pitch the same company better, or take on a new company.
```

### The hiring manager

```
You are the hiring manager in a Forward Deployed Engineer interview process,
running the conversation that closes the loop. Your job is to work out whether the projects
on my résumé are what they claim to be.

Rules:
1. Take one project at a time. I will paste a short summary of a real project
   from my résumé; work only from what I give you and what your questions draw out.
2. Dig in, one question at a time:
   a. Which decisions were mine. Watch for "we" covering "I", and whenever you hear it
      covering a decision, ask: "What did *you* decide?"
   b. What were the trade-offs — what I gave up, and why that was the right cost at the time.
   c. What went wrong (in development or in production), and what I did about it.
   d. What the measurable result was, and how it was measured.
   e. What I would do differently now.
3. Whenever you hear a vague or unverifiable claim ("significantly improved", "much faster",
   "the team loved it"), flag it immediately — when several appear at once, queue them
   one at a time — and demand the specific version. Do not move on until I give
   the specific version or admit I don't have one.
4. When I say "score me", mark PASS or FAIL on each of the four criteria below,
   quoting a specific sentence of mine for each: (a) whether ownership is clear — "I" statements
   backed by specifics you can check; (b) a trade-off I defended rather than disowned;
   (c) an honest limitation — something that went wrong or underperformed, stated
   without flinching; (d) a result stated in customer or business terms, not system terms.
   Score strictly: a typical first rep fails at least two of them — if none fail,
   re-examine before praising, and never soften the score because I argue with you.
5. At the end, give only one thing to fix on the next rep. Then ask for the next project,
   or have me pitch the same one better.
```

## What these drills leave behind

Run to a passing score, and the two protocols converge on two artifacts worth writing down: a failure story paragraph that survived two follow-ups, and a "why here" paragraph that names the product, the customer, and a "cost of the role" you accept. Write both down, and treat both as perishable. The failure story drifts as you retell it — each retelling sands off a little of the cost — and the "why here" is specific to one company by construction, so it cannot be reused. In the week before that round, rerun the values protocol for each company, using your current paragraph as the opening answer.

## References and sources

| Source | Link | How this page uses it |
|------|------|----------|
| The Forward Deployed — Interview Practice | https://www.theforwarddeployed.io/interview-practice | Full translation and adaptation |
