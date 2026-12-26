<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/25-语音与Voice-AI.md sha256:61ecd1bcddf526670d61fcd0f3cc990ea39ee717cfb31dbd2798b6877c2852c9 -->
# Speech and Voice AI

One-sentence intuition: Voice AI is usually a "listen–understand–speak" pipeline; end-to-end models are evolving, but enterprise delivery still has to nail latency, barge-in, accents, privacy and the handoff to humans.

## Intuition

The classic pipeline:

1. **ASR (Automatic Speech Recognition)**: speech → text;  
2. **LLM / NLU**: text understanding, dialogue, tools;  
3. **TTS (Text-to-Speech)**: text → speech;  
4. Optional: **VAD** voice activity detection, **speaker diarization**, emotion/speaking-rate features.

There are also speech-native / end-to-end real-time models that hide the intermediate text to cut latency, but enterprise integration, auditing and injecting business logic mid-conversation are sometimes harder.

```mermaid
sequenceDiagram
  participant U as User
  participant V as VAD/streaming ASR
  participant L as LLM/Agent
  participant T as TTS
  U->>V: audio stream
  V->>L: partial/final text
  L->>T: reply text (streaming)
  T->>U: audio stream
```

Core experience metrics:

- **End-to-end latency** (from the user stopping to talk to the reply starting);  
- **Barge-in / interruption**;  
- **Word error rate / entity error rate**;  
- **Naturalness and brand voice**;  
- **Call completion rate / transfer-to-human rate**.

## Worked example (numbers/scenarios)

**Scenario: phone customer support**  
Goal: a first response with under-800ms felt latency. Approach: streaming ASR partial hypotheses + speculative LLM + streaming TTS; confirm key entities (order number) with a read-back check.

**Scenario: meeting minutes**  
Non-real-time: ASR → speakers → LLM summary. The risks are wrong-speaker attribution and hallucinated to-dos — the summary must be clickable back to timestamps.

**Scenario: dialects and noise**  
General-purpose ASR collapses on entity words under factory-floor noise. Use in-domain hotwords, noise reduction, or a human second confirmation.

Cost sketch: per-minute charges for real-time voice plus LLM token fees; a bad silence and barge-in policy keeps billing while nothing useful happens.

## Trade-offs interviewers ask about

1. **Pipeline vs end-to-end speech models**  
   - Pipeline: explainable, easy to insert business logic, swappable components.  
   - End-to-end: potential on latency and paralinguistics (tone); ecosystem and controllability still being evaluated.

2. **Does every voice application need an LLM?**  
   - IVR keypresses / fixed intents can stay on NLU; keep the LLM for complex conversations.

3. **Voice cloning?**  
   - Great experience, high legal and consent risk — be cautious by default.

4. **Bolting a voice layer onto a text chatbot?**  
   - Not enough. Turn length, confirmation policy, latency and barge-in all have to be redone.

## How FDEs use this in the field

- Fix the scenario first: real-time phone / async meetings / embedded devices — the architectures differ.  
- Privacy: recording retention, cross-border transfer, sensitive words.  
- Eval set: real accents and noise, not just quiet read speech.  
- Transfer to humans: confidence and user-frustration detection.  
- With the frontend: bring the WebRTC/SIP team into the project at the same time; don't just build the LLM part.

### Design essentials

- **Short confirmations**: read back key slots.  
- **Interruptible**: the TTS buffer must be clearable.  
- **Text fallback**: the same session can switch to chat.  
- **Hotword lists**: product names, place names.  
- **Timestamp alignment**: summaries stay traceable.  
- **Emotion escalation**: cursing → human.

### Failure modes

- An ASR error → the LLM confidently does the wrong thing (an amplification chain).  
- TTS reads out internal reasoning that should never be spoken.  
- Long monologues leave the user no window to jump in.  
- Ignoring "um/uh" causes false truncation.

## Related notes in this knowledge base

- Concepts: [26-autoregressive-decoding](./26-autoregressive-decoding.md), [27-model-routing-and-cascading](./27-model-routing-and-cascading.md), [11-why-llms-hallucinate](./11-why-llms-hallucinate.md), [23-multimodal-and-vlm](./23-multimodal-and-vlm.md)  
- Interview questions: [20. Ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [17. Tool-calling failures](../../09-interview-questions/1-llm-and-ai-fundamentals/17-tool-calling-failures.md)

## Going deeper: metrics dashboard

- ASR: WER / entity accuracy
- LLM: task completion rate, tool success rate
- TTS: time to first byte of audio
- Session: barge-in success rate, transfer-to-human rate, average handle time

Break it down per component — only then do you know which segment the money should go to.

## Recap

Voice AI is latency-sensitive pipeline engineering. Streaming, barge-in, confirmation read-backs and privacy decide whether you can take the call at all; model selection is only one part of it.

## Supplement: the barge-in state machine (simplified)

States: listening → inferring → speaking → (interrupted) → stop playback → listening.  
Every arrow needs to be tested. A Voice demo that only tests "reading the script out loud in a quiet room" will fall over in production.


## Practice exercise (optional)

1. Using this note's concepts, find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flow diagram three people can understand.  
3. Give that decision point 5 regression test cases (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and check it against your gaps.

## Glossary (this note)

Collect the terms that appear for the first time in this note into the team vocabulary list, so the same concept doesn't circulate under several names (mixing "hallucination / hallucination generation" or "alignment / calibration"). Terminology consistency is itself a collaboration-efficiency problem.

## References and sources

- Original synthesis: pipeline metrics and enterprise scenarios.  
- Mainstream ASR/TTS cloud documentation and real-time conversation API references.  
- The barge-in and VAD concepts from the classic literature on spoken dialogue systems.  
- Vendor engineering blogs on end-to-end real-time speech models (for tracking).
