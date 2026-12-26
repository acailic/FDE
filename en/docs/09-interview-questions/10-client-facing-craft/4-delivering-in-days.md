<!-- en-source: docs/09-面试题/10.客户面手艺/4.几天交付.md sha256:b28c36dfa77db16beeb1d3f889ab625178ed09ae75cb9990dbea49482e6f98ad -->
# Question: tell me about a time you delivered in days what would normally take months. What trade-offs did you make, and how did you decide?
AI-native companies ask this question to separate two kinds of engineers: those who move fast and exercise judgment, and those who are simply in a hurry. What is being tested is **not speed itself but the logic of where you choose to cut**. Here is the framework.


## 04 Tell me about a time you delivered in days what would normally take months. What trade-offs did you make, and how did you decide?


**Key point in one sentence:** the scoring is not about speed, it is about the judgment behind your trade-offs. Cut only what is **recoverable and irrelevant to the decision at hand**; never touch anything involving trust or security; disclose every simplification honestly; write down the technical debt with an owner and a deadline for each item.

---

## How to answer
This question probes for a high-pressure culture (OpenAI screens for “high agency”; Scale and xAI use it to filter for candidates who thrive at pace). The trap: do not assume speed alone wins. What the interviewer evaluates is **your trade-off decision algorithm**: did you cut things that are recoverable with a small downside, or did you strip testing out of the payment path and just get lucky?
Pick a story where the deadline was real (a demo, a launch, an executive review), the schedule was compressed to 1/5~1/10 of the original, and you can state clearly what you sacrificed and why you chose it.

### Strong answer example
Cover the background and the stakes quickly, then spend most of the answer on your decision logic:
> “The client executive sponsoring the project moved the pilot review up by three weeks. We had four days to build a working document-classification demo on their real data, for a project originally scoped at six weeks of development. I ran the team through an explicit trade-off inventory — one hour sorting every requirement into three buckets:
> **Must be real**: the model had to run on their actual documents; being caught demoing on planted fake data would destroy client trust on the spot.
> **Fine to fake or simplify**: authentication — I hard-coded two demo-only users; the admin console — I edited the config files by hand.
> **Never cut**: anything touching client data security — the data had to stay inside their virtual private cloud, no simplification there.
>
> My rule for cutting: only cut what is **recoverable and irrelevant to the decision at hand**; anything that trust or security depends on is untouchable. Hard-coded authentication is fixable within a week; cutting corners in the data path, if it ever went wrong, would end the partnership outright.
> I disclosed the simplifications honestly too: during the demo I said outright, “the admin flows are simulated; the production build will have them.” Polishing a fake demo pays far less than getting caught faking it costs.
>
> We delivered in four days, and the executive approved the pilot. This is the part most people skip: I logged the technical debt — a list of all 7 simplifications, each with an owner and a fix-by date — and cleared every one of them over the following three weeks. Shipping fast is fine; sprinting with unrecorded technical debt is what gets you paged at 2 a.m. in month three after launch.”

---

> The point of this question is **not whether you cut corners** — it is whether you can clearly state which trade-offs you made. That is the difference between shipping fast and being reckless:

| Fine to simplify under pressure | Never simplify |
| ---- | ---- |
| Coverage: one data source instead of 12 | Anything touching real credentials or real business data |
| UI polish: make it work, even if it is bare-bones | Anything that cannot be rolled back without confirmation once changed |
| Generality: hard-code what will change later | Logging — without it, later debugging has nothing to go on |
| Automation: do it manually for two weeks | Access control — off limits under any circumstances |
| Tests for modules headed for the scrap heap | Tests for the modules you are keeping |

End a strong answer by making clear: **what those trade-offs cost you afterward, and whether you would make the same calls again**.

Two pointers for candidates whose resume has no client demo project.
First, the setting is swappable, as long as the deadline was externally imposed and the outcome carried real risk for others: an incident where you built a recovery tool overnight, an unmovable compliance deadline, a vendor-defined migration window, a board meeting moved up on short notice.
**Scenarios that do not count**: deadlines you set for yourself (“I challenged myself to finish it over the weekend”). With nothing genuinely at stake, the interviewer concludes you were never under real trade-off pressure and dismisses the story outright.

Second, the one-hour requirements triage is the reusable core, and explaining it clearly matters even more than the story itself: list everything on the plan and sort it into [must be real / fine to fake or simplify / never cut]. Ask each item the same question: **if this simplification is exposed at the worst possible moment, how much does it cost?**
A simulated admin screen breaking earns some ribbing; faked demo results getting exposed destroys the partnership. That one question is, at bottom, the judgment this question tests. The triage works for client pilots and internal projects alike.

## Follow-up questions the interviewer will ask
- “What went wrong afterward?” Prepare a real answer: something did break — or almost broke — and the incident refined your rules for making trade-offs.
- “How did you get the whole team behind these trade-offs within an hour?” Explain that you made the trade-offs visible (the three buckets on a whiteboard), so it was a collective decision rather than a slow drift of compromises and unnoticed simplifications.
- “Would you do it again?” Answer: yes, with one change — and say what the change is.
- The xAI-style deep dive: the interviewer will confirm whether **you personally did the work or only coordinated it**. Prepare first-person specifics such as: “I wrote the data ingestion pipeline; Maria built the mocked-up UI.”

## Common mistakes
- Cutting user-facing quality or security-related modules: that is recklessness, not judgment.
- No clear trade-off logic, just “we focused on the essentials”: the interviewer reads that as luck, not ability.
- Hiding the simplifications from the client or the team: deliberate concealment is an instant red flag; a disclosed simplification is an engineering trade-off.
- Ending without paying down the technical debt: all speed and no cleanup reads as leaving the mess for someone else.

---

### Editor's note
Be ready — “what went wrong afterward?” is the very next question, and it needs a real answer. A fastest-delivery story with no failures anywhere sounds either invented or lucky; neither shows judgment.
If your trade-offs cut user-facing or security-related quality, this question is a straight fail — that is recklessness riding on a deadline.
xAI-style interviewers will also dig to confirm whether you built it yourself or merely coordinated. Prepare first-person specifics such as: “I wrote the data ingestion pipeline; Maria built the mocked-up UI.”

### Discussion
Share how you would approach this question, the follow-ups you were asked, or your real interview experience...


> The triage method is solid, with one addition: **write the trade-off list down before you make the trade-offs, not after the fact**. A photo of the whiteboard or the timestamped message you sent the team proves the trade-offs were deliberate decisions. Reconstructing them from memory when the interviewer asks “what went wrong afterward?” turns them into post-hoc excuses.
