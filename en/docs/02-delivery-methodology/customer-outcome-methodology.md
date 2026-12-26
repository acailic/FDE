<!-- en-source: docs/02-交付方法论/客户成果方法论.md sha256:da3cb14f7a0b2a04aa378d57135cd65253cd32a7f83a8c6ddcfd8204ece04f08 -->
# Customer Outcomes Methodology

> Original source: the "Customer Outcomes" section of theforwarddeployed.io — the **complete methodology course** covering the full FDE customer lifecycle.
> Relationship to the existing files: [Discover → Design → Deploy → Review](./discover-design-deploy-review.md) is the main skeleton; [Requirement discovery and problem decomposition](./discovery-and-problem-decomposition.md), [Customer communication and resistance handling](./customer-communication-and-resistance-handling.md), and [Consulting mindset and the soft skills stack](./consulting-mindset-and-soft-skills-stack.md) are distillations/summaries. This file is the **complete course** (with case drills, Bad/Good/Great comparisons, line-by-line dialogue, and "before you read on" questions) — complementary to them, not a duplicate.

---

This section walks through the FDE customer lifecycle: from discovery and scoping, through ROI, adoption, and production handover, to reusable product learning. It teaches the part of the FDE skill set that standard software engineering interview prep usually misses — turning a vague customer ask into a system that is **live, adopted, and valuable**.

This section answers one practical question:

> Can you be accountable for the implementation and also for the **outcome**?

**Recommended reading order**

1. **Discovery** — find the real problem behind the request.
2. **Scoping & Solution Architecture** — shape a deployable first version.
3. **Translating to ROI & Risk** — explain why this matters.
4. **Driving Adoption** — get the system truly used, not just built.
5. **Handover & Scale** — let the outcome survive past the first deployment.
6. **Build the Evidence** — turn real work into credible interview evidence.

**Best next step**: to master the client-facing operating model, start with Discovery; if your main gap is "proving I have done FDE-shaped work", jump straight to Build the Evidence.

---

## 1. Overview

### The forward-deployed customer engagement lifecycle

The lifecycle starts before architecture. **Discovery** surfaces the users, workflows, consequences, and metrics behind the stated request. **Scoping** turns that understanding into a narrow first release with explicit dependencies and risks. **Translating to ROI and risk** wins sponsorship. **Adoption** makes the system part of real work. **Handover** leaves the customer able to run and extend it without a long-term dependency on the original team.

These stages are not "project-management decoration" wrapped around engineering. They determine what gets built, which failures matter, what quality bar counts as enough, who must trust the result, and whether the deployment produces reusable product learning. A system that is technically elegant but skipped the lifecycle can still be a failed FDE engagement.

### Evidence interviewers look for

- A moment when you changed the problem definition after learning how users actually work.
- A scoping decision that protected the outcome while declining attractive but unnecessary work.
- A technical trade-off explained in the customer's units of value or risk.
- A launch where adoption, training, operations, or ownership counted as much as the code.

> Note on the example: the engagement below is a **synthetic case**, built to teach these moves. The dialogue is fictional, not a transcript, and contains no statistics. (Real, cited deployment cases live in the Engagements section; this section teaches the craft through annotated examples like this one.)

---

## 2. Discovery

Discovery is the first stage of every engagement, and the one most engineers skip. Someone hands you a problem and you can immediately think of three ways to build it; the urge is to "get started right away". **Resist that urge.** What the customer hands you is the problem they can articulate — and that is almost never the problem you are actually being paid to solve. Discovery is the work of finding the gap between the two before you write a single line of code.

This is the part of the job the AI Engineer never does. Done well, the build shrinks, because you build the right thing the first time. Done poorly, you ship something that "runs, demos well, and nobody uses".

### The core

**The stated problem is rarely the real problem.** Your job in discovery is to find the real problem by **observing the work itself**, not by reading a spec. Until you can name the outcome the customer is actually measured on, and hear the same pain from the **people who do the work** (not just whoever bought the project), your discovery is not done.

### Before you read on

> A regional logistics company invites you in. The VP of Operations says: "We want an AI assistant that answers dispatchers' questions about transportation regulations. They waste too much time looking things up."
>
> Write down the three questions you would ask first. Then read on.

Most engineers take that sentence and immediately start designing: a retrieval system over the regulations, a chat interface, maybe a fine-tune on top. Hold on. **Every** element of that sentence is a solution ("an AI assistant") wrapped around a symptom ("wasting time"). You do not yet know what the problem is.

### Move 1: separate the request from the outcome

What the VP wants is a Q&A assistant; that is the **request**. Underneath every request sits an **outcome** that someone is actually accountable for — the thing his boss measures him on. Your first job is to climb from the request up to the outcome, because **the outcome is what you end up being measured on too**.

That climb is one question, asked several times over: **"If this really works, what changes for you?"**

> You: "Suppose the assistant is perfect and dispatchers get correct answers instantly. Three months out, what is different for you?"
>
> VP: "Compliance holds would go down. When a dispatcher gets a hazmat route wrong, the freight gets flagged and held at an inspection point. That is the number my boss asks me about."

That answer just changed the entire project. The request was "answer questions faster"; the outcome is "fewer compliance holds" — **these are not the same system**. A faster lookup tool might never reduce holds, because the dispatchers who cause holds are not the ones who stop to look things up; they are the ones confident they already know the answer.

### Bad / Good / Great — the first question of discovery

**Bad** — "What data do you have and where is it stored?" You have already started building. It is the engineer's reflex, and it tells the customer you stopped listening as soon as you heard "retrieval system". You will get a list of data sources and build a system that answers a question no important person is asking.

**Good** — "Can you tell me more about the questions dispatchers are asking?" Better: you are curious about the work itself. But you are still inside the customer's frame. You will learn a lot about the questions and nothing about whether answering them actually moves that number.

**Great** — "If this worked perfectly, what would be different for you three months out?" You have moved past the request to the outcome the buyer is measured on. From here on, every later decision has a yardstick: does this reduce compliance holds? When you later argue hard that build time should go to the hard hazmat routing cases instead of easy FAQs, **this is the sentence that wins you the argument** — because the VP told you himself that it is the number that really matters.

### Move 2: follow the work, not the spec

Now you have the outcome from the buyer. But the buyer does not do the work. The next step is the one engineers find most uncomfortable, and the one that separates a Forward Deployed Engineer from a vendor: **go sit with the people who actually do the work**. Not a requirements meeting — the actual desk, the actual shift.

You spend a morning sitting next to two dispatchers. The first is new; she does exactly what the VP described: stops, looks things up, slow but careful. She would barely use your tool — she double-checks everything anyway.

The second has been doing this for fifteen years. He is fast, confident, and never looks anything up — it is all memory. Watching him, you notice he consults a laminated card taped to his monitor, last updated who knows when. That morning he routes two loads the way he always does. You sit there unable to tell whether either one is "a hold waiting to detonate". **Neither can he.**

That is the real problem, and no one will ever tell you — because **the person causing the holds does not know he is the one causing them**. The dispatchers who would use a Q&A tool are not the ones creating holds. The dispatcher creating holds does not ask questions; he is confident. A tool that "waits to be asked" gets used by exactly the **wrong** people.

The real problem is: **confidence and correctness have diverged, and nothing in the workflow catches it.** That reframes the whole system: what you need is not a chatbot dispatchers "choose to consult"; it is something that watches routing decisions **as they are made** and quietly flags the ones that smell wrong — **without making a fifteen-year veteran feel he is being second-guessed**. That last constraint is itself a separate design problem you now know you need to solve.

### The pushback you will get

When you bring this reframing back, the buyer often pushes back:

> VP: "I asked for a Q&A assistant. Now you're telling me you want to build something that surveils my dispatchers? That is harder to sell internally."

Do not retreat to the easy build. Hold up the outcome, because it is the one they handed you:

> You: "You told me the number that really matters is compliance holds. A Q&A tool only helps the dispatchers who already stop to double-check, and from my morning on the floor, those are not the people causing holds. If we build the assistant exactly as requested, it will demo beautifully and it will not move your number. I would rather build the thing that moves the number. Here is how I keep it from feeling like surveillance..."

This is the forward-deployed move: **you use their own stated outcome to argue against their own stated request**, and you come back with the next question already half-answered. This is not obstruction; it is refusing to let them pay for something that will not work.

### What "done" looks like in discovery

You can leave discovery when you can state the following in plain language a non-engineer would nod at:

- The outcome the buyer is measured on. (Compliance holds, not "answer speed".)
- Who actually feels the pain, confirmed by observing them, and whether they are the people the buyer named. (They are not.)
- The real problem, usually a reframing of the request. (Confidence ≠ correctness, and nothing catches the gap.)
- One sentence on why the obvious build is the wrong build. If you cannot say that sentence, you have not done discovery — you have taken an order.

### Going deeper

The veteran dispatcher is the whole engagement in miniature. **The person who needs the system most is the one most certain he doesn't**, and your build, your rollout, and your adoption strategy all have to bend around that fact. Discovery is where you find that person; adoption, a later stage, is where you win him over without making him feel replaced. **Discovery digs up the insight; adoption spends it.**

### The transferable pattern

Climb from the request to the outcome, then go watch the work until the real problem contradicts the request. Every engagement has this shape: someone hands you a solution disguised as a problem; the person who bought it is not the person in pain; the truth is on the floor, not in the conference room. **The deliverable of discovery is not a requirements document; it is a reframing you can defend in one sentence (about the outcome — the one they handed you).**

> From the original: Next: Scoping & Solution Architecture — turn this reframing into a system you can actually commit to building, and say no to the three things it is not.

---

## 3. Scoping & Solution Architecture

> Note on the example: this lesson continues the synthetic case from Discovery — the regional logistics company, the compliance holds, the confident veteran dispatcher. The dialogue is fictional, for teaching, and contains no statistics.

Discovery handed you a reframing: the real problem is not "slow lookups" but a fifteen-year veteran routing hazmat from memory, sometimes wrong, and nobody able to catch it. **Scoping is where that reframing becomes a system you will actually commit to building.** The harder part: this is where you say no to the three adjacent options it is not.

The mistake engineers make here is the opposite of the discovery mistake. In discovery you were impatient to start; in scoping you are tempted to build everything: the reframing, plus the original request, plus the two good ideas that popped up along the way. A scope that tries to take on everything ships late, demos like mush, and moves no number.

### The core

**Narrow the scope to that one outcome, and cut loudly everything that does not serve it — giving the reason the customer handed you.** A good scope is mostly a list of what you are not building, and why. Architecture then emerges naturally from the **one thing** you kept: design for the outcome, and let the constraints surfaced in discovery determine the shape.

### Before you read on

> You go back to the VP. On the table are four options: (a) the route-checking system from discovery; (b) the Q&A assistant they originally asked for; (c) a dashboard the VP once mentioned wanting; (d) not just flagging but auto-correcting routes.
>
> Which one do you commit to? And how do you say no to the other three without losing the room?

You commit to (a), and the first version is **only** (a). You say "no" to the rest by tying every "no" to the outcome the VP has already told you matters. Here is how it works.

### Move 1: commit to only that one thing

The outcome is fewer compliance holds. Of the four options, **exactly one** moves it directly: catching risky routing decisions at the moment they are made. So that is the commitment, stated plainly:

> You: "Here is what I will build first: a check that watches each routing decision the moment it is entered and flags the ones that look risky before the freight ships. That is the thing that can reduce holds. I want to build this well, get it live, and only then build anything else."

Naming the first version narrowly is not timidity; it is how the thing that really matters gets built well while it still has all of your attention. And it hands every "no" that follows a reason.

### Move 2: say no with subtraction plus a reason

Now for the three "no"s. Each one declines by holding up the outcome, not by arguing preference:

> VP: "What about the Q&A assistant I originally asked for?"
>
> You: "We can add it later, but on its own it does not reduce holds. That is what we learned on the floor. The people who would use a lookup tool are already the careful ones. Let's not spend the first eight weeks on a version that demos well and does not change your number."
>
> VP: "What about the dashboard?"
>
> You: "Worth doing, but only after the flagging works. A dashboard for 'a system that has not caught anything yet' is a dashboard full of zeros. Let's earn the data first, then display it."
>
> VP: "Why only flag? Why not just auto-correct the routes?"
>
> You: "Because a system that silently rewrites a fifteen-year veteran's freight is the fastest way to get the whole thing switched off. We flag first, a human decides, we earn trust, and we automate later — if the data really says we should. Auto-correction is a v3 conversation, and only once flagging has proven itself."

Every "no" lands on the outcome or on a constraint you surfaced in discovery. None of them is "I don't personally feel like it".

### Bad / Good / Great — presenting the scope

**Bad** — "We'll build all four; here's the timeline." Saying yes to everything reads as either inexperienced or afraid to push back. The build comes in late and unfocused, and when it slips you will cut the wrong things under pressure.

**Good** — "We start with the flagging system and do the rest in phases." You open with the right first thing and imply an order. Solid. The gap: you did not defend the cuts, so the VP never truly owns the reason, and the Q&A assistant will be back on the table next week.

**Great** — "One thing first: the flagging system, because it is the only option that reduces holds. The Q&A tool never touches that number; the dashboard needs data we do not have yet; auto-correction gets switched off before we've earned trust — so those go later, in this order, each with a trigger." You committed, you cut, and every cut is anchored to their outcome. The scope is now a **joint decision**, not your preference, and it survives the next meeting.

### The pushback you will get

> VP: "My leadership expects something impressive to demo. A lone flagging feature sounds too thin."
>
> You: "I hear you. Here is a demo that lands: a real routing decision gets entered, the system quietly catches the one that would have become a hold, and you show a hold that did not happen. That will move your leadership more than a chatbot, because it is the number they care about, being moved. 'Demos well' and 'makes your boss feel good' are not always the same thing, and I will optimize for the latter."
>
> VP: "My boss will ask where the AI is. A flag that says 'at risk' looks like a spreadsheet rule. Where is the AI he approved?"
>
> You: "Fair. That is a presentation problem, not a scope problem, so let's not solve it by building the wrong thing. In the demo, when it flags a route, show the reasoning: 'This one matched a hazmat reclassification rule that changed in March. Here is that rule, and here is the freight it caught.' — That is reasoning a spreadsheet cannot do. It reads as AI, and it reads as AI on the feature that moves your number. **Making the real thing 'read as AI' beats building a flashy chatbot — one that looks like AI and changes nothing.** If he still wants a shinier surface afterwards, we add it as follow-on scope once flagging has proven itself. I just won't lead with it."
>
> VP: "Even with the reasoning shown, it is still one text box. My boss has sat through six vendor demos with agents and dashboards, and I walk in with a route that turns red? I need something that looks like what we paid for, or I'm the guy who bought a rules engine."
>
> You: "Fair. That is genuinely mine to carry, and I won't make you hold it on optics alone. So here is a real concession: I will add a visible surface to v1 — a live board that accumulates 'holds avoided' as flags fire, so the demo is not a route turning red but a number climbing that your boss cannot get from a spreadsheet. That is real scope, about a week of build I hadn't planned, and I would rather spend it than watch the thing that works die for demoing too thin. I'll give you the **real** surface instead of the **fake** one. The chatbot, I'm still not building."

The move: this time you **actually gave up scope** — a week of work you would rather not spend — because the VP's credibility with his boss is a real constraint, not just noise. That is the difference between a real concession and a symbolic one: **it costs you something.** You held the line (declining the useless chatbot) while giving up a real, useful surface. When the customer's neck is on the line, "trust the substance" is not enough; you buy down their risk with something real.

### From scope to architecture

Architecture now emerges from the one thing you kept, shaped by the constraints discovery surfaced:

- **It has to watch the decision as it is made** → it hooks into the route-entry entry point, not a standalone chat app a veteran will never open.
- **It must not feel like surveillance** → flags are quiet, shown to the dispatcher first, framed as "a second pair of eyes" rather than "a report to management". This social constraint is a real design requirement; write it down now so you don't bolt it on later.
- **A human decides** → the system flags and explains; in v1 it never reroutes on its own. That is a guardrail, and it is exactly what makes adoption possible.
- **You must know it is working** → from day one it logs flags and outcomes, so you can later show "holds avoided". That is evaluation and observability built in from the start.

You did not draw an architecture and then defend it; you held one outcome and let discovery's constraints pick the shape, so the "boxes" were almost forced out. This is exactly the **derive, don't display** move that the system design round tests for.

### Going deeper

The hardest cut is the good idea that is not the outcome. Auto-correction genuinely has value, and a weaker engineer builds it because "it's cool". **Scoping maturity is refusing your own best idea because it is not yet the thing that moves the number.** The cut you will be proudest of is the feature you talked yourself out of.

### The transferable pattern

Commit to that one outcome, cut everything else loudly with the reason the customer handed you, and let the architecture emerge from what you kept. **A scope is a defended list of "no"s; an architecture is the shape the surviving outcome forces.** Start both from the outcome and you build the right thing once, instead of building a whole wish list badly.

> From the original: Next: Translating to ROI & Risk — you have committed to a scope. Now put it into the customer's language of money and risk so they can defend it upward.

---

## 4. Translating to ROI & Risk

> Note on the example: this lesson continues the synthetic case from Discovery and Scoping — the logistics company, the compliance holds. The dialogue is fictional, for teaching, and contains no invented statistics. Wherever a number would appear, this lesson shows "getting the number out of the customer", not making one up.

You have scoped a system that flags risky routing decisions. Now the VP has to walk into a budget meeting and defend the spend to a room that will never read the code. Your job is to hand them the argument in **their units**. It is a kind of translation the AI Engineer never does, and it is one of the big reasons this role exists.

There is an honesty trap most articles fall into: they teach you to assert a return ("this will save you millions a year!"). **Don't.** You don't know that number, and an invented number is the fastest way to lose a sophisticated buyer. The credible move: build the ROI argument out of the customer's own numbers, and state the risk as clearly as the return.

### The core

**Translate the build into the customer's units of money, time, and risk; use the numbers they give you; and state the risk as plainly as the return.** An ROI you invent is a lie with a decimal point; derived from their numbers, it becomes an argument they can defend upward — because it is **theirs**.

### Before you read on

> The VP asks: "I have to justify this to Finance. What's the ROI?"
>
> You don't know what a compliance hold costs this company. What would you say — and what would you refuse to say?

You refuse to invent a dollar figure. What you do instead: give them the structure of the calculation, then ask for the number that fills it in. See below.

### Move 1: build the frame, ask them for the numbers

Don't answer "the ROI is X". Give the **structure** of the return and let them supply the values:

> You: "I'm not going to hand you a number I made up. Finance will see through it, and so will you. Here is the structure: value of the system = holds avoided × what a hold costs you. I don't know the second number; you do, or you can get it. **What does one compliance hold actually cost you?** Fines, delays, and the human hours chasing it down."
>
> VP: "We've never gotten to a clean number, but a bad hold keeps freight tied up for days and someone spends a week on the paperwork."
>
> You: "Then that is your ROI input. If the logs can show us even a handful avoided in a quarter, you multiply by your cost per hold and you have a defensible number — built on your data. And we'll have the flag logs to prove the count."

You have just handed the VP something much stronger than an invention: **a formula they own**, plus a plan to fill in the one variable with real data from the system itself.

### Move 2: state the risk as clearly as the benefit

An all-upside pitch reads like a pitch, and sophisticated buyers discount it. **Naming the risk is what builds credibility:**

> You: "The honest risk is false flags. If the system cries wolf on routes that were fine, the veterans stop trusting it within a week and we're done. That is the failure mode that kills this, so I want to name it now. So we start conservative: flag only high-confidence risky cases, measure how often we're right, tune first and widen later. Missing a hold is expensive; annoying your best dispatchers is also expensive, and I'm designing for both at once."

Naming the failure mode yourself and showing you have already designed around it tells the VP you have done this before. It also inoculates you: when a false flag does happen (one will), you predicted it, so it reads as the tuning step you planned for, and the VP's confidence survives.

### Bad / Good / Great — "What's the ROI?"

**Bad** — "It will save you millions." You made up a number. Best case, Finance ignores it; worst case, they anchor on it and you have promised a return you don't control. Either way, you spent credibility you were going to need.

**Good** — "It reduces compliance holds, and holds are expensive." True, and pointed the right way, but it is not an argument the VP can carry into Finance. No structure, and no number he can defend.

**Great** — "Return = holds avoided × your cost per hold; I'll produce the avoided count from the logs, you provide the cost, and we have a number built on your data. The main risk is false flags eroding trust, so we start narrow and tune against measured precision." You handed them a defensible formula anchored in **their numbers**, and you named the risk before they could. You show up as a partner **building the business case with them**.

### The pushback you will get

> VP: "Finance wants numbers now, before we've collected any logs."
>
> You: "Then we give them a conservative range, show the calculation and label it an estimate — using your cost per hold and a deliberately low avoided count — and commit to replacing the estimate with measured numbers within the first quarter. A conservative estimate they can stress-test beats a confident number they cannot question. And the day the real logs land, that slide only gets stronger."

### Why this is a seniority signal

Notice what this translation actually does: it converts an engineering artifact (a flagging model) into a business object (a defensible ROI argument with a named risk) that survives a room of non-engineers. **That conversion is the FDE's leverage.** Interviewers probe it directly: "How would you justify this to the customer's leadership?" The tell of someone who has done it is reaching for **the customer's numbers** and volunteering the downside, instead of reciting benefits.

### Going deeper

The same discipline is why **evaluation matters to the business, not just to engineering**: evals and flag logs are what turn "trust me, it's working" into "here is the count of holds avoided, times your cost". **Measurement is what makes the ROI real.**

### The transferable pattern

Give the customer the structure of the return, fill it with their numbers, and state the risk as loudly as the return. **Never invent numbers.** Derive them from their data and from your own system's logs, and volunteer the failure mode before they find it. It is an argument they can defend with you out of the room — which is exactly the leave-behind you were hired to produce.

> From the original: Next: Driving Adoption — the business case only holds if people actually use it, and the hardest user is the one certain he doesn't need it.

---

## 5. Driving Adoption

Learning why a technically correct deployment still fails, and how an FDE earns trust, removes workflow friction, measures usage, and changes behavior.

> Note on the example: this lesson continues the synthetic case from Discovery, Scoping, and ROI & Risk — the logistics company, the veteran dispatcher. The dialogue is fictional, for teaching, and contains no statistics.

First, an account of the weeks between the VP's sign-off and the first flag firing, because the calendar fills up with work no demo will ever show. Read access for the routing system has to clear the customer's security review: a data-handling questionnaire, a call walking their infosec team field by field through "which fields this integration touches", and then the waiting. The data is a project of its own — the hazmat codes turn out to be recorded three different ways across three warehouses, one of them a retired coding scheme one warehouse never migrated off of, so you build the conversion table by hand from a warehouse supervisor's memory and a box of old waybills. The integration itself only clears the customer's change-advisory board on the second attempt. And those weeks of spreadsheets, mappings, and meetings are the "integration" half of the weeks that "The Job, Week to Week" prices in.

You have built the flagging system and it works in testing — it catches risky routes. Now comes the stage that kills deployments more quietly than any technical problem: **getting people to actually use it.** A good model nobody trusts is worth nothing. And the person whose trust you most need to win is the person from discovery: the fifteen-year veteran certain he never gets it wrong — who will experience a system flagging his routes as an accusation.

The **Morgan Stanley case** is the touchstone here: OpenAI reported 98% adoption among the advisory teams, and this course's reading of that case (argued on its own page) is that the number measures **trust**, not logins, and that the engineering effort — daily evals, human review — all leaned toward earning that trust. **Adoption is not a rollout email. It is the work of getting people to choose to depend on you.**

### The core

**Adoption is a trust problem, and trust is earned by meeting the skeptic where he is.** You don't win the resistant user by proving him wrong; you win him by making the tool feel built for him and framing it in a way that protects his face. The hardest user is the one who needs the system most and is most certain he doesn't. **Winning him is the whole arc of the engagement compressed into one person.**

### Before you read on

> The system is ready to switch on for the veteran dispatcher. He didn't ask for it, he believes he never gets it wrong, and he will read "flagging my routes" as "management saying I can't do my job".
>
> How do you introduce it so he uses it instead of ignoring or resenting it?

Not with a training email, and not with "it catches your mistakes". You reframe the tool as his, and you make the first experience one that respects his expertise. See below.

### Move 1: reframe the tool as theirs, not a judgment on them

A flag can be experienced two ways: "the computer is checking up on you", or "a second pair of eyes on the tricky cases, so it never comes back to bite you". Same feature, opposite adoption outcomes. You choose the framing, and you choose it **in his language**:

> You (to the veteran): "You know this stuff cold. I've watched you work. This is not here to second-guess routes you could do with your eyes closed. Hazmat rules shift under everyone's feet; what it catches is the rare case — a rule changed and nobody sent the memo. It is a backstop for the traps, so your freight never gets held over some technicality. **It works for you; it is not a report card.**"

You never claimed he makes mistakes. You positioned the tool's value on the part outside his control — the rules that change silently — so using it costs him no face.

### Move 2: win the first win on his terms

Trust is won on evidence the user sees with his own eyes and destroyed by the first false flag that makes him feel policed. So the rollout is careful:

You launch in **silent mode**: it flags to him only, privately, not reported to his manager. In the first week it catches a real case — a changed hazmat rule — and he catches it before a hold happens. You make sure **the save is credited to him**, told to his manager in his own words.

> Veteran, a week later: "It caught the ammonium nitrate reclassification. I would have missed that one. The rule changed in March."
>
> You: "That is exactly what it's for. And notice it left you alone about everything else."

The tool has now proven on his own desk that it can make him **look good in front of his manager**. He will defend it. And a veteran who defends the tool converts the whole floor faster than any rollout plan you could write.

### Bad / Good / Great — switching the system on for a skeptic

**Bad** — "We send an all-hands email: the new compliance tool is live and required." You have made it management's tool and imposed it. The veteran copes by ignoring the flags (or gaming them), and adoption quietly dies while the dashboard says "deployed".

**Good** — "We train the dispatchers and explain the benefits." Better: you invested in the humans. But if the framing is "this catches mistakes" and the flags report to management, the veteran still hears "surveillance", and training will not overcome that.

**Great** — "We introduce it to the veteran privately, as a backstop for changed rules (his tool, not a report card); flag to him only at first; make sure the first real catch is credited to him; then let him become the advocate." You designed the social rollout as carefully as the software, around the person whose trust unlocks everyone else. That is the same insight that ran through discovery.

### The pushback you will get

> Interviewer (or VP): "This is too slow. Why not just mandate it? Compliance is compliance."
>
> You: "Because a mandated tool the dispatchers resent gets worked around, and a worked-around compliance tool is worse than none: it gives you false confidence. **Adoption you earn is the adoption that sticks.** I'd rather have one veteran vouching for it in month two than a hundred people ignoring it in week one. Slow enough to be trusted beats fast enough to be ignored."
>
> Interviewer (or VP): "The regulator audits us next quarter. I don't have time for 'earning trust' — I need to show coverage now."
>
> You: "Then those are two different clocks, and we run both. For the audit, I get you coverage first: turn the flagging on everywhere in **log-only mode**, so every routing decision is checked and recorded and you can show the regulator on day one that this control exists. That is the number you need, and it requires no one to trust it yet. The 'earning trust' work is a separate track — whether dispatchers **act** on the flags, which is what actually reduces holds but is not what the audit asks for. You get coverage on the regulator's clock and behavior change on the slower one. What I will **not** do is fake the second to chase the first, because a coverage number that never changed behavior is exactly what auditors will use against you later."

The move: the VP has a real deadline that "earning trust" ignores, so instead of holding your original timeline you **split the goal in two** — the coverage the audit needs (fast, mandateable, honest) and the adoption the outcome needs (slow, earned). You concede that the audit needs speed while holding the line against faking behavior change.

### The week it went backward

Six weeks after go-live, the system flags one of the veteran's routes as "hazmat misclassified". Silent mode has ended by then — flags are live across the floor thanks to the veteran's advocacy, and the audit's log-only track is recording every decision — so this flag is **public**: logged, visible to the shift, and **wrong**. He says the freight is compliant, and he is right; he has run that route for years. But the flag is already in the audit record, so compliance holds the freight to verify, the verification takes two days, and it comes back clean. **The cause is yours.** The conversion table you built by hand during the build weeks mapped a retired warehouse code to the wrong hazmat class, so correctly classified freight looked misclassified. The plumbing came back for revenge, and it picked the worst place to explode: a public false flag, landing on the dispatcher the whole deployment's trust hung on, on a route where he **had been right**.

The VP hears about it the same day: the system bought to reduce holds just caused one. What saves that conversation is the ROI discussion from weeks earlier — false flags named as the honest risk, the plan "start narrow and tune": **a failure you predicted reads as tuning; the same failure unpredicted reads as a broken promise.** That bought patience above; on the floor it bought nothing.

On the floor, he doesn't argue and doesn't escalate; he simply **stops looking at the flags**. They sit longer and longer in his queue (three, then nine), and the dispatchers who started checking flags because of his example start waving them away because of his example too. His skepticism from discovery — the thing the rollout had so carefully dismantled — is now standing evidence: he said from week one that he didn't need a machine checking his routes, and the machine just proved him right by holding a clean load.

You find the bug in a day and ship the fix two days later. You tell him straight what the table got wrong, which warehouse's codes it affected, and why it will not happen again, and you post a plain-language note somewhere the floor will see it. He hears you out, says "thanks for telling me", and turns back to his screen. **The flags keep piling up.** This fix attempt fails, and the reason is clear: **he never trusted the code. What got broken was his face.** A screen told him, in front of the whole shift, that he had misclassified a load — wrongly — and a bug-fix notice does not reach that ledger.

The fix that actually worked took nearly a month, in two parts. **First the data**: you go back to the warehouse that owns the retired scheme and rebuild the conversion table against **live waybills** instead of the supervisor's memory, and add a check — any code the table cannot convert cleanly becomes a data issue routed to you **before** it can become a dispatcher-facing flag. **Then the posture**: every flag now shows its evidence — the raw code from the warehouse record, the conversion applied, the rule it matched. Any dispatcher can mark a flag as "bad data", which reclassifies it in the audit log as a system error and routes it to you to fix.

> You (to the veteran): "That flag was wrong because I trusted a table I built by hand, and you paid for it in front of the whole shift. I can't take that back. Here is what's different: every flag now shows you the data it rests on, and when the data is bad, you kill the flag. The log records it as the system's error, and fixing it becomes my job. You've been grading this thing's homework since the day it went live. Now it's official."

He reads the evidence chain for a while, says "we'll see", and goes back to work. The flags in his queue keep piling up for two more weeks.

**Nothing you say pulls him back; his behavior moves first, and slowly.** You notice he starts expanding a flag's evidence before dismissing it. Grading the tool's homework is still reading the tool. Then he files his first "bad data" flag, and it is a real one: a second retired code the rebuild missed, and the fix that ships credits the catch to him — the same discipline as the first win, run in reverse. Weeks later he acts on a **true** flag without saying a word. The "holds avoided" board has a flat stretch through these weeks, and you leave it in the VP's view **without explaining it away**, because re-labeling it would spend the credibility the honest ROI framing bought. When a new dispatcher finally asks him "can you trust these flags?", his answer is thinner than his advocacy from before the false flag, and tougher — because it has survived one: "**Look at what it is based on. It will show you.**"

The move: **one false flag in front of peers loses more trust than ten real catches win**, and it draws down the account you can least afford — the skeptic you converted, whose old doubts just got re-armed. When it happens, the apology and the bug fix are necessary but not sufficient: they repair the code and leave the social injury in place. **The fix that works is structural**: put the means of auditing the system in the skeptic's hands, so the next bad flag becomes "his catch" instead of "his humiliation". Then time — trust returns slower than it left, and at first only partly. **A rollout plan is only real if it can survive the engagement's week-it-goes-backward, because that week is coming.**

### What "adopted" actually means

You have driven adoption when: the tool is used **without being mandated**; the people it was built for reach for it because it makes their work better or safer; and the skeptic has become the advocate. Watch real signals, not vanity ones: not "logins" but "**did the veteran change his behavior? Will he defend the tool in front of his peers?**" The observability you built measures the first; the second you only learn by staying on the floor. And hold the state loosely: one false flag lost the veteran and it took nearly a month to win him partway back, so treat "adopted" as a state you **keep re-earning** — one that can slip in a single bad week.

### Going deeper

Adoption is where discovery pays out. You found the veteran in discovery because he was the one causing holds; you won him in adoption (twice — the second time after the tool burned him) because you understood why he would resist — the same facts as a month earlier, months apart. An engineer who skips discovery would have pushed this rollout out to "the dispatchers" at large and never seen him coming. **The engagement actually turned on a person the organization didn't know was the problem.**

### The transferable pattern

Adoption is trust. You earn it by making the tool feel like it belongs to the skeptic (reframing in his language, rolling out in a way that protects his face, crediting him with the first win); you keep it by planning for the false flag that will spend it. The technical work makes the tool **correct**; the adoption work makes it **used**. A correct tool nobody trusts moves no number, so the adoption work is not "soft". **It is the other half of deployment.**

> From the original: Next: Handover & Scale — the engagement isn't over until the customer's team can run it without you, and that endgame is where "a deployment" becomes "a capability".

---

## 6. Handover & Scale

Design docs, runbooks, eval suites, ownership, and customer enablement that keep a deployment running after the FDE leaves.

> Note on the example: this lesson closes out the synthetic case from Discovery through Adoption — the logistics company, the veteran, the flagging system now in daily use. The dialogue is fictional, for teaching, and contains no statistics.

The system runs and people use it. An AI Engineer would call that done. A Forward Deployed Engineer knows the engagement isn't over until it runs without you — and done well, it isn't over until "a deployment" has become "a capability the customer can reuse elsewhere". Handover is the stage that separates the consultant who leaves a dependency from the FDE who leaves a stronger team.

What wrecks this stage is an instinct that feels like value for the whole engagement: **being the person who understands the system best.** If the flagging tool only runs with you babysitting it, you are not done. You have become a permanent line item the customer will eventually resent and cut.

### The core

**The engagement is over when the customer's team can run, debug, and change the system without you**; the measure of your success is how unnecessary you have made yourself. Scale then becomes the pattern you proved, rolled out by a team that now owns it, to the next region, warehouse, or problem.

### Before you read on

> The flagging system is live and trusted. The VP is delighted and says: "Great — can you stay on and maintain it?"
>
> That sounds like success. Why is "yes, forever" the wrong answer, and what do you propose instead?

"Yes, forever" makes you a dependency and caps the value at one deployment maintained by one person, you. The right answer is to transfer ownership to their team and point the proven pattern at the next problem. See below.

### Move 1: hand over ownership, not just code

Handover is not emailing the repo. It is making sure the customer's team can do the three things you could: **run it, debug it, change it.**

> You: "My goal is to make your team the owner, so this thing never needs me as its life-support system. Here is what I'll leave behind: the dashboard they already watch, so they can tell whether it's healthy; a runbook covering the two or three things that will go wrong and how to fix them; and the eval set, so when they change a rule or the model they know within a day whether it still works. I'll pair with your engineers on the next change — **they drive, I watch** — not the other way around."

The mark of a real handover is that **the next change is made by the customer's engineers while you watch**. You have moved from doing to enabling. What you leave behind is observability, evals, and guardrails — the things that let people who are not you keep it trustworthy. That is exactly why those were never "optional engineering" but **handover built in from the start**.

### Move 2: turn one deployment into a capability

Once the pattern is proven and owned, scale is rollout, not rewrite:

> VP: "The northeast warehouse has the same problem. And honestly, so does our customs paperwork."
>
> You: "Then what we built isn't just a tool. We built a **shape**: watch the decision as it is made, flag the risky ones against rules that change, keep the human in the deciding, and let the logs prove it. The routing model is hazmat-specific, but the shape transfers to the next region, and most of it carries over to customs. **Your team owns that shape now**, so the second one is a fraction of the first, and they can build it without me."

That is the forward-deployed endgame, and the same pattern cited in the Morgan Stanley case: one deployment running well enough to generalize into a **capability** the rest of the organization can reuse. You didn't scale a system; you scaled a **pattern** and left behind a team that can apply it.

### Bad / Good / Great — "Can you stay on and maintain it?"

**Bad** — "Sure, I'll keep maintaining it." You have made yourself a permanent dependency, capped the value at what you can personally babysit, and guaranteed it rots the day you leave. It feels like job security; it is the opposite of the role.

**Good** — "I'll document everything and hand it over." The intent is right. But documentation nobody was trained on becomes shelfware, and a team that never made a change under supervision won't make one confidently after you're gone.

**Great** — "I'll make your team the owner: the health dashboard, a runbook, the eval set so they can verify their own changes — and I'll pair with your engineers on the next change with them driving. Then we point the same proven pattern at the northeast warehouse, which they can now largely build without me." You transferred real capability and turned one win into a repeatable, customer-owned shape. **That transfer is what makes the next engagement possible.**

### The pushback you will get

> VP: "Doesn't making yourself unnecessary cost you the job?"
>
> You: "The opposite. Once your team can run it and wants the next one, that is the reference that brings me the next hard problem — here or somewhere else. An FDE who leaves a dependency gets one engagement per customer; an FDE who leaves a capability gets invited back for harder things. **Making myself unnecessary here is how I stay valuable everywhere else.**"

### What "done" actually looks like

The engagement is complete when: the customer's team runs and debugs it without you; they have made at least one real change on their own; they can validate their changes with the eval set; and the pattern has a clear next application they can reach. **If any of those is missing, you built a tool, not a delivered capability.**

### Going deeper

Everything upstream was secretly for this moment. Discovery found the real problem, so the tool means something; scoping narrowed it, so it could be owned; evals and observability got built, so people could trust it; adoption won the people — twice, the second time after the tool burned its best user — so it got used. **Handover is where all of it either holds without you or exposes what you skipped. The engagement gets graded here.**

### The transferable pattern

End by making yourself unnecessary: transfer the ability to run, debug, and change the system, then generalize the proven pattern to the next problem with a team you have enabled to own it. A deployment you maintain is a cost; a pattern the customer owns is a capability. **The forward-deployed job doesn't end when the system runs. It ends when the system runs without you and points at what's next.**

> From the original: Next: Build the Evidence — you have now walked the full loop of an engagement, the thing that gets graded; now turn work like this into interview evidence.

---

## 7. Build the Evidence

Turning real work into credible FDE evidence: adding users, constraints, metrics, operational ownership, and defensible engineering trade-offs.

Every other page on this site gets you "interview-ready". This page is about **what actually gets you the offer**, and it is the only page that has to be honest about its own limits.

The Forward Deployed hiring bar is **proven production-grade execution**. A resume full of AI keywords loses to a candidate who can say "I shipped this, real users depend on it, here is what broke and how I knew it broke". Personal-productivity AI use — you use Copilot, you built a chatbot over a weekend — doesn't clear the bar, because it has **never been tested by a real customer under real constraints**.

### One thing to internalize

A reading site cannot build the evidence for you. **Production-grade evidence requires real data, real users, real constraints, real stakes** — none of which a website can supply. So this page will not hand you a portfolio. For someone with a day job, it does something more useful: it tells you exactly what separates production-grade AI from hobby-grade AI, how to reshape work you are **already doing** so it clears that bar, and how to tell that story in the interview loop. **Saying that limitation out loud is itself the kind of honest move the role rewards.**

### What to do now

If your strongest AI story still sounds like "a project" rather than "a deployment", read this page. Do this now: **pick one real user, one real constraint, and one metric you can add to work already in flight.** You are done when you have a decision log that can say what broke, what you measured, and which trade-offs you chose.

### The bar: production-grade AI vs hobby-grade AI

It is a rubric the interviewer is applying whether or not he can articulate it. Each row is a question he can ask, and too many "no"s marks the work as a hobby project.

| Production-grade AI ✓ | Hobby-grade AI ✗ |
|-------------|-------------|
| Integrates with real data | Synthetic or sample data |
| Runs under real constraints | No real constraints |
| Has real users | No users but you |
| Bound by an SLA or a quality bar | Worked once in a demo |
| Has trade-offs you can state and defend | No stakes that need defending |

The gap between the columns is **not model sophistication**. A simple system with real users and real constraints beats a clever system that never left your laptop. What the interviewer is buying is evidence that you have operated something someone else depended on.

### Before you read on

> Think of the most impressive AI thing you have built. Score it against the five rows above. If it lands mostly in the right column, the problem is not your skills — it is that **nothing has yet forced your work into the left column**. The rest of this page is about arranging that.

### How to move your work into the left column

You have a job, or access to a side project. The move is not "start something new in your spare time" — it is **reshaping something real so it clears that bar row by row**.

- **Start from work that already has a user.** The fastest path into the left column is an AI feature embedded in something people already use — in your job, an open-source project, a community you belong to. "A user you didn't invent" is the hardest column to fake, so start there and let it drag the rest across.
- **Add a real constraint on purpose.** Pick the constraint that makes it "production": a latency budget, a cost ceiling, a compliance rule, messy real data instead of clean samples. A real constraint taken seriously teaches you more than three features, and it hands you the trade-off you will be asked to defend.
- **Instrument it so you can answer "how do you know it works?"** The most common thing a hobby project lacks is a way of knowing it is right. Add an evaluation — even a small held-out set scored to a single number — and a way to watch it in production. From the moment you can say "here is how I measure it and what I do when it drifts", you sound like someone who has been through a launch.
- **Write down the trade-offs you made and why.** The evidence is not the artifact; it is your ability to defend the decisions. Keep a short log: the constraints, the options you rejected, the number you optimized, what broke, what you would do differently. **That log is what you will pull from in every round.**

### No AI at work? Build your own on-ramp

The last section assumed you have AI-adjacent work to reshape. Many strong engineers don't — you do solid work that never touches a model at a place with no AI initiative. That doesn't mean you're unqualified; it means your first move is **building the on-ramp**. Three routes, best first.

1. **Propose a pilot at work.** Take a real, painful problem inside your company to your manager as a small, focused AI pilot — with a named metric, a fixed budget, and a date it stops if it hasn't worked. It is the fastest route, because a real problem inside a real company **comes with the whole left column attached**: real users, real data, real constraints. A pilot that ships is the strongest evidence there is. And a proposal that gets declined but is well argued is still interview material — you scoped a fuzzy problem, named the risks, and translated it into business metrics, which is most of the FDE job. **Even if you never send the proposal, write the one-pager.**
2. **Join an effort that already exists.** Most companies have a limping AI project — a stalled proof of concept (POC), a team experimenting on the side, an unclaimed "we should use AI for X". Get inside it. It is faster than a cold start because the users and the problem are already there, and what these efforts almost always lack is exactly what you bring: **production discipline** — evals, guardrails, a way of knowing it is working — that turns a demo into something that can ship.
3. **Build a side project that genuinely clears the bar.** This is the honest hard case. Hobby projects don't count — so a side project only becomes evidence once it has the thing hobby projects lack: real users and a real constraint. A chatbot you built for yourself is still hobby-grade AI. A tool that someone you did not recruit actually depends on — an open-source project with real adoption, a deployment you run for a local nonprofit or community — and that you keep maintaining when load or dirty data breaks it: that is production-grade AI you initiated yourself. It is slower than the first two, but it is the route that **needs no one's permission**.

Readers with no AI at work are not stuck. The bar is the same; your starting line is just set one step back. Pick one of the three and you are on the on-ramp.

### Three shapes, increasing ambition

These are directions to **point** real work at, not starter kits to clone. Each is deliberately generic; the value comes from pointing it at data and users you **actually have**.

> Note on the examples: the project shapes below are **illustrative targets**, not ready-made infrastructure. Build them with your own data, your own users, your own constraints.

- **The instrumented feature.** Inside a system that already has users, take one AI feature and give it an evaluation and a dashboard. Moderate scope; it clears "real users, real data, quality bar" in one move. For someone with a day job, it has the highest evidence-per-hour of any play here.
- **The constrained deployment.** Take a working prototype and make it survive a hard constraint — run it under a cost ceiling, on messy production data, or against a compliance rule — and document what changed. It clears the "constraints" row and hands you a defensible trade-off.
- **The owned outcome.** Find someone with a real problem, run the discovery moves to find the real problem, ship something they adopt, and measure whether it moved their number. **It is the full FDE loop in miniature** and the strongest evidence there is — it clears every row.

### How to tell it in the interview loop

Evidence you can't tell isn't evidence. In the interview, **start from the constraints and the stakes, not the tech stack**:

- **Name who depends on it and what is at stake.** "Support engineers use it every day; one wrong answer sends a customer down the wrong path." That one sentence clears three rows at once.
- **Lead with the measurement.** "I know it works because I score it against a held-out set daily and watch the correction rate in production." It is the habit the system design round rewards, applied to your own work.
- **Volunteer the trade-offs.** Say what you gave up and why before you're asked. It marks an engineer who makes decisions and can defend them.
- **Be honest about the limits.** If the users are internal and few, say so. An interviewer trusts "three engineers depend on it" far more than an inflated claim he can puncture in one sentence.

### The limitation, restated

This page can **aim and shape** the evidence; it cannot **manufacture** it. Offers come from shipping something real. What you can do today is point existing work at the bar, keep the log, and learn to tell the story in the customer's language.

> From the original: Next: Interview Practice — Overview — the evidence is aimed; now come the drills that make you fast in the room.

---

## 8. Supplement: outcome pricing, the telephone game, and the pull-left roadmap

> The incremental points below come from public discussions by [SPC](https://www.youtube.com/watch?v=hWuoH-ODDNc) / [Sierra](https://www.youtube.com/watch?v=Byv311hdoHE) / [Cognition](https://www.youtube.com/watch?v=RVxym6mmIns), and complement the course above.

### Pricing mindset (Sierra)

Traditionally per seat → more usage-based in the agent era → the trend is **per outcome** (a sale closed? a ticket resolved?). If a company charges on outcomes, the FDE's job becomes **guaranteeing the outcome** — adoption, evaluation, and HITL stop being "soft-skills electives".

### Breaking the telephone game (RAMP)

The classic trap: customer → AE → PM → engineer → "that won't work" → repeat, and the roadmap derails. The FDE antidote: **engineers talk to the customer directly** (no need to be embedded every day, but with first-hand context), producing the solutions the telephone game inevitably loses.

### Generalizable "pull-left" (Nominal)

When a customer asks "run these notebook scripts for me", don't just write one-off ETL: serve this one customer first with an architecture **generalizable to other customers** (say, a container that accepts uploaded transformation logic), prove it, and it becomes the core of fleet-wide sales — "it's on the roadmap; we just pulled left because the opportunity showed up".

### Closing the Venn loop (Cognition)

Solving only the customer's problem = moving half the circle; you must also solve **your own product's** problems, maximizing product capability ∩ customer problems. The field is the highest-fidelity source of signal: is the challenge shared across enterprises or unique to one customer? Will the hack become a feature? The goal is de-risking the roadmap.

### FDEs interwoven with research and product (the OpenAI oral-case shape)

Outcomes first, then scale — into either the product or the model: generate task evals and synthetic data → post-training → a new snapshot. Shapes of field examples: slide generation, real-time voice adherence to support policies; meanwhile, build the platform that lets customers **build their own evals and improve themselves**, ultimately reducing dependence on FDEs — that is the dream handoff.

---

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| The Forward Deployed — Customer Outcomes | https://www.theforwarddeployed.io/ | Full translation and compilation |
| YouTube — SPC on FDEs | https://www.youtube.com/watch?v=hWuoH-ODDNc | §8 telephone game / pull-left / research interweaving |
| YouTube — Sierra / Natalie Mirror | https://www.youtube.com/watch?v=Byv311hdoHE | §8 outcome pricing |
| YouTube — Cognition on deployment engineering | https://www.youtube.com/watch?v=RVxym6mmIns | §8 the Venn loop |
