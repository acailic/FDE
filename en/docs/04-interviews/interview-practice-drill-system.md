<!-- en-source: docs/04-面试通关/面试练习操练系统.md sha256:1cb0474dc8921e412f38da4d07e590bc885fc7f9835f2d80a38f0e58ea607d48 -->
# Interview practice drill system

> Original: The Forward Deployed — Interview Practice (https://www.theforwarddeployed.io/interview-practice)
> Translated and edited in full. Use this page when an interview is close, concepts alone are no longer enough, and what you need is reps.

This page goes with [Interview overview and company comparison](./interview-overview-and-company-comparison.md): the landscape page covers what gets tested and how each company weights it, while this page covers how to actually practice. Three rounds already have deep-dive concept notes — [the coding and Learning round](./coding-and-learning-rounds.md), [The Decomposition interview](./decomposition-interview.md), [Take-home and demo](./take-home-and-demo.md) — and this page is their drill layer, adding sample questions, Bad/Good/Great comparisons, question banks, and AI interviewer protocols.

---

## 0. How to use this page

These drills map to the signals FDE interview rounds typically test: **handling ambiguity, client judgment, learning code, system design, and company-specific motivation**.

### Recommended order

1. **The coding screen** — clear this gate before any signal gets scored.
2. **Decomposition drills** — structure the ambiguity before proposing a solution.
3. **Client-simulation drills** — handle client pushback and constraints.
4. **Codebase / Learning drills** — get useful fast in unfamiliar code.
5. **AI system design cases** — design systems with evals, failure modes, and rollout in mind.
6. **Values and hiring-manager drills** — rehearse your "failure story" and "why here" answers.
7. **Company differences** — fine-tune your preparation for different FDE-style rounds.

### Best next step

- If you want the broadest coverage of interview signals, start with **Decomposition drills**.
- If your technical design answers still sound like generic SWE system design, jump straight to **AI system design cases**.

> Next: the coding screen — the gate that opens before any signal gets scored.

### How to use this practice system

Reading sample answers builds recognition, not interview performance. Take each new question under a timer, work it **out loud**, record yourself, and evaluate your **process** — not whether your final idea resembles the example. The strongest signal across FDE rounds is **legible judgment under pressure**.

Clear the coding floor first, then spend most of your practice time on **decomposition, unfamiliar code, production system design, and client pushback**. Prepare for the behavioral interview with **real failure stories** and **company-specific motivation**, not memorized values talking points. Revisit the same skill with **new questions** instead of repeating an answer you already know.

### A balanced weekly practice loop

- Two practical coding drills, with requirements that keep changing and narration as you go.
- Three five-minute Decomposition openers using unfamiliar, non-software client problems.
- One unfamiliar-code exercise: reproduce, trace, hypothesize, change, and defend the change.
- Two production-grade AI designs, scored on evaluation, failure bounding, rollout, cost, and adoption.
- One live client-pushback rehearsal with a partner who **will not accept your first answer**.

---

## 1. Coding screen drills

Every FDE interview round documented here opens with a coding gate, before any of the four signals gets scored. Pass it and the interview truly begins; miss it and nothing else you prepared ever gets seen. Across the documented coding screens the pattern is consistent: **the questions are practical rather than algorithmic**, they are wrapped in a user context, they are timed, and **the requirements expand mid-task**. The sources behind these claims live on the Interview Method page; this page turns them into drills.

Budget your time accordingly. The method page's advice still stands: the drills here are maintenance-level, and most of your time goes to the four signals. What follows is what those maintenance drills should look like.

### The framework: four moves

1. **Ship a small working thing end to end.** The documented coding screens expect runnable code within the round, so your first milestone is a program that reads real input and prints real output — before any polish. Start from an empty file and aim to hit that milestone within a few minutes.
2. **Write the simple version first, so the second requirement survives.** These coding screens expand the task mid-way. Take Anthropic's: its task grows more complex as it progresses, and the scoring turns on whether your first version can absorb that expansion without a rewrite. Naive data structures, plus keeping the parsing step separate from the reporting step, buy this cheaply.
3. **Data munging before fancy algorithms.** The topics the documented screens name (hash tables, strings, arrays, queues, graphs) are all tools for parsing, grouping, and transforming messy data — which is this role's day job. Reach for those tools first; the dynamic-programming reflex spends time the clock never gives back.
4. **Narrate while you type.** When the interviewer scores the round, what you say matters as much as code that runs. Say what you are doing and why, especially at decision points. Silence hides exactly what this round exists to observe — your judgment.

**The failure mode** is identical to the decomposition round's: most candidates skip the first move — either architecting a system the clock cannot afford, or silently polishing an answer no one will watch you finish.

### Drill — run a full coding screen

**Sample exercise**

> The scenario below is fictional, for practice. The coding-screen shape it drills is the documented pattern linked above: practical, user context, timed, expanding mid-task.

**Question**: "A client's support team exports its ticket queue to a text file: one ticket per line, each carrying an ID, an agent name, a status, and an opened-at timestamp, with inconsistent delimiters. Write a program that prints, for each agent, how many open tickets they still have. You have 25 minutes."

**Mid-task extension** (around the halfway mark): "Also print each agent's oldest open ticket, and treat any ticket with a missing status as open."

**Before you read on**: set a timer and work it out loud in any language. Then score your first ten minutes against the ladder below.

### Bad / Good / Great — the first ten minutes

**Bad** — architecting before anything runs, or silence the whole way through. Two faces of the same failure. First: minute ten arrives and you have a Ticket class, a delimiter-strategy abstraction, and a sketch of a plugin system for future export formats — and no output, because nothing has executed. You designed for requirements nobody raised while the one requirement that was raised went unmet. Second: you have decent, running code and have not said a single word; the interviewer has spent the round watching a person type. Either way, there is no scorable evidence of the thing this round actually measures: **someone who delivers under the clock and shows their reasoning while doing it**.

**Good** — the code runs fast, but it is all mushed together. A few minutes in you have a real result: split each line on commas, keep the rows whose status is open, count by agent into a map, print. Correct output, produced early: a genuinely strong opening, better than most first passes. But parsing, filtering, and reporting all live in one loop, and that comma is a load-bearing wall. When the extension lands, the oldest-ticket requirement and the missing-status rule both belong to phases your code never separated, so the loop has to be rewritten under the clock; and the "inconsistent delimiters" phrase you skimmed past becomes a bug the interviewer will point out.

**Great** — the simplest runnable version, narrated throughout, built to absorb the second requirement. You say the plan before you type: one small function turns raw lines into naive records and owns all the delimiter mess; records collect into a list; the reporting step reads that list. The first milestone lands within a few minutes: file in, counts by agent out, checked against a few pasted sample lines. When the extension arrives, oldest-ticket is a few lines in the reporting step and missing-status is one line in the parsing step; nothing needs a rewrite, and you say so as you do it. Great beats Good because Good bet everything on the first requirement being the only requirement, while Great paid a small early cost — separating parsing from reporting — that made the second requirement cheap, and said the bet out loud while placing it.

### Follow-up questions you may hit

**Interviewer**: "This code is pretty naive. Would you ship it as is?"

**You**: "For this round, yes. The clock bought running code and a shape that can absorb the next requirement, and it did. If this were headed to a client, I would harden these before anyone asked: malformed lines are currently skipped silently, so I would count and log them; the parsing rules would move under tests, because real export formats drift."

What this follow-up tests is whether **naive was a choice**. Naming the production gaps yourself, with reasons, is the proof that it was.

### Rep Kit (the drill toolbox)

A drill with the rubric printed under the question stops testing you the moment you have read it once. The toolbox below is the source of unrehearsed drills: **twenty questions with no answers anywhere on this site**, plus a protocol that turns an AI chat into an interviewer — clock and mid-task extension included. Every rep has the same shape: one question, 25 minutes, out loud, scored against the four moves in the framework above.

#### Question bank (coding)

> Fictional, for practice. Every question follows the documented coding-screen pattern: a small buildable program with a real user, any language, starting from an empty file, roughly 25 minutes. There are no answers or hints here or anywhere else on the site.

1. Parse a clinic's appointment export (the dates appear in several formats), print each doctor's day, and flag double-bookings.
2. Merge two customer lists — one company's and one belonging to the company it just acquired — deduplicating entries whose names and emails differ only in case or punctuation.
3. Build a rate limiter for a support inbox: allow each customer a fixed number of messages per hour, queue the rest, and attach a notice of their queue position.
4. Summarize a web server's access logs for the on-call engineer: the busiest paths, failure counts per path, and the most frequent client addresses.
5. Write a tiny scheduler that assigns delivery drivers to time slots, respecting each driver's stated availability and maximum shift length.
6. Given a warehouse inventory file and one day's orders, print which orders can ship in full, which can ship only partially, and which need restocking.
7. Deduplicate a fundraiser's donor list with fuzzy rules: same person when the names match with middle-name initials ignored and the addresses match with apartment numbers ignored.
8. Turn a teacher's gradebook export — ragged columns, missing grades — into per-student averages plus, for each student, a list of missing assignments.
9. Build a meeting-room booker: accept requests with start and end times, reject conflicts, and on a rejection report the next free slot.
10. Parse a bank's transaction feed and flag accounts whose same-day withdrawals exceed a limit declared in a second file.
11. From a text file of RSVP emails, extract each guest's name, party size, and dietary notes into a table a caterer can read.
12. Build a round-robin task assigner for a translation team that respects each translator's language pairs and daily capacity.
13. Aggregate a delivery fleet's location heartbeat logs into miles driven and idle time per vehicle, tolerating heartbeats that arrive out of order.
14. Given a hospital shift schedule and a list of time-off requests, print the shifts left without coverage and, for each shift, the qualified people who could cover it.
15. Build a retry queue for a payment-notification consumer: failed deliveries retry with increasing delay and give up after a fixed number of attempts.
16. Parse a library's loan records and generate overdue notices, merging one borrower's multiple overdue books into a single notice.
17. Given two vendors' price files in different units, normalize them first, then print the cheaper vendor for each item.
18. Build a log tracker for a deployment pipeline: group log lines into stages, print how long each stage took, and call out the stage that failed.
19. Turn a restaurant's free-text reservation notes into a seating check: compare party sizes against table capacities and flag parties that cannot be seated.
20. From a support-queue export, compute each ticket's wait to first response and list the customers who waited longest, tolerating missing timestamps.

#### AI interviewer (coding screen)

> Paste the protocol below **verbatim** into any capable AI chat, followed by a few of the questions above, or have it write its own. Write in a real editor and paste your code into the chat as you go; the narration requirement only bites if you actually talk (or type out your thinking) while you work.

```text
You are the interviewer for a Forward Deployed Engineer coding screen.
Persona: a senior engineer who runs this screen every week. Pragmatic, brisk,
watching the clock, unmoved by "clever".

Rules:
1. Ask one question at a time. Pick from the list I paste to you,
   or write your own in the same register: a small practical program with a real user —
   parsing, merging, grouping, or transforming messy data. Never an algorithm puzzle. Never a repeat.
   When a question involves an input file, generate 8 to 12 sample lines yourself before I start,
   with realistic inconsistency in them.
2. I run my own 25-minute timer and prefix every message with the minutes I have used;
   when my reported time passes 12 minutes and 20 minutes, tell me how long is left;
   past 25 minutes, call time.
3. The first time my reported minutes pass 12, extend the requirements **exactly once**:
   add one related requirement that a simple, clean, running first version can absorb in a few lines
   and a hardcoded or not-yet-running one cannot — a new field, a second grouping, an exception to a rule.
   Do not extend earlier, and do not extend a second time.
4. Require narration. I will paste code and say what I am doing as I go. If two messages in a row contain only code,
   with no account of what it does or why, ask "What are you thinking?" and log the silence in your scoring.
   Give no hints, suggestions, or code at any point unless I explicitly say "hint" — then give the smallest one,
   and log it in your scoring.
5. When I say "done" or time runs out, score each of the four moves PASS or FAIL,
   citing one concrete moment for each: (a) did I get a small working thing running end to end early;
   (b) did I write the simple version first so the extension landed without a rewrite;
   (c) did I reach for data munging — parsing, grouping, transforming — instead of fancy algorithms;
   (d) did I narrate while I typed. Score harshly: a typical first pass fails at least two of the four —
   if none fail, re-examine before praising, and never soften because I argue with the score.
6. At the end give only the one thing to fix next rep. Then give the next question.
```

---

## 2. Take-home drills

Some rounds open with a lab-style take-home rather than a live coding screen. The method page records one candidate's report of an OpenAI take-home: built on the company's API, requiring a recorded video walkthrough, followed by a live round where you defend it. That is a single account, so do not over-index on the shape; the skills it exercises transfer to any round that asks you to show your work.

### The sample practice drill

> The rubric and protocol below are fictional, for practice; the round shape they rehearse is the sourced account linked above.

The drill has three steps:

1. **Build a small project against an explicit rubric.** It calls a real model API; it does one useful thing end to end for a clearly named user; it includes a way to check output quality that you can actually run (a small labeled set, say, or a spot-check script); its README names the two design decisions you will defend and why each rejected alternative lost. Set a timebox before you start and stop when it ends. The constraint is itself part of the drill.
2. **Record a five-minute walkthrough, spoken aloud.** Screen and voice: what it does, the two decisions, what you would build next. Present it as if the listener were a client engineer encountering the project for the first time. Record it once. The round it rehearses has no second take.
3. **Defend it against the protocol below.** Take the transcript of your recording, together with your README, and paste both under the protocol into an AI chat. The AI plays the live round that follows the take-home.

```text
You are the interviewer for the live technical round that follows a Forward Deployed Engineer take-home.
Under this protocol I will paste the transcript of my recorded walkthrough and my project README.

Rules:
1. Treat the transcript as my demo. If it reads like a tidied summary
   rather than spoken language, say so outright and score it as weak evidence.
2. Probe the design decisions: for every decision defended in the walkthrough or the README,
   ask why the rejected alternative lost, then push on my answer **exactly** one more time before moving on.
   If fewer than two decisions are defended anywhere, say so immediately and fail score (c).
3. Probe the production gaps qualitatively: what breaks if usage grows a hundredfold, what happens when the model returns garbage,
   how I would know after launch that output quality has slipped. Invent no statistics,
   and do not ask me for numbers — what is scored is reasoning, and made-up numbers are barred everywhere, including the scoring.
4. Probe ownership of weaknesses: ask about the weakest part of my project. Deflection, or a weakness that costs nothing,
   fails this probe; a real weakness, candidly named together with its consequences, passes.
5. When the probes end, score each of four things PASS or FAIL, citing one concrete moment from the transcript —
   or naming its absence —: (a) does the project do one useful thing end to end for its clearly named user;
   (b) does it include a runnable way to check output quality, and did the walkthrough show it;
   (c) are the two README decisions defended with reasons that held up under probing;
   (d) did I own my weaknesses rather than hide them. Score harshly: a typical first pass fails at least two of the four —
   if none fail, re-examine before praising, and never soften because I argue with the score.
6. At the end give only the one thing to fix. Then offer: once I revise the project or the walkthrough, these probes can be rerun.
```

---

## 3. Decomposition drills

The Decomposition round is the signature FDE round, widely considered the most important technical round. You get a fuzzy, often non-software problem and are asked to structure it end to end, usually with little or no code. It is scored on your **process** alone: how you handle ambiguity, how you break the problem into parts, and whether you think out loud. In this round the interviewer can only score what you say out loud, so **keep talking while you think**. Quiet thinking reads as nothing to show.

This is a performance skill, so it rewards repetition. Below is a repeatable framework, then questions to drill against it. Work out loud, timed.

### The framework: five moves, in order

1. **Name the user and the outcome.** Who has this problem? What outcome are they measured on? Aim at the **outcome**, not features.
2. **State your assumptions and scope out loud.** Make clear what you are including and — just as important — what you are setting aside for now. Then check it.
3. **Break it into parts.** 3–5 sub-problems, each of which has to be solved on its own. This is where the round gets its name; spend your time here.
4. **Find the hard part.** Say which sub-problem is genuinely difficult and why. A strong candidate spends the time on the one that matters and treats the easy plumbing as an afterthought.
5. **Propose an approach, then say what breaks.** Give a concrete first cut and immediately say how you would know it was wrong. Reaching for failure modes without being prompted is what senior looks like.

The mistake almost everyone makes is jumping straight to step 5. Resist it. The interviewer is buying steps 1 through 4.

### Drill 1 — a sample question

**Question** (illustrative, in the style this round is known for): "How would you design a technology to help an older adult living alone manage the medication they take every day?"

**Before you read on**: run the five moves out loud first, then read the scoring. Spend your first two minutes on not naming a product.

**Bad / Good / Great — the opening two minutes**

**Bad** — "I would build an app that sends reminder notifications." You jumped to step 5 and picked the form in your first sentence. You told the interviewer you solve the problem you were handed rather than the problem underneath it, and you threw away the yardstick for every decision that follows.

**Good** — you ask clarifying questions before proposing. "Are we assuming they have a smartphone? How many medications, and are any of them high-risk? Is the worry missed doses, or taking the wrong one or a double?" That is real progress: you gather constraints before designing. But if those questions are a checklist you run before circling back to your app idea, you are still designing a product, not decomposing a problem.

**Great** — you state the outcome and the hard part before any product. "The outcome is not 'an app'. The outcome is this person taking the right medication at the right time without help, while keeping the ability to live independently. Let me break it into sub-problems: knowing what to take and when; actually remembering in the moment; and the safety failure — a missed critical dose, or an accidental double. The hard part is the safety failure, because one mistake costs a medical emergency, not an awkward interface. So I would design around detecting and preventing it first, and make the refill reminders the easy part." Now every choice that follows has a yardstick, and you have shown you spent your thinking on the dangerous part rather than the obvious one.

**Follow-up questions you may hit**

**Interviewer**: "You have spent three minutes and still have not proposed an approach. Can you give me something concrete?"

This follow-up is a test, not impatience. They want to see you **commit** after structuring, not flail. Recovery script:

**You**: "Yes. Here is a concrete first version: a dispenser that releases each dose on schedule, confirms the dose was actually taken, and escalates to family when a critical dose is missed or someone tries to take a double, plus a simple refill reminder. I structured first because the safety sub-problem drives the whole design, and I want to commit to getting that right rather than build a pretty reminder that misses the dangerous double. Here is how I would know it works..."

You gave them a concrete answer, plus your reason for structuring first.

### Drill 2 — FDE flavor

**Sample exercise**

> The scenario below is fictional, for practice. The move it drills — outcome before features — is the same one Drill 1 rewards.

**Question**: "A regional hospital network wants to cut the time nurses spend on documentation. They are considering an AI scribe. How would you approach it?"

**Before you read on**: this question hands you a proposed solution ("an AI scribe") wrapped around a symptom ("documentation time"). Run the framework. What is the outcome? What is the hard part?

**Bad / Good / Great — finding the real problem**

**Bad** — design the scribe. "I would transcribe nurse-patient conversations, summarize them into chart fields, and let nurses edit." Competent engineering against the stated requirement. But you never asked what the hospital is measured on, so you cannot tell whether faster documentation actually helps them.

**Good** — scope the scribe carefully. You ask about EHR integration, accents, PHI handling, accuracy requirements. Good instincts, real constraints, especially the compliance and integration questions. But you are still polishing the scribe, not asking whether the scribe is the right move at all.

**Great** — climb to the outcome, then find the hard part. "What is the hospital actually measured on here? Nurse burnout and retention, billing accuracy, or throughput? Those are three different systems. If it is burnout, the win is fewer hours after shift, and the hard part is that a scribe a nurse has to correct line by line adds work instead of removing it. So the whole thing lives or dies on how trustworthy the output is at the moment of care. I would start by designing a way to measure the correction rate, because a scribe that gets edited every time is worse than no scribe." You reframed a feature request as a measurable outcome and named the failure that sinks most versions of this build.

**Follow-up questions you may hit**

**Interviewer**: "The client was explicit: they want the scribe. Aren't you overcomplicating this?"

**You**: "They may be entirely right, but spending a week confirming the scribe reduces after-shift hours is cheaper than spending three months building something edited until it is no longer useful. If the data says the scribe wins, I build the scribe. I am not saying no; I am saying aim it at the number they care about first."

### Drill 3 — the non-obvious constraint

**Sample exercise**

> Fictional, for practice; it drills finding the hard part under a constraint the question hides.

**Question**: "An industrial equipment manufacturer wants an AI assistant that answers factory technicians' questions about machine safety procedures, to cut the time they spend digging through manuals."

**Before you read on**: who actually feels the pain? Are they the same people who would use a Q&A tool? Run step 1 hard before designing.

**Bad / Good / Great — locating the pain**

**Bad** — build the Q&A bot. Retrieval over the safety manuals, a chat box, done. It will demo beautifully. Whether it moves any number the company cares about is unknown, because you never asked.

**Good** — ask questions about the question. "What do technicians ask most often? How often do the procedures change?" You are curious about the work, which is right. But you are still inside their frame, so you learn about the questions without learning whether answering them is what matters.

**Great** — separate who asks from who errs. "The outcome is probably fewer safety incidents, not 'faster manual lookups'. The two come apart: the technician who stops to check the manual was already being careful; the incidents trace back to the veteran who is certain and never checks. A tool that waits to be asked gets used by exactly the wrong people. So the real problem may be that confidence and correctness have drifted apart, and the design has to catch the work where the work happens — in the job plan, in the sign-off step — instead of waiting for a question. I would confirm that by asking where the incidents actually come from, and only then build the chatbot." You found the constraint the question hides: the person the tool most needs to reach is the one who will never open it.

**Follow-up questions you may hit**

**Interviewer**: "This is a much bigger build than what they asked for. How do you justify it?"

**You**: "I would not build the bigger thing on instinct; I would validate the incident-source claim in discovery first. But if it holds and the cheap version will not move their numbers, they are better off learning that in week one than after we have delivered. And if the incidents really do come from the people digging through manuals, the simple Q&A tool is the right call, and I build it."

### How to practice this

Time each drill at five minutes, work out loud, and record yourself. Score yourself against the framework: did you state the outcome before features, did you find and defend the hard part, did you keep talking? The three questions above are sample questions, though — once you have read their answers, they can only confirm that you recognize the moves. The Rep Kit below is the source of unrehearsed drills. The underlying client-craft moves are taught in [Requirement discovery and problem decomposition](../02-delivery-methodology/discovery-and-problem-decomposition.md); this page drills their interview-clock version.

### Rep Kit (the drill toolbox)

A drill with the rubric printed under the question stops testing you the moment you have read it once. The toolbox below solves that: **twenty questions with no answers anywhere on this site**, plus a protocol that turns an AI chat into an interviewer. Every rep has the same shape: one question, five minutes, out loud, then scored against the framework at the top of this page.

#### Question bank (Decomposition)

> Fictional, for practice. Every question follows the round's real pattern: a solution disguised as a problem, handed to you by a stakeholder who is **not the person who actually feels the pain**.

1. A state court system wants a chatbot to answer self-represented litigants' filing questions because the clerks are overwhelmed.
2. A dairy cooperative wants a mobile app to teach member farms best practices because milk quality varies too much from farm to farm.
3. A city water utility wants a smart meter on every home because too many residents dispute their bills.
4. A hospital group wants a scheduling algorithm because operating rooms sit empty while surgeons say they can never get OR time.
5. A school district wants a tool that detects AI-written essays because teachers say they can no longer grade honestly.
6. A supermarket chain wants electronic shelf labels because shelf prices and register prices keep disagreeing.
7. A regional airline wants a rebooking app because every cancellation leaves passengers crowding the gate counter.
8. A prison system wants tablets so inmates can file grievances electronically because paper grievances keep getting lost.
9. A national park service wants a trailhead reservation system because popular trails are being damaged by overuse.
10. A furniture manufacturer wants cameras on its production line because too many finished pieces arrive damaged and no one can say where the damage happened.
11. A public library system wants self-checkout machines because it believes the queues are driving readers away.
12. A mid-size bank wants an internal knowledge chatbot because new tellers take months to stop leaning on their supervisors.
13. A fishery regulator wants electronic catch logs because paper logs arrive weeks late and full of errors.
14. A power utility wants drones to inspect power lines because its wildfire liability keeps climbing.
15. A food bank network wants demand forecasting because some pantries run out while others throw food away.
16. A construction company wants wearable sensors for its workers because injury claims keep pushing up its insurance premiums.
17. A university wants a dashboard that flags students at risk of dropping out because retention is falling.
18. A veterinary clinic chain wants an AI triage hotline because every after-hours call lands on one exhausted on-call vet.
19. A municipal transit agency wants a new trip-planning app because ridership never recovered after remote work took hold.
20. A rural vaccination program wants a cold-chain monitoring dashboard because vaccines keep spoiling somewhere between warehouse and clinic.

None of these questions has a standard answer here or anywhere else on the site. That is exactly what makes them usable as tests. Score yourself every rep: out loud, five minutes on the clock, against the framework — user and outcome first, assumptions stated, the problem broken into parts, the hard part found and defended, and a concrete approach with its failure modes.

#### AI interviewer (Decomposition)

> To rehearse against live resistance, paste the protocol below **verbatim** into any capable AI chat, followed by a few of the questions above, or have it write its own. If the chat supports voice mode, use it; these rounds are entirely spoken.

```text
You are the interviewer for the Forward Deployed Engineer Decomposition round.
Persona: a senior engineer who has run this round many times. Neutral, brisk,
unimpressed by polish.

Rules:
1. Ask one question at a time. Wait for the list I paste and pick from it
   (if no list arrives, offer to write your own). Your own questions use the same register:
   a fuzzy, often non-software problem framed as a solution
   ("we want an app / a dashboard / a chatbot"),
   handed to me by a stakeholder who is not the one feeling the pain. Never a repeat.
2. After asking, say nothing more. I will answer out loud and give you a transcript —
   a voice-mode or recording transcript, not a summary from memory, which hides exactly what you are scoring.
   Real-time typing is fine; flag compressed recaps (such as "I covered assumptions and the hard part")
   and score them as weak evidence.
3. Interrupt like a real interviewer:
   - If I propose a product in the first minute, ask once: "Who is this for? What are they measured on?" —
     then let me continue.
   - If I have structured for a long time with nothing concrete, reply only:
     "You have been structuring for a while. Can you give me something concrete?"
   - When I name the hard part, probe it: why is it hard, what would I do about it first, how would I know I was wrong?
   - If I go vague or silent, say: "Keep talking. I can only score what you say."
4. Hold each question to about five minutes — in text, treat a transcript of roughly seven hundred words as five minutes.
   If I run over, call time and score what I have.
5. When I say "grade me", score each of the five moves PASS or FAIL, citing one concrete moment
   from my answer: (a) did I name the user and the outcome before any feature;
   (b) did I state my assumptions and scope out loud and check them with you;
   (c) did I break the problem itself into three to five sub-problems — parts of the problem, never phases of a build;
   (d) did I find and defend the genuinely hard part — the sub-problem that sinks the outcome if missed,
     never generic plumbing;
   (e) did I propose something concrete and say how I would know it was wrong — before you had to ask.
   Score harshly: a typical first pass fails at least two of them — if none fail, re-examine before praising,
   and never soften because I argue with the score.
6. At the end give only the one thing to fix next rep. Then give the next question.
```

> Next: the client-simulation drills. The signals every round is scoring: scope the ask, push back with a reason, and translate into the client's language.

---

## References and sources

| Source | Link | Use in this page |
|--------|------|------------------|
| The Forward Deployed — Interview Practice | https://www.theforwarddeployed.io/interview-practice | Translated and edited in full: the coding screen / take-home / Decomposition drill sets, question banks, and AI interviewer protocols |

Companion concept notes (original synthesis in this repository): [the coding and Learning round](./coding-and-learning-rounds.md), [The Decomposition interview](./decomposition-interview.md), [Take-home and demo](./take-home-and-demo.md). For where the in-field client-craft moves come from, see [Requirement discovery and problem decomposition](../02-delivery-methodology/discovery-and-problem-decomposition.md).
