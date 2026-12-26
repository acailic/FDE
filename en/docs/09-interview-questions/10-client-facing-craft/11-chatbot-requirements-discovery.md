<!-- en-source: docs/09-面试题/10.客户面手艺/11.聊天机器人需求调研.md sha256:b95a3ac8d44423e1e2bf4d9c61f6a090de97669e11c5b644266123c9d16e4183 -->
# Role-play: I am a VP at a regional bank and I want a “chatbot”. You run the requirements discovery meeting.
This is the standard opening scenario for the FDE client-communication round. Most engineers fall into the trap within the first 90 seconds by launching straight into architecture. The question sequence below earns a high score — and so does spotting the trap hidden inside the word “chatbot”.



## 11 Role-play: I am a VP at a regional bank and I want a “chatbot”. You run the requirements discovery meeting.


One-line key point: treat “chatbot” as a presenting symptom, not a requirements spec. Spend the first two-thirds of the meeting on discovery questions (trigger, user groups, current baseline, banking-specific constraints, data situation, success metrics), then play the requirements back, converge on a measurable first slice of delivery, and finish by locking next steps with owners and deadlines.

---
## How to do it
This is the classic opening of the client-communication round, and it hides a trap: “chatbot” is itself a solution, and the VP has skipped the business problem behind it. The most common engineer failure is accepting that premise and starting to discuss the RAG architecture within two minutes. The scoring rubric demands **discovery first, proposal second**; the interviewer will time how long you keep asking questions before proposing anything. Spend the first two-thirds of the role-play on discovery, treating “chatbot” as a symptom awaiting diagnosis.

### Strong reference answer example
Open by gently digging into what is behind the request:
> “Sure — before we discuss how to build anything, I'd like to understand what prompted this. What happened that put a chatbot on your agenda this quarter?”

Then work down the discovery funnel step by step, asking roughly in this order:
- **Business problem and trigger**: “If this project landed perfectly, what would be different a year from now? What cost pressure is this creating for you today — call volume, average handling time, NPS, sales opportunities slipping away?” (The customer's honest answer is often “the board asked us for an AI strategy”, which changes scope planning completely.)
- **Users and use cases**: “Who uses it? Customers checking balances, or agents who need answers fast? Walk me through the top three contact requests by volume.”
- **Current-state baseline**: “How are these contacts handled today? Where does the process break most often?”
- **Constraints — proactively raise banking-specific requirements**: “What must this system absolutely never do? I'd expect anything customer-facing to need compliance review, with hard red lines: separating financial advice from plain information, KYC identity verification, data residency requirements. Who owns the final sign-off?”
- **Data and systems**: “Where does the answer content live today? A knowledge base, core banking APIs, or only in employees' heads? How often is that material updated, and is it clean?”
- **Success criteria and stakeholders**: “How will you judge success? Are there quantified metrics we can put into the operations review? Beyond you, which owners need to endorse this result?”

The point is that every customer answer changes how the project should be built. Here is the discovery funnel paired with replies the VP might give:

> Q: What put the chatbot on your agenda?
> A: The board asked us for an AI strategy
> → Reframe the goal: the real deliverable is a visible result that moves a metric, not a demo.

> Q: By contact volume, what are the top three customer requests?
> A: Password resets, card disputes, branch opening hours
> → These three cover roughly 60% of volume and are all low-risk scenarios: lock the v1 scope to exactly these.

> Q: What must this system absolutely never do?
> A: It must never give financial advice; anything KYC-related is strictly restricted
> → Set the hard compliance boundary: the system provides information only, never investment advice, and a human handoff path must exist from the start.

> Q: Where is the relevant information stored?
> A: Half in the knowledge base, half in Karen's head
> → “Knowledge living in an employee's head” is a data-cleanup project hiding underneath the chatbot project.

The last two pairs of questions decide whether this is an 8-week pilot or a six-month data governance program — you only get this information by asking. Note that not one of these questions touches technical architecture, yet together they define the project scope, the risk model, and the hidden dependencies more precisely than any argument over whether RAG or fine-tuning is better.

Then play it back and converge the scope:
> “Let me play back what I just heard: 60% of contact volume comes from password resets, card disputes, and branch opening hours; the core metric is handling time; anything customer-facing must be approved by compliance. My recommendation is that we don't start by building an all-knowing bot. We begin with these three highest-volume intents, use retrieval over your already-approved content as the backstop, make every answer traceable to an official source, keep a smooth handoff to a human, and measure results within 8 weeks using contact-to-human rate and customer satisfaction (CSAT). If the data validates, we add intents one at a time.”

Close by locking next steps (this is where the score is):
> “To give you a concrete proposal I need three things: the traffic data behind these contact requests, one working session with your compliance lead, and an hour with two of your senior support agents. Can we get those on the calendar this week?”

### The full conversation flow (from the customer's request to a locked project scope)

![chatbot](../../../../docs/09-面试题/10.客户面手艺/liaotianjiqiren.png)

Flowchart logic:
1. Customer: I want a chatbot
    Note: this is a solution, not a business problem
2. Core question: what is the trigger?
    Note: the customer's honest answer is often pressure from the board or a real operational pain point; the answer completely changes how the first delivery slice is planned
3. Who uses it? Customers, or internal agents?
4. What are the top three contact requests by volume? (never estimate from memory)
5. Where does the current process fall short? That is the baseline we have to beat
6. Constraints, raised proactively and early
    Note: asking early about compliance, data residency, and the sign-off owner signals field experience in the industry; in banking, separating advice from plain information is a hard red line, and it must be clear who signs off
7. Where is the information stored? A knowledge base, or only in employees' heads?
    Note: if the knowledge lives only in employees' heads, the first project is the data foundation, not the chatbot. Saying this early is worth far more than a product demo.
8. Play the requirements back, then converge the scope
    Note: lock 3 intents, 8-week pilot.
> Complete steps 2 through 7 within the first two-thirds of the conversation. The plan produced by step 8 is credible because every scope reduction traces back to an answer the customer gave themselves.

Flowchart branches:



```mermaid
flowchart TD
    A{Are the data and compliance prerequisites in place for the core intents?}
    A -->|No| B[Scope first: build the data foundation, or sharpen the intents]
    A -->|Yes| C[Propose a slim scope: 3 delivery intents with 8-week metrics]
    B --> D[Next steps: owners + deadlines]
    C --> D
```




The VP says: I want a chatbot
↓
Assess: what is the trigger?
Branch ①: the board demands an AI strategy → Reframe the goal: pick a small, visible delivery scenario that shows metric improvement
Branch ②: a real operational pain point → Go straight to the next step
↓
Extract the top three high-volume contact requests
↓
Assess: for these three requests, are the data and compliance prerequisites in place?
→ No: prioritize the data foundation, or pick an easier contact scenario to deliver first
→ Yes: propose a small pilot: lock 3 intents, retrieval over approved content, 8-week pilot, with quantified metrics
↓
Converge on next steps: owner + deadline

### The tests the interviewer throws next
The interviewer playing the VP will throw curveballs:
- “Our CEO saw the demo and wants one all-powerful GPT model.” (Acknowledge the request first, then pull the conversation back to quantified metrics)
- “Can you go live in 6 weeks?” (Yes — the small pilot can)
- “We tried a bot in 2019 and customers hated it.” (Dig into exactly where it failed — critically important information for scoping)

The interviewer will also switch conversational levels to test you: “Our head of engineering is joining — go deeper on the technical side.” Switch naturally and talk about content grounding, the evaluation setup, and human-handoff design.

### Common mistakes
- Pitching technical architecture in the first five minutes — the classic scoring mistake.
- Interrogation-style questioning with no warmth, no playbacks, and no “tell me more”; discovery is a conversation, not a form to fill in.
- Accepting the sprawling “one bot solves everything” scope wholesale instead of converging on a measurable first delivery slice.
- Ending without explicit next steps, owners, and deadlines. A rushed close is what an ordinary vendor does; driving the loop closed is what a Forward Deployed Engineer (FDE) is expected to do.

> Additional comment:
> When the trigger is “the board asked us for an AI strategy”, don't treat that answer as inferior to a business pain point. It changes the project goal: success becomes giving the board a visible, defensible results story. In that case, a small, impressive, genuinely deployable pilot fits better than the highest-ROI project nobody can see. Recognizing that the customer's real constraint is a reporting-and-narrative need, not just a business metric, is the essential difference between discovery and interrogation.
>
> Another point many people miss is conversational warmth. The funnel itself is fine, but run it as a dialogue with playbacks and “tell me more” woven in, not as a checklist interrogation. If the VP feels interrogated, they won't volunteer the crucial details — the bot that failed in 2019, the compliance lead nobody mentioned — and those details are often the most valuable information of the entire meeting.
