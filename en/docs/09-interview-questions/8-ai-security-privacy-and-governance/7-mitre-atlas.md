<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/7.MITRE_ATLAS.md sha256:a11da33a4ddf0fc4d05c6c5332458bc2ae028df42f2ff382c03ac0d8184c996d -->
# Explain MITRE ATLAS. How would you map an observed attack on an AI system onto its tactics and techniques?

ATLAS questions exist to filter candidates: to separate the people who can only name the framework from the people who can run an incident through it. That mapping exercise — take one real attack and break it down stage by stage along the kill chain — is what the interviewer actually wants to hear.



**07 Explain MITRE ATLAS. How would you map an observed attack on an AI system onto its tactics and techniques?**



> TL;DR: ATLAS is ATT&CK for AI systems: a knowledge base of the tactics and techniques attackers use against machine learning, built from real security incidents. The way to answer is to take one observed attack and map it stage by stage from start to finish (reconnaissance through impact), then say which link in the chain you would cut, and why that is the cheapest place to cut it.


### How to approach it
Spend two sentences on what ATLAS is and why it exists, then immediately give a complete example: pick one attack and walk through every tactical stage out loud. Interviewers have watched plenty of candidates explain ATLAS and then stall; the working mapping is what creates the separation. Close by stating what this mapping buys in real operations — a framework that cannot support decisions has no practical value.

### Strong answer
MITRE ATLAS is ATT&CK's sister framework for AI: a knowledge base of attacker tactics and techniques specific to attacks on machine learning, sourced from real security incidents and red-team exercises rather than invented scenarios. It keeps the kill-chain structure security teams already know (reconnaissance through final impact), adds AI-specific tactics such as ML model access and ML attack staging, and includes techniques such as prompt injection, model evasion, training data poisoning, model extraction, and inference-stage abuse. The point of the shared vocabulary: your security operations center (SOC) can analyze an AI security incident with the same approach it uses for ordinary incidents.

**The mapping itself (where the points are)**
Say we observe this attack: a poisoned page in the customer's wiki causes their RAG assistant to steer users to an attacker's link to “verify credentials.”

The mapping:

Reconnaissance: the attacker probes the public chatbot and confirms it cites wiki content (searching application resources / target discovery).

Initial access: writing into a weakly governed wiki space the indexer will crawl. ML attack staging: crafting the page so it is retrieved first for high-traffic queries (craft adversarial data).

Execution: once the page enters the context, an indirect prompt injection fires (LLM prompt injection, AML.T0051).

Impact: phishing built on the model's output; the assistant's own credibility is the asset being exploited.

Five stages in total, five places to deploy a control and cut the attack chain. That is the operational payoff of mapping: it turns the vague “something is wrong with the AI” into a specific conclusion — initial access happened at the wiki write, so a source allowlist for the indexer is the cheapest blocking point.


**The attack chain with the blocking point marked**
```mermaid
flowchart LR
    A[Reconnaissance<br/>probe the chatbot, learn it cites the wiki] --> B[Initial access<br/>write into a weakly governed wiki space]
    B --> C[ML attack staging<br/>craft the page, rank-optimized for high-traffic queries]
    C --> D[Execution<br/>indirect prompt injection fires on retrieval]
    D --> E[Impact<br/>phishing on trusted model output]
    B -.->|Cheapest blocking point:<br/>source allowlist for the indexer| G[Control gap]
```

Five stages, five control points where the chain can be cut. The practical value is specificity: the wiki write — the initial access step — is the cheapest place to block.

> “Pick 8 to 10 relevant techniques and define a detection for each” is itself worth showing; the deliverable is a small table, not a program. For a RAG agent, the first six rows:


| Technique | Detection signal | Log source |
| ---- | ---- | ---- |
| Direct prompt injection | the injection-pattern classifier fires for a single user; alert volume from one IP spikes | gateway request logs |
| Indirect prompt injection | a chunk awaiting retrieval is flagged by the same classifier before it enters the context | retrieval pipeline logs |
| Corpus poisoning | a newly added document suddenly dominates retrieval results for high-value queries | index diffs + retrieval frequency |
| System prompt extraction | the canary string appears in any output | response filter |
| Model extraction / distillation | high-volume, regular query behavior from a single principal | gateway rate metrics |
| Denial-of-wallet | one principal's token consumption drifts abnormally from baseline | billing / usage telemetry |

This table actually lands in a SOC because of two properties: every detection is computable from logs this deployment already produces (no new ML models needed); and once alerts carry technique IDs, every row reuses an existing incident runbook directly. That is what “shared vocabulary” means in practice: the AI system stops being an inexplicable special case for the SOC and becomes six new rows in a matrix they already run.

Operationally, ATLAS pays off in three places: incident response (building the timeline, locating the control gap), red-team planning (generating a coverage matrix of which techniques we have actually tested against this deployment), and CISO communication (mapping mitigations onto the MITRE framework turns a vague “trust us” into a gap analysis their team can audit). When a security review asks “how do you think about AI threats,” showing up with an ATLAS-mapped threat model can end a meeting that would otherwise run another four weeks.


### Follow-up questions interviewers commonly ask
- “When do you use ATLAS versus the OWASP Top 10 for LLMs?”
OWASP is a prioritized risk list for developers, used at application design time; ATLAS is an attacker-behavior model for operators, used for detection, incident response, and red-team coverage. Top 10 at design review, ATLAS inside the SOC; use them together.
- “Where does ATLAS fall short?”
Frontier coverage is thin: agentic, multi-step tool-abuse attack chains are newer material, with far less published work than classic evasion and poisoning techniques. Do not let the framework fence in your thinking; the framework is a floor, not a ceiling.
- “How would you land it with the customer's SOC?”
Pick the 8-10 techniques that fit this deployment and define a detection or mitigation for each; wire the AI gateway and retrieval logs into their SIEM, tag alerts with technique IDs, so incident triage reuses the existing runbooks.

### Common mistakes that cost points
1. Explaining the framework and never doing the mapping. The question explicitly says “one observed attack”; the interviewer is checking whether you can produce a complete attack chain.
2. Confusing ATLAS with ATT&CK, or claiming ATLAS can replace it. AI attacks often ride alongside conventional intrusions; the two frameworks are used together.
3. Treating “full coverage” as the goal (“we would map every attack”) instead of focusing the decision. What senior roles test: name where in the attack chain you would block, and why that is the cheapest option.
4. Not knowing any specific technique. You do not need to memorize IDs, but if you cannot name techniques ATLAS covers — prompt injection, model extraction, data poisoning — the interviewer concludes you only memorized keywords.


The question deliberately says “an observed attack”; explaining the framework without a staged attack chain is the most common way to lose points. What is being tested is not coverage (“we would map everything”) but **decision-making**: point at the blocking point in the attack chain and justify why it is the cheapest. Prepare your “ATLAS versus the OWASP Top 10” answer in advance; the clean standard version: OWASP is for developers at design time, ATLAS is for operators in the SOC, they are used together and neither replaces the other.

### Discussion · 1
Share how you would answer it, the follow-up questions you were asked, or how a real interview went...


One point worth stressing: ATLAS technique IDs change between releases, so detection rules in the SIEM need to be pinned to a fixed ATLAS version. Teams that hard-code IDs and never remap them find their coverage matrix quietly broken after a framework update.
