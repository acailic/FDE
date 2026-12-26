<!-- en-source: docs/09-面试题/10.客户面手艺/21.范围外需求.md sha256:5bb44bcaa96b2527385223116ad76ac37819178c54c345e9414a97a77b59b71c -->
# You are alone at the client site. The client asks for something out of scope, and your team is asleep in another time zone. You have to decide now.

This is a pure test of independent decision-making: no one to consult, the client is waiting, and the scope boundary is right in front of you. Strong candidates answer with a **decision framework**, not a gut feeling. Here is that framework.


---
### Question 20
You are alone at the client site. The client asks for something out of scope, and your team is asleep in another time zone. You have to decide now.


**One-sentence summary (TL;DR): have a decision framework instead of guessing: assess reversibility and blast radius, and distinguish between doing the work and making a commitment. Be willing to spend effort (prototype the reversible request right now), but never commit lightly (scope changes go through your engagement lead); and leave a written record before you sign off.**

## How to answer
This is the distilled FDE independent-decision test. The job is to exercise judgment on the company's behalf while you are on-site, far from the team. The interviewer is not looking for a simple “yes” or “no”; they want to see you lay out a clear decision framework the moment the question ends. Deciding case by case on gut feel is how companies get burned. The sound framework weighs three factors — **reversibility, blast radius, commitment risk** — and separates “doing something helpful” from “promising something to the client” — that is where nearly all real-world risk lives.

### A strong example answer
“My framework has three checks, and I can run them in 30 seconds in a hallway.

First: is this reversible? If the request is read-only, runs inside a sandbox, or can be undone — exporting one extra report, writing a short prototype script against data I already have access to, drafting an analysis — I lean toward doing it. If the operation touches production, moves data somewhere new, or cannot be undone, the answer is ‘I can't do that tonight,’ even if the moment is awkward.

Second: if I am wrong, how big is the blast radius? A wrong report: embarrassment. A change made alone at 7 p.m. to a bank's production environment: tomorrow's headline. Anything touching a security boundary, PII, money movement, or another team's system gets the same reply — ‘I'll have an answer for you tomorrow morning’ — no exceptions, no matter how friendly the client is.

Third: am I doing the work, or making a commitment? This is the trap hidden in the question. Spending two hours to build something useful is recoverable even if it goes wrong. But saying ‘sure, we can add that to this deployment’ turns it into a fixed item in the contract and the plan, and my team inherits it the moment they wake up.
I will spend the effort, but I am careful with commitments: ‘Tonight I can build you a rough version to prove feasibility and help us get a handle on it. As for whether this belongs in the scope of this engagement, I'll set up a conversation between your project lead and my manager this week to confirm.’”

Applied to this scenario: the operations lead asks me to also pipe their inventory data into the pipeline we are building. Broadly reversible, medium blast radius — the real risk is the commitment.


Here is what I would say: “Here is what I can do tonight: prototype it against a sample data export to find out whether the approach actually works, and you will see the result tomorrow. What I cannot do is unilaterally fold this into the project scope — that needs your point of contact and my manager to confirm together on Tuesday, and I will set up that conversation.”
Then the non-negotiable part: leave a written record before signing off. Message my manager stating what the client asked for, what I did, what I deliberately did not do, and what awaits a decision. The core goal: thanks to the time difference, the team is informed rather than ambushed by a sudden surprise.

There are two things I would never do: hide the client's request to avoid an awkward moment, or flatly refuse every request so the client stops coming to me. Both throw away the advantage of being on-site — the client is willing to hand raw requests directly to you.

| Self-check | If it holds (yes) | If it doesn't (no) |
| ---- | ---- | ---- |
| Can this be undone tomorrow? | Do it, leave a record, brief the team when they are back online | Do not decide alone |
| Does it change the project scope, the quote, or make a commitment? | Not my call. Explain the situation tactfully and give a time for a firm answer | You can proceed |
| Does it touch security, data handling, or access rights? | Stop immediately, no matter how hard the client pushes | You can proceed |
| Would you be willing to read this decision aloud at the next team meeting? | Proceed | Don't do it |

---
A strong answer is not “I would do it” or “I would wait.” It lays out the checks, walks through the judgment logic out loud, and states plainly: I would rather deliver one small no now than a major surprise on Monday.

### Follow-up questions the interviewer might ask
- “This request came straight from the client's senior stakeholder, and it is urgent.”
  Seniority and urgency do not change the framework, only the phrasing: still do the reversible validation work first, and frame the rest as “I'll have a formal answer for you tomorrow morning” rather than a flat “no.”
- “You build the prototype, it works great, and then your manager is furious about scope creep.”
  Own the communication gap without reversing the judgment: with a written record in place, prototyping itself was the right call; hold to the framework, take the feedback, and recalibrate your judgment.
- “What if saying ‘I can't do it tonight’ loses us the deal?”
  Voice your doubt about the premise directly: deals are rarely lost over a reply that is 12 hours late; but casual commitments made on the spot destroy engagements all the time.

### Common mistakes
- Answering by subjective feeling alone (for example, “I'd go with my judgment”) with no clear, repeatable framework — the framework itself is the answer.
- Playing the hero with an irreversible operation just to please the client. Interviewers at companies like Palantir keep plenty of real cases of employees like that leaving a mess for others to clean up.
- Flatly refusing every request until the team wakes up. That is not judgment, it is inaction — it wastes the value of having you on the client's site.
- Doing the right thing and telling no one. An undocumented unilateral decision destroys trust even when it happens to work out.

---
The distinction between “doing the work” and “making a commitment” is the core of this framework. One thing worth stating explicitly: the damage almost never comes from the prototype itself — it comes from this sentence: “Sure, we can add that in.” Two hours of prototyping is recoverable; a verbal promise to expand the scope becomes fixed planning that your team inherits the moment they wake up. **Be willing to spend effort, careful about commitments**; and the written record you leave is what keeps the team informed instead of blindsided by the unexpected.
