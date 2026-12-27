<!-- en-source: docs/09-面试题/README.md sha256:69dce721fa127cb03785ad9a1459a860f93d68f22dc624910bd47e99df0ce826 -->
# 09 Interview questions

Spoken-answer questions stored in per-topic directories: question stems and reference answers are kept as written, so you can practice speaking against them.

For a comparison with the public question bank, see [the FDEInterviews public site map](../../../docs/07-外文精读/10-FDEInterviews公开站点地图.md).

**Learn the concepts before you open your mouth**: systematic coverage of ten tracks and 171 concepts is in [10 Concept courses](../10-concept-courses/README.md). This directory drills "how to say it in 60 seconds"; the concept courses drill "why / when to choose which".

## Track directory

| Track | Description | Questions | Corresponding concept course |
|------|------|------|------------|
| [1. LLM and AI fundamentals](../../../docs/09-面试题/1.LLM和AI基础/) | Tokens, the context window, the generation loop, RAG vs fine-tuning choices, hallucination, tool calling, latency and cost, and more | 20 | [01-LLM and GenAI fundamentals](../10-concept-courses/01-llm-and-genai-fundamentals/README.md) |
| [2. RAG and Agent systems](../../../docs/09-面试题/2.RAG和Agent系统/) | RAG pipelines, chunking, hybrid retrieval, agents / guardrails, streaming, multi-source ingestion, permissioned RAG, and more | 20 | [02-Retrieval and agents](../10-concept-courses/02-retrieval-and-agents/README.md) |
| [4. Production system design](../../../docs/09-面试题/4.生产系统设计/) | Feeds / recommendations / ads / fraud / search ranking: recall, cold start, label bias, guardrail metrics, online evaluation, and more | 12 | [04-Production system design](../10-concept-courses/04-production-system-design/README.md) · [AI system design: fundamentals](../03-ai-in-production/ai-system-design-course-fundamentals.md) |
| [6. ML infrastructure and serving](../../../docs/09-面试题/06-ML基础设施与Serving/) | CUDA / GPU hierarchy, parallelism strategies, NCCL, MoE, training stability, KV cache, PagedAttention, and more | 20 | [06-ML infrastructure and serving](../10-concept-courses/06-ml-infrastructure-and-serving/README.md) |
| [8. AI security, privacy and governance](../../../docs/09-面试题/08-AI安全隐私与治理/) | Prompt injection, jailbreaks, OWASP / ATLAS, poisoning, red teaming, guardrails, PII, GDPR / HIPAA, on-prem deployment, and more | 20 | [08-AI security, privacy and governance](../10-concept-courses/08-ai-security-privacy-and-governance/README.md) |
| [10. Client-facing craft](../../../docs/09-面试题/10.客户面手艺/) | Behavioral interviews and customer scenarios: ambiguous projects, requirements discovery, hallucination pushback, accuracy negotiations, out-of-scope requests, and more | 21 | [10-Client-facing craft](../10-concept-courses/10-client-facing-craft/README.md) |

The sidebar and the titles in the tables below all come from each question's own stem (not the file names). A question number with an empty file means the body is still to be written.

---

## 1. LLM and AI fundamentals

| # | Question |
|---|------|
| 01 | [What is a context window? What are its practical limitations in production?](./1-llm-and-ai-fundamentals/1-what-is-a-context-window.md) |
| 02 | [Walk me through exactly what happens when a large language model generates a response.](./1-llm-and-ai-fundamentals/2-what-happens-when-an-llm-responds.md) |
| 03 | [Walk through the Transformer architecture end to end, without heavy math](./1-llm-and-ai-fundamentals/3-transformer-end-to-end.md) |
| 04 | [What are tokens? Why does an FDE need to care about tokenization?](./1-llm-and-ai-fundamentals/4-what-are-tokens-why-fde-cares.md) |
| 05 | [Explain temperature and top-p. In enterprise workflows, when would you set temperature to 0?](./1-llm-and-ai-fundamentals/5-temperature-and-top-p-explained.md) |
| 06 | [What are embeddings? How do they enable semantic search?](./1-llm-and-ai-fundamentals/6-embeddings-and-semantic-search.md) |
| 07 | [Why is the dot product the similarity score in attention and embeddings? When do you need to normalize to get cosine similarity?](./1-llm-and-ai-fundamentals/7-dot-product-as-similarity-score.md) |
| 08 | [What is the difference between base models and instruct models, and why should customers care?](./1-llm-and-ai-fundamentals/8-base-vs-instruction-tuned-models.md) |
| 09 | [Why do LLMs hallucinate?](./1-llm-and-ai-fundamentals/9-what-is-llm-hallucination.md) |
| 10 | [You are building a classifier to flag risky contract clauses. Should you optimize precision or recall?](./1-llm-and-ai-fundamentals/10-classifier-precision-vs-recall.md) |
| 11 | [The client wants the model to “know our documents”: prompt engineering, RAG, or fine-tuning — how do you choose?](./1-llm-and-ai-fundamentals/11-prompt-vs-rag-vs-fine-tuning.md) |
| 12 | [Your prompt plus the retrieved documents exceed the context window. What options do you have, and what are the trade-offs of each?](./1-llm-and-ai-fundamentals/12-exceeding-the-context-window.md) |
| 13 | [Why does vector search return “relevant but wrong” results? How do you fix it?](./1-llm-and-ai-fundamentals/13-rag-search-accuracy.md) |
| 14 | [Give me three concrete hallucination mitigation techniques and the cost of each](./1-llm-and-ai-fundamentals/14-hallucination-mitigation.md) |
| 15 | [When does fine-tuning beat few-shot prompting? How much data do you need? How do you prevent model performance regression?](./1-llm-and-ai-fundamentals/15-when-fine-tuning-beats-few-shot.md) |
| 16 | [What is the “lost in the middle” phenomenon, and how does it change how a RAG system assembles context?](./1-llm-and-ai-fundamentals/16-rag-context-assembly.md) |
| 17 | [What are the failure modes of tool/function calling, and how do you handle them in production?](./1-llm-and-ai-fundamentals/17-tool-calling-failures.md) |
| 18 | [You need guaranteed-usable JSON from an LLM, but it keeps breaking the schema constraints. What do you do?](./1-llm-and-ai-fundamentals/18-json-breakage-issues.md) |
| 19 | [When should you not use agents? Argue the case against agents](./1-llm-and-ai-fundamentals/19-arguments-against-agents.md) |
| 20 | [A customer says your LLM application is too slow. Give 5 ways to reduce latency and the trade-offs of each](./1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md) |

## 2. RAG and Agent systems

| # | Question |
|---|------|
| 01 | [A complete walkthrough of the RAG pipeline and the places where it usually breaks](./2-rag-and-agent-systems/1-rag-pipeline.md) |
| 02 | [Chunking documents for retrieval: how do you chunk documents for retrieval, and how do you judge whether the chunking is good?](./2-rag-and-agent-systems/2-chunking.md) |
| 03 | [Keyword search vs vector search: what do the two actually deliver in a RAG system?](./2-rag-and-agent-systems/3-vector-vs-keyword-search.md) |
| 04 | [When should you not use an agent? Making the case against building one](./2-rag-and-agent-systems/4-when-you-dont-need-an-agent.md) |
| 05 | [Before letting a customer launch a RAG system, how would you evaluate it?](./2-rag-and-agent-systems/5-evaluating-rag-systems.md) |
| 06 | [How would you chunk text from contracts, Slack threads, and table-heavy PDFs: one pipeline or several different ones?](./2-rag-and-agent-systems/6-chunking-complex-pdfs.md) |
| 07 | [Design a hybrid retrieval stack: BM25, vector retrieval, and a reranker. What does each stage fix or solve?](./2-rag-and-agent-systems/7-designing-hybrid-retrieval.md) |
| 08 | [A customer's RAG pilot answers only 60% of questions correctly. Diagnose the root cause](./2-rag-and-agent-systems/8-diagnosing-rag-at-60-accuracy.md) |
| 09 | [The customer's internal jargon is breaking retrieval. Fine-tune the embedding model, add a reranker, or rewrite the query?](./2-rag-and-agent-systems/9-jargon-breaking-retrieval.md) |
| 10 | [Design a customer-service agent with order-status lookup and returns tools: how do you keep it safe and useful?](./2-rag-and-agent-systems/10-order-lookup-and-returns-agent-tools.md) |
| 11 | [A brand wants an agent that never gives financial advice, keeps the brand voice, and never mentions competitors. Design the guardrails.](./2-rag-and-agent-systems/11-designing-guardrails.md) |
| 13 | [Your agent workflow takes 30 seconds. Design the streaming user interaction, including handling for failures mid-run.](./2-rag-and-agent-systems/13-streaming-interaction-design.md) |
| 14 | [Build a document QA system for healthcare: a wrong answer is worse than no answer. How do you make the system reliably say “I don't know”?](./2-rag-and-agent-systems/14-medical-qa-system.md) |
| 15 | [(body to be written)](./2-rag-and-agent-systems/15-designing-citation-system.md) |
| 16 | [(body to be written)](./2-rag-and-agent-systems/16-designing-text-to-sql.md) |
| 17 | [(body to be written)](./2-rag-and-agent-systems/17-exposing-mcp-to-the-model.md) |
| 18 | [(body to be written)](./2-rag-and-agent-systems/18-batch-pipeline-1000-records.md) |
| 19 | [Ingest 40 enterprise data sources (SharePoint, Confluence, Jira, Drive) with incremental sync and deletion handling](./2-rag-and-agent-systems/19-multi-source-ingestion-batch-updates.md) |
| 20 | [(body to be written)](./2-rag-and-agent-systems/20-designing-eval-framework.md) |
| 21 | [Design a RAG system that serves tens of millions of documents with per-user access control: users must never see data they are not authorized to access](./2-rag-and-agent-systems/21-rag-with-user-permissions-at-scale.md) |

## 4. Production system design

| # | Question |
|---|------|
| 01 | [Design a ranking model for a personalized feed (Instagram-style)](./4-production-system-design/1-personalized-feed-ranking-model.md) |
| 02 | [Design a music recommendation system (Spotify-style)](./4-production-system-design/2-music-recommendation-feed.md) |
| 03 | [Design an evaluation framework for an ads ranking system](./4-production-system-design/3-ad-ranking-eval-framework.md) |
| 04 | [How would you build a system to predict watch time over a video library (Netflix-style)?](./4-production-system-design/4-predicting-video-watch-time.md) |
| 05 | [Design a system that detects bot accounts and fake accounts in real time](./4-production-system-design/5-real-time-fake-account-detection.md) |
| 06 | [Designing an ad click-through rate (CTR) and conversion rate (CVR) prediction system](./4-production-system-design/6-ctr-and-cvr-prediction-system.md) |
| 07 | [Designing an ETA (estimated time of arrival) prediction system for a maps/navigation app](./4-production-system-design/7-eta-design-for-navigation.md) |
| 08 | [Designing a large-scale landmark/image recognition system](./4-production-system-design/8-image-recognition-system-design.md) |
| 09 | [Building a payment fraud detection model](./4-production-system-design/9-payment-fraud-model.md) |
| 10 | [Design a recommendation engine for an online course (or e-commerce) catalog](./4-production-system-design/10-online-course-search-engine.md) |
| 11 | [Design a ranking system for a short-video “For You” feed](./4-production-system-design/11-short-video-feed-ranking-system.md) |
| 12 | [Design learning-to-rank (LTR) for product/marketplace search](./4-production-system-design/12-learning-to-rank-marketplace-search.md) |

## 6. ML infrastructure and serving

| # | Question |
|---|------|
| 01 | [Explain how the CUDA execution model maps to hardware: grid, thread block, warp, streaming multiprocessor (SM)](./6-ml-infrastructure-and-serving/1-cuda-execution-model-hardware-mapping.md) |
| 02 | [Walk me through the GPU memory hierarchy: registers, shared memory, L2 cache, HBM. Where does data live at each level, and why?](./6-ml-infrastructure-and-serving/2-gpu-memory-hierarchy.md) |
| 03 | [What is warp divergence, and why does it hurt performance?](./6-ml-infrastructure-and-serving/3-warp-divergence.md) |
| 04 | [Explain memory coalescing and shared-memory bank conflicts. If a CUDA kernel has both problems at once, how do you fix it?](./6-ml-infrastructure-and-serving/4-coalesced-access-and-bank-conflicts.md) |
| 05 | [What is occupancy? When choosing a block size, how do you trade it off against register and shared memory usage?](./6-ml-infrastructure-and-serving/5-occupancy-tradeoff-registers-shared-memory.md) |
| 06 | [How do you tell whether a kernel is memory-bound or compute-bound?](./6-ml-infrastructure-and-serving/6-memory-bound-vs-compute-bound.md) |
| 07 | [Have you worked on ML GPU workloads?](./6-ml-infrastructure-and-serving/7-gpu-payload.md) |
| 08 | [Compare data parallelism, tensor parallelism, and pipeline parallelism: when do you use each, and how do they combine into 3D parallelism?](./6-ml-infrastructure-and-serving/8-tp-dp-pp.md) |
| 09 | [Ring All-Reduce: how it works, plus a derivation of its communication cost](./6-ml-infrastructure-and-serving/9-ring-all-reduce.md) |
| 10 | [What exactly do ZeRO and FSDP shard? How much GPU memory does each stage save? Where does gradient checkpointing fit in?](./6-ml-infrastructure-and-serving/10-zero-and-fsdp.md) |
| 11 | [We need to train a 100-billion-parameter model that cannot fit in a single GPU's memory. Design the data and model parallelism plan.](./6-ml-infrastructure-and-serving/11-training-100b-parameter-models.md) |
| 12 | [Does pipeline parallelism run over a scale-out network across nodes, or only within a single node? Map tensor parallelism (TP), pipeline parallelism (PP), and data parallelism (DP) onto the cluster's network topology.](./6-ml-infrastructure-and-serving/12-pipeline-parallelism.md) |
| 13 | [What does NCCL actually do? And why does GPU utilization still read 100% when a job is communication-bound?](./6-ml-infrastructure-and-serving/13-nccl.md) |
| 14 | [For a GPU training cluster, how do you choose between InfiniBand and RoCE?](./6-ml-infrastructure-and-serving/14-choosing-gpu-training-clusters.md) |
| 15 | [How do you handle expert load balancing in MoE models? What happens if 90% of tokens get routed to 10% of the experts?](./6-ml-infrastructure-and-serving/15-moe.md) |
| 16 | [Your training code compiles and runs, but the loss stays flat. Walk me through your debugging workflow.](./6-ml-infrastructure-and-serving/16-debugging-workflow.md) |
| 17 | [How do you keep a multi-week training job running stably through hardware failures and stragglers?](./6-ml-infrastructure-and-serving/17-keeping-multi-week-training-stable.md) |
| 18 | [What is your experience with ML infrastructure, including distributed GPU clusters?](./6-ml-infrastructure-and-serving/18-ml-infrastructure-experience.md) |
| 19 | [What is the KV cache? Why does it eat most of the GPU memory in inference serving? How do you estimate its size? Work the numbers for a 70B model.](./6-ml-infrastructure-and-serving/19-kv-cache.md) |
| 20 | [How does PagedAttention in vLLM work, and what problem does it actually solve?](./6-ml-infrastructure-and-serving/20-paged-attention.md) |

## 8. AI security, privacy and governance

| # | Question |
|---|------|
| 01 | [Explain direct and indirect prompt injection, and how each breaks LLM applications.](./8-ai-security-privacy-and-governance/1-direct-and-indirect-prompt-injection.md) |
| 02 | [(body to be written)](./8-ai-security-privacy-and-governance/2-jailbreaks-and-prompt-injection.md) |
| 03 | [(body to be written)](./8-ai-security-privacy-and-governance/3-system-prompt-leaks-and-prevention.md) |
| 04 | [Walk me through the OWASP Top 10 for LLMs — if the deployment is enterprise agents, which two risks would you prioritize?](./8-ai-security-privacy-and-governance/4-owasp-llm-risks.md) |
| 05 | [(body to be written)](./8-ai-security-privacy-and-governance/5-excessive-autonomous-permissions.md) |
| 06 | [What is data / model poisoning? How would you detect a backdoor planted through fine-tuning or embedding data?](./8-ai-security-privacy-and-governance/6-model-poisoning.md) |
| 07 | [(body to be written)](./8-ai-security-privacy-and-governance/7-mitre-atlas.md) |
| 08 | [(body to be written)](./8-ai-security-privacy-and-governance/8-defending-against-prompt-leaks.md) |
| 09 | [(body to be written)](./8-ai-security-privacy-and-governance/9-rag-poisoning-attacks.md) |
| 10 | [(body to be written)](./8-ai-security-privacy-and-governance/10-tool-poisoning-and-prompt-injection.md) |
| 11 | [Walk me step by step through how you would red-team a client-facing generative AI chatbot.](./8-ai-security-privacy-and-governance/11-red-teaming-a-chatbot.md) |
| 12 | [Designing a continuous AI red team program: team, harm taxonomy, cadence, and what to automate with PyRIT first](./8-ai-security-privacy-and-governance/12-continuous-ai-red-team-program.md) |
| 13 | [(body to be written)](./8-ai-security-privacy-and-governance/13-safety-guardrails-design.md) |
| 14 | [Comparing PII detection approaches: regular expressions, information entropy, named entity recognition, external APIs. Why can regex alone not catch person names?](./8-ai-security-privacy-and-governance/14-pii.md) |
| 15 | [Should personally identifiable information (PII) redaction happen at the AI gateway layer or the application layer? Discuss the trade-offs between the two.](./8-ai-security-privacy-and-governance/15-pii-gateway-and-application-layers.md) |
| 16 | [Design a PII redaction system for an LLM pipeline](./8-ai-security-privacy-and-governance/16-pii-redaction-system-design.md) |
| 17 | [Prompts and outputs contain personal data. Under GDPR, what does every call to an external LLM API mean?](./8-ai-security-privacy-and-governance/17-personal-data-in-prompts-and-outputs.md) |
| 18 | [A customer asks: “Will you train models on our data?” Give a precise answer, and explain zero data retention (ZDR)](./8-ai-security-privacy-and-governance/18-data-security-issues.md) |
| 19 | [A customer says: “Our data cannot leave our environment.” Lay out the deployment options for me, and what each one actually achieves.](./8-ai-security-privacy-and-governance/19-private-data-deployment-plan.md) |
| 20 | [A hospital wants to build LLM features on top of patient records. What does HIPAA actually require of your design?](./8-ai-security-privacy-and-governance/20-building-llm-in-a-hospital.md) |

## 10. Client-facing craft

| # | Question |
|---|------|
| 01 | [Tell me about the most ambiguous, ill-defined project you ever owned end to end. What did you do in your first week?](./10-client-facing-craft/1-first-week-on-the-job.md) |
| 02 | [(body to be written)](./10-client-facing-craft/2-why-choose-fde.md) |
| 03 | [(body to be written)](./10-client-facing-craft/3-long-term-business-travel.md) |
| 04 | [Tell me about a time you delivered in days what should have taken months. What trade-offs did you make, and how did you decide?](./10-client-facing-craft/4-delivering-in-days.md) |
| 05 | [How do you learn an unfamiliar domain quickly? How fast do you learn, and how do you verify you actually understand it?](./10-client-facing-craft/5-learning-fast.md) |
| 06 | [Describe the worst production incident you have encountered at a client site. What did you tell them, and when?](./10-client-facing-craft/6-worst-incident.md) |
| 07 | [(body to be written)](./10-client-facing-craft/7-saying-no-to-customers.md) |
| 08 | [(body to be written)](./10-client-facing-craft/8-failed-project.md) |
| 09 | [(body to be written)](./10-client-facing-craft/9-token-counting.md) |
| 10 | [(body to be written)](./10-client-facing-craft/10-customer-trust.md) |
| 11 | [Role-play: I am a VP at a regional bank and I want a “chatbot”. You run the requirements discovery meeting.](./10-client-facing-craft/11-chatbot-requirements-discovery.md) |
| 12 | [Explain RAG to our Chief Legal Officer in two minutes. She is sharp, extremely busy, and non-technical.](./10-client-facing-craft/12-explaining-rag.md) |
| 13 | [Role-play scenario: a CTO tells you, “We tried GPT last year and it hallucinated all over our data — AI is simply unusable.” Respond.](./10-client-facing-craft/13-fixing-hallucinations.md) |
| 14 | [(body to be written)](./10-client-facing-craft/14-calibrated-honesty.md) |
| 15 | [An executive asks you point-blank: “Can it be 100% accurate?” You have to answer without lying and without losing this deal.](./10-client-facing-craft/15-accuracy-expectations.md) |
| 16 | [Your customer says the pilot just needs to be "good enough". Define the success metrics with them on the spot.](./10-client-facing-craft/16-good-enough-is-fine.md) |
| 17 | [A customer brings 30 AI use cases. Design the workshop that picks the first one to implement.](./10-client-facing-craft/17-picking-projects-from-30-use-cases.md) |
| 18 | [Here is a jargon-heavy engineer status update. Rewrite it as an email to the steering committee.](./10-client-facing-craft/18-jargon-and-progress-updates.md) |
| 19 | [Your product demo crashes halfway through, in front of the customer. What do you do on the spot?](./10-client-facing-craft/19-explaining-a-demo-crash.md) |
| 20 | [The customer insists on fine-tuning, but RAG is clearly the better fit, and they will not budge. As a trusted advisor or vendor, what do you do?](./10-client-facing-craft/20-rag-or-fine-tuning.md) |
| 21 | [You are alone at the client site. The client asks for something out of scope, and your team is asleep in another time zone. You have to decide now.](./10-client-facing-craft/21-out-of-scope-requests.md) |
## How to use this

1. Answer each question aloud by number first, then compare against the "strong reference answers / good example answers" sections in the file
2. Diagrams and Mermaid flowcharts live in the corresponding sections; the site's Docsify already renders mermaid code blocks
3. Use the follow-up tables and common misconceptions for a second, harder round; do not just memorize definitions
4. Skip questions marked "(body to be written)", or drill your spoken structure with the corresponding concept course

## References and sources

The question bodies are edited notes compiled for this knowledge base; this directory page is original navigation.
