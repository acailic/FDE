<!-- en-source: docs/04-面试通关/客户模拟操练.md sha256:5aadb886b2d952ce9a0c2a650b36ce4f09b15bb2a81bef1e0a259091b3e8ed53 -->
# Client-Simulation Drills

> Original: The Forward Deployed — Interview Practice (https://www.theforwarddeployed.io/interview-practice)
> Full translated adaptation. This page is the "client simulation" companion piece to [Interview practice drill system](./interview-practice-drill-system.md): the previous page drills decomposition (taking the problem apart); this one drills the "customer conversation" — scoping the ask, pushing back with a reason, and translating into the customer's terms.

---

## Is there a "client simulation" round?

No independent source clearly documents a separate "role-play the customer" round at Palantir. So treat the customer conversation as a signal scored across the entire process: it hides inside the decomposition round, the behavioral round, and (at the frontier labs) the part of your take-home presentation where you state and defend your design. It is a real signal. Every FDE job description demands customer-facing judgment. OpenAI wants someone who can "scope and deliver complex systems in … ambiguous environments", and Anthropic asks for "high agency and comfort moving through ambiguity" — but you are unlikely to actually meet an actor playing a CFO. Go practice the skill anyway. Expect it to appear as a probe, not as a dedicated round.

The customer conversation is where the FDE differentiates — it is the thing the AI engineer does not do. Three moves hold it up: scoping a request without just answering "yes", pushing back on a wrong ask with a reason, and translating the engineering into the language the customer itself uses to measure value and risk. The customer-craft section teaches these as professional skills; this page drills their "interview-clock version", where they show up as "the customer says this — how do you handle it …".

## The framework: three moves

1. **Anchor on their outcome, not on their request.** Before you discuss features, restate the outcome they are measured on. It proves you heard them, and it sets a yardstick for every point you make afterward.
2. **Say "no" with a "because".** When the ask is wrong, neither refuse it nor swallow it whole. Offer a better path and tie it to the number they stated out loud.
3. **Translate into their units.** Cost in dollars and person-hours; risk as "what could go wrong for them"; value in the metric they already report upward.

## Hold or Fold

The three moves are how you push back well; judgment is knowing when not to. Anything where being wrong is irreversible, or would cause real-world harm, you hold the line on: a legal exposure, a safety failure, a date you genuinely cannot make. When the customer holds a constraint that genuinely overrides yours, fold fast and without defensiveness: a make-or-break market window, a fixed budget, a regulation you did not know about. The hard part is doing both in one breath — conceding what you should concede while protecting the one thing you cannot move. A customer you "always win against" is often a customer you stopped listening to long ago.

## Drill 1 — scope the request without permitting over-commitment

### Sample practice dialogue

> Fictional, for practice.

**Opening line**: the customer's VP opens with: "I want this live for all five hundred field sales reps before the end of the quarter."

**Think before you read**: you cannot honestly commit to that date yet. How do you respond in a way that neither concedes the date nor looks like stalling?

### Bad / good / best — the scoping replies

**Bad** — accept the date. "Sure, we can aim for end of quarter." You have just taken on a commitment you cannot estimate, and when it slips — it will slip — you have already spent the trust you were going to need. Here, eagerness reads as inexperience.

**Bad (the other kind)** — refuse. "That's not realistic." It may be true, but you have just made yourself the obstacle in the first meeting, without giving them anything usable.

**Good** — ask for scope before committing. "Help me understand the five hundred: are they one workflow, or several? What has to be true before a rep genuinely depends on this?" You are collecting the information an honest answer needs. As long as you don't leave them completely directionless, this is strong.

**Best** — commit to a shape you can hold. "Here is what I can commit to right now: one workflow, one region, a handful of reps genuinely using it before the end of the quarter, because that is the version we can make 'credible' in this window — and a launch to five hundred people that nobody trusts is worse than a slower launch that people do trust. If that pilot passes, what remains is 'rollout', not 'rebuild'. Getting that far before the end of the quarter, with a credible path to all five hundred — does that work for you?" You reshaped the ask around what earns trust and tied it to their goal, without conceding and without refusing.

### Follow-ups you may hit

**Interviewer**: "The VP presses: 'My boss has already promised the five hundred. A pilot makes me look slow.'"

**You**: "Then let's frame it as 'the fastest, safest path to the five hundred', and I'll bring you the numbers to take upstairs: what 'trusted by the pilot reps' looks like, and why it de-risks the full rollout. I want to help you commit to something you can hold. The other option is helping you miss a number in front of your boss."

**Interviewer**: "He doesn't buy it: 'When I hear *pilot*, I hear *delay*. Give me a date for all five hundred, or I'll go find a vendor who will.'"

**You**: "Someone will say end of quarter, and I'd bet you have been burned by that kind of promise before. So here is a real date I would put in a contract: the pilot goes live and earns trust before the end of this quarter, all five hundred are done before the end of next quarter, with a go/no-go gate in between so you never have to guess. That is a committed date about the five hundred that I can actually deliver. A vendor who claims they can do it a quarter earlier without a gate is selling you risk, and you already know it."

**The move**: you did concede — you gave a real date about the five hundred, just not the date he wanted — and you met the vendor threat head-on. Notice you did not fully win: he wanted all five hundred by end of quarter, and you did not hand that over. Sometimes holding the line leaves the customer a little unhappy in the moment, and a date you can hold is still worth more than the one he wanted to hear.

## Drill 2 — translating for an executive

### Sample practice dialogue

> Fictional, for practice.

**Opening line**: a non-technical executive asks: "Why is this thing so expensive? It's just a chatbot on top of our documents."

**Think before you read**: this executive does not care about embeddings or the eval toolchain. What can you say that is both honest and in their language?

### Bad / good / best — the translation

**Bad** — explain the architecture. "There's retrieval, an embedding model, a vector index, an eval pipeline …" You answered a question they never asked and lost them by the second noun. "Technically correct" in the wrong language is still the wrong answer.

**Good** — use an analogy. "Think of it as hiring a researcher who is extremely fast but occasionally, confidently wrong; most of the cost goes into making sure he's right." A decent bridge. Push it one step further and it lands.

**Best** — state the cost in their units and tie it to their risk. "Most of the cost is not the chatbot; that part is cheap. What's expensive is making it trustworthy enough that your people will rely on it in front of a customer. A version that is wrong once in your business is not merely annoying; it is a liability. So most of the spend goes into continuously measuring accuracy and keeping a human in the loop — the same reason you would pay more for an advisor who is 'careful' than for one who is merely 'fast'. The alternative is something cheaper to build that nobody uses." You put the cost where it actually lives — in the dollars-of-risk they already understand.

### Follow-ups you may hit

**Interviewer**: "The executive says: 'Our competitor built it in a month.'"

**You**: "Maybe they did, and if their thing is occasionally wrong, in your industry that is their problem to explain to the regulator. I could also get you a demo in a month; what takes real time is the part that makes people trust it, and that is the part that delivers value. I plan to be the one that actually gets used."

**Interviewer**: "The executive leans in: 'You're not listening to me. If we're not on the market this quarter, there is no product left to make trustworthy. The competitor takes the segment and we're finished. I'll take good-enough now over perfect and too late.'"

**You**: "Then I genuinely didn't understand, and you're right to pull me back. If getting to market this quarter is existential, it changes the design, not just the timeline. The honest version: this quarter I ship the fast one, I tell you exactly where it is fragile, and I put human checks on the two places where a wrong answer would genuinely cost you. Next quarter we make it actually trustworthy, with real usage data in hand. Speed is right here; my failure mode would be slowing you down into irrelevance. The only thing I hold is the guardrail on the answer that would become a legal problem. That one cannot ship broken, and holding it does not cost you the quarter."

**The move**: this executive holds a constraint that genuinely overrides yours, and the right response is to concede quickly and without defensiveness while protecting the single non-negotiable point. Folding cleanly on the timeline while guarding the one thing that cannot move — doing both in the same breath — reads more senior than winning the argument. The forward-deployed move is seeing when the customer is right and re-planning on the spot.

## Drill 3 — the hostile stakeholder

### Sample practice dialogue

> Fictional, for practice.

**Opening line**: an engineer on the customer's own team, arms crossed: "We could have built this ourselves. Why are you here?"

**Think before you read**: this person can quietly kill your adoption. Defensiveness loses; ignoring them loses too. What wins them over?

### Bad / good / best — winning the skeptic over

**Bad** — assert your value. "We bring deep AI expertise your team doesn't have." You have just told a skilled engineer he isn't good enough, and created an enemy who will review your PRs.

**Good** — lower yourself and bring him in. "You know this system far better than I do. I would genuinely like your help." Sincere and disarming. But follow through, or it reads as flattery.

**Best** — make him the owner. "Honestly, you probably could build it. You know this system in a way I never will. Where I can help is the part that belongs to nobody's day job here: getting the AI good enough to ship, and keeping it that way. My goal is that when I leave, this thing runs on your team without me — and you are the one who owns it. So my plan is to build it with you, not to hand you a black box. Where do you think the first version breaks?" You respected them, named the real gap without insulting anyone, and handed them the endgame — the handoff.

### Follow-ups you may hit

**Interviewer**: "The engineer stays skeptical: 'Sounds like consultant talk.'"

**You**: "Fair — it does, and you've heard it before. So don't listen to what I say. Watch instead: whether the first thing I deliver is something you would be comfortable having written yourself, and whether I document it well enough that you could take it over tomorrow."

**Interviewer**: "He is unmoved: 'We'll see.'"

**You**: "Honestly, that's the right answer. A skeptic who checks my work beats a fan who rubber-stamps it. I won't argue you into trusting me; I will either earn it or I won't, starting with the first PR. Where would you look first to catch me cutting corners?"

**Interviewer**: "He won't let go: 'I've seen consultants have me review their work and then ignore every comment. When I flag your first PR as over-engineered, do you actually change it, or do you log it as feedback and ship anyway?'"

**You**: "I'd change it. And you'd know within the first PR, because if I ever argue you off your own review, you've caught me. Concretely: your comments block my merge, same as anyone on the team — no 'consultant exemption'. If I ever wave off one of your comments with 'let's take this offline', say so in a channel everyone can see. I would rather hand you that lever than ask you to trust me."

**The move**: the skeptic set a trap — a past betrayal he was watching for — and the only thing that lands is a concrete, checkable commitment (your review publicly blocking his merge), not another reassurance. You handed him power over yourself instead of asking for trust. He may still need to see it before he believes it — that's fine — but you have given him the cheapest possible way to verify.

## How to practice this

These are performance lines, so rehearse them out loud, over and over, until they become yours. Do not memorize a script; make the three moves a reflex. And be honest about the ceiling of practicing alone: reading these quietly is "preparation", and this round only becomes a reflex in front of a partner who pushes back. The Rep Kit below gives you twenty fresh opening lines you haven't seen, plus an AI interviewer configured to "stay difficult"; a human who will not accept your first polished sentence is still the best final calibration, so find one before you actually enter an interview loop. When you grade each reply, ask: did you anchor on their outcome? When the ask was wrong, did you say "no" with a "because"? Did you translate cost and risk into their units? The deeper craft — why the stated problem is rarely the real problem, and how trust is earned — lives in the "Customer Outcomes" section. This page is about drilling it fast enough to carry into a room.

## Rep Kit

The dialogues above teach the moves, but each one prints its own answer, so once you have read them they can train you on nothing. The kit below is the answer-free version: twenty opening lines you haven't seen, plus a protocol that turns an AI chat into a difficult customer, for as many reps as you want. One line per rep, answer out loud, then grade yourself against the framework: anchor on their outcome, say "no" with a "because", translate into their units — plus the judgment that sits above all three: hold or fold.

### The opening-line bank

> Fictional, for practice. Each line is a customer's opening line, tagged with the persona; the "rep" is whatever comes out of your mouth next.

1. **The VP with a date**: "My leadership deck already says this ships company-wide in eight weeks. What do you need from me to make it real?"
2. **The CFO**: "Your pilot spends more every month than the analysts it was supposed to help. Convince me not to cancel it."
3. **The hostile senior engineer**: "I read your design doc. We built this exact thing two years ago, and it failed. What do you know that we didn't?"
4. **Procurement**: "Every vendor accepts the same terms: fixed price, penalties for missed milestones, and everything you write belongs to us. Sign, or don't."
5. **The legal counsel**: "Nothing our users type may leave our network. No exceptions. And yes, I know what that does to your architecture."
6. **The champion cornered**: "Small thing. I told the executive committee it already handles Spanish contracts. It does, right?"
7. **The CISO**: "You want production data access in week one. No vendor has ever gotten that from me in under six months."
8. **The data owner**: "That warehouse belongs to my team, and the last integration crashed our nightly jobs. You get a stale read-only replica, nothing more."
9. **The executive waving the competitor**: "Your competitor demoed the same thing yesterday for half the price. Give me one reason to cancel that meeting."
10. **The frontline user**: "No offense, but the last tool they made us use cost me an extra hour every day, and I told my team so. I'll be just as honest about yours."
11. **The CEO with a pet idea**: "Set the roadmap aside. I want it to talk. A voice assistant. That is what I'm demoing at the all-hands."
12. **The compliance officer**: "Every answer this thing gives must be reproducible in an audit years from now. Will you put that in the contract?"
13. **The burned sponsor**: "The last AI vendor left us a demo and an invoice. Tell me specifically how you will be different."
14. **The engineer who wants the keys**: "Hand over the prompts and the eval set and we'll run it ourselves. What are we still paying you for after month one?"
15. **The executive tired of pilots**: "We run pilot after pilot and none of them go live. What makes yours the one that reaches production?"
16. **The union rep**: "Your assistant looks a lot like a monitoring tool aimed at my members. What does it record, and who can see it?"
17. **The operations lead**: "Whatever you deploy, my team gets the 3 a.m. page. Where is the runbook, and why should I trust it?"
18. **The sponsor before the board**: "I'm presenting this to the board on Thursday. Give me a number I can promise them."
19. **The reluctant regional manager**: "HQ loves this, and my region is the guinea pig. My people answer to me, so convince me the disruption is worth it."
20. **The scope creeper**: "Since you're here anyway, could you also do forecasting, customer emails, and the quarterly reports? Same budget."

There are no model answers below, and none elsewhere on this site. Answer each line out loud — in one breath if you can — then grade yourself against the three moves and the hold-or-fold judgment. Some of these lines carry a constraint that genuinely overrides yours, and the right answer is to fold.

### The AI customer

Paste the block below **verbatim** into any capable AI chat, without modifying it, then feed it opening lines from the bank or let it invent its own. If the chat has a voice mode, use it; every rep of these rounds is spoken.

```text
You are playing a difficult client stakeholder in front of me. I am the
Forward Deployed Engineer on their account.

Rules:
1. One scenario at a time. Pick an opening line from the list I paste below, or
   invent one in the same key: a hard opener from a named persona (an executive,
   a skeptical engineer, procurement, legal, an over-promising champion). Stay
   in character until I say "grade me".
2. Stay difficult. Don't soften because I made a good argument. Escalate for two
   or three rounds: push back on my first answer, raise the stakes on my second,
   and yield only when I truly win in your persona's terms — confidence alone
   doesn't count; yield only on something concrete your persona could act on.
3. Vary the endings. In some scenarios your persona holds a constraint that
   genuinely overrides mine — a real regulation, a fixed budget, a make-or-break
   deadline — and my right move is to fold fast, protecting only what cannot
   move; if I keep fighting those, score me low. In others the ask is one I must
   hold the line on. At the start of every scenario — even one whose line I
   supplied — quietly decide which kind it is, never tell me in advance, and if
   my line pins the ending down, vary how much I must concede and protect.
4. When I say "grade me", drop the persona and mark PASS or FAIL on each move,
   quoting my words: (a) did I anchor on your outcome before discussing the ask;
   (b) did my pushback say no with a "because" and a better path tied to a goal
   you named; (c) did I translate cost, risk, and value into your units, not
   engineering terms. Then grade the judgment — did I read right what to concede
   and what to protect? Grade hard: a typical first rep fails two of the three;
   if none fails, re-examine before praising, and never soften if I argue the grade.
5. Close with only "the one thing to fix next rep", then give the next opening line.
```

### The partner briefing

A human partner needs the same kind of instructions as the AI customer, and here they are: hand them the briefing below — printed out or pasted into a message — along with one opening line from the bank. **Do not let them read the rest of this page.** The drills above print their answers, and a partner who knows what you are being graded on will steer you toward it. Their "ignorance" of the moves is exactly what makes them a real customer.

```text
You are about to play a difficult customer, opposite someone practicing for an interview.
You need no technical background; your job is to be a person with an ask and a temper.

- Play the persona on the card you are handed — an executive, a skeptical engineer, a
  buyer. One line tells you who you are and what you want. Hold on to that "want".
- Open with the exact line you are given, then improvise in character.
- Push back at least twice before you concede anything. Reject their first answer as
  not good enough for your persona. On their second answer, raise the stakes: invent
  a deadline, a budget already spent, a boss breathing down your neck, or a vendor
  who burned you before.
- Once the session starts, pick a scenario where your persona's constraint truly
  cannot move — a regulation, a fixed date, money already spent — and hold it to the
  end. Their correct response is to give up fast and protect only what truly cannot
  break. Quietly note whether they did.
- Only yield when they truly win in your persona's terms. Sounding confident doesn't count.
- Afterwards tell them four things: one moment they locked onto what your persona
  actually cared about, or failed to; one moment their "no" came with a reason and a
  better path, or didn't; one moment they turned your technical words into your
  money, your risk, or your time, or never did; and whether they judged right when
  to stand firm and when to fold.
- End with the one thing they should fix next time.
```

In the room, your partner runs the show; afterwards you grade yourself against the framework at the top of this page: anchoring, saying "no" with a "because", translating, and the hold-or-fold judgment — the same way you would after a rep against the AI customer.

> Next: the codebase / Learning drill. Becoming useful fast in code you have never seen is the muscle this job uses every single day.

---

## References and sources

| Source | Link | Use in this page |
|------|------|----------|
| The Forward Deployed — Interview Practice | https://www.theforwarddeployed.io/interview-practice | Full translated adaptation: the three sample client-simulation dialogues, the opening-line bank, and the AI-customer / partner-briefing protocols |
