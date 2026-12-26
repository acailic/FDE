<!-- en-source: docs/05-能力补强/零基础编程补课地图.md sha256:b0491355045e9a5eed57810e6d674f3477a7610a2ec5d2601c1a508042f2f84c -->
# Programming catch-up map for total beginners

For readers whose programming is weak but who ultimately want to take the FDE path. The goal is to be **ready to merge into week 2 of the career-changer path within 2–4 weeks** — not to become a competitive programmer, and not to "learn every framework".

For the full path, see [Learning path — beginners](../00-getting-started/learning-path-beginners.md).  
Once you meet the bar, enter **week 2 (delivery methodology)** of [Learning path — career changers](../00-getting-started/learning-path-career-changers.md).

---

## 0. Before you start: what you actually need to learn

At minimum, field work as an FDE needs these four "hands-on abilities":

| Ability | Minimum bar | Why it matters |
|------|----------|----------|
| Reading/writing Python scripts | Functions, reading and writing files, handling JSON | Glue code, eval scripts, and small tools all depend on it |
| Calling HTTP APIs | Sending requests with headers, reading status codes, parsing responses | LLMs, business systems, and webhooks are all APIs |
| Managing secrets and configuration | Secrets go in environment variables, never in Git | The first red line in a customer environment |
| Telling a story with Git | Clear commits, a README that lets others run it | Handoffs, collaboration, interview portfolio |

**Deliberately not doing (first four weeks)**: grinding algorithm problem sets, learning 3 agent frameworks, configuring a complex front end, agonizing over IDE themes.

---

## 1. Learning principles

1. **Every week must produce something runnable** — a week without an artifact does not count as learning  
2. **Go deep in exactly one language**: **Python 3.11+** recommended  
3. **APIs and scripts first, frameworks later** — HTTP + files are more fundamental than LangChain  
4. **Manage everything with Git** — `git init` from day one  
5. **Cap each day at 60–90 minutes**, extend on weekends for the weekly artifact; steady delivery beats stacking courses on late nights  
6. **Keep "where I am stuck" notes** — the sticking points themselves are learning signals  

### Environment suggestions (any one of these is fine)

- macOS / Linux: terminal + VS Code / Cursor  
- Windows: prefer **WSL2** to reduce path and command differences  
- Python: the official installer or `uv` / `conda`, your pick; keep the virtual-environment habit  

```bash
# Example: venv
python3 -m venv .venv
source .venv/bin/activate   # Windows WSL / macOS / Linux
pip install requests pandas
```

---

## 2. Four-week outline (executable version)

### Week 1 — Python and the environment

**Goal**: independently write small scripts that process tabular data.

| Day | What to learn | Exercise |
|----|--------|------|
| 1 | Installing Python, venv, pip; Hello World | Print the current time and working directory |
| 2 | Variables, types, `if/for`, functions | Write `mean(nums)` |
| 3 | Lists/dicts, exceptions with `try/except` | Count word frequencies (for a given passage) |
| 4 | Reading and writing text and CSV (`csv` or `pandas`) | Read an employee table, count by department |
| 5–7 | Clean up the script + README | **Weekly artifact**: `summary_csv.py` + sample data + run instructions |

**Weekly artifact acceptance**

- [ ] `python summary_csv.py data/sample.csv` runs  
- [ ] A missing file produces a friendly error, not a Traceback thrown in your face  
- [ ] The README states the required Python version and how to create the venv  

**Common pitfalls**

- Installing packages all over the globe → always use a venv  
- Chinese-character paths/encoding → set `encoding="utf-8"` explicitly on CSV  

---

### Week 2 — HTTP APIs and secrets

**Goal**: call external APIs (including LLMs) safely, and understand the request path.

| Day | What to learn | Exercise |
|----|--------|------|
| 1 | HTTP methods, status codes, JSON | Use `curl` or a browser to look at a public API |
| 2 | `requests`/`httpx`: GET/POST, timeouts, retry intuition | Write `get_json(url)` |
| 3 | Headers, bearer tokens; environment variables with `os.environ` | Keep the secret in `.env` (locally) or a shell export |
| 4 | `.gitignore` to ignore `.env`, `.venv` | Deliberately rehearse "almost committing a secret" once, then undo it |
| 5–7 | Wire up any LLM API (follow the provider's Quickstart) | **Weekly artifact**: `chat_once.py` reads a question, prints the reply, logs the call |

**Weekly artifact acceptance**

- [ ] **No** real secrets in the repository  
- [ ] A `.env.example` exists: `API_KEY=your_key_here`  
- [ ] Handles timeouts and non-200s: prints the status code and a response summary  
- [ ] The README covers cost and compliance reminders (do not feed customer data to free trials)  

**Narration exercise (record yourself for 60 seconds)**

> "User input → my script → HTTPS → the model provider → JSON comes back → I print it. The secret lives in an environment variable, never in Git."

**Common pitfalls**

- Hardcoding the key and posting a screenshot to the group chat  
- No timeout set, so requests hang forever  
- Printing the full response including sensitive fields  

Minimal skeleton example (illustrative, not full engineering):

```python
import os, requests

API_KEY = os.environ["API_KEY"]  # raises KeyError if missing; make this a friendlier message if you like
url = "https://api.example.com/v1/chat"  # replace with your provider's endpoint
resp = requests.post(
    url,
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"messages": [{"role": "user", "content": "Hello"}]},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

---

### Week 3 — Git and small project structure

**Goal**: someone else can get the project running from the README alone.

| Day | What to learn | Exercise |
|----|--------|------|
| 1 | `init/status/add/commit/log` | Put the week 2 script under Git |
| 2 | `branch`, viewing diffs | Branch, change the prompt, merge back |
| 3 | Remotes: GitHub/Gitee, your pick; `push` | A private repo works too |
| 4 | Project structure: `src/`, `data/`, `README`, `requirements.txt` | Split into `main.py` / `config.py` |
| 5–7 | A README written for a "stranger" | **Weekly artifact**: a clean repo + a screencast or GIF of it running (optional) |

**Recommended minimal structure**

```text
my-fde-starter/
  README.md
  requirements.txt
  .gitignore
  .env.example
  src/
    main.py
    config.py
  data/
    sample.txt
```

**Weekly artifact acceptance**

- [ ] After cloning, runnable in at most 5 steps per the README (apart from getting your own API key)  
- [ ] Commit messages make sense (e.g. `add env-based api key loading`)  
- [ ] `.gitignore` includes `.env`, `.venv`, `__pycache__/`  

**Common pitfalls**

- Cramming a week of garbage into one commit  
- A README that only says "pip install and then run" without naming the entry file  

---

### Week 4 — A minimal "knowledge Q&A" demo

**Goal**: build a local Q&A that is **deliberately crude but honest**, and spell out "what is still missing for production".

Two paths (pick one and do it thoroughly):

| Path | How | Suits |
|------|------|------|
| A. Manual augmentation | Paste relevant passages into the prompt, then ask the LLM | Fastest way to build intuition |
| B. Keyword retrieval | Chunk locally → score by keywords, take top-K → stuff into context | Closer to the shape of RAG |

**Suggested task breakdown**

1. Prepare 5–10 local `.md`/`.txt` files (public policy samples are fine; no real customer data)  
2. Implement: question in → find relevant passages → call the LLM → output the answer + "supporting passages"  
3. Deliberately ask a question that is **not in the corpus** and see whether it makes things up  
4. Write half a page: a "gap-to-production list"  

**Weekly artifact acceptance**

- [ ] The demo runs, and shows at least one "should refuse / should say I don't know"  
- [ ] The docs state: no permissions, no eval set, no observability, no cost controls  
- [ ] Check off 5 "still missing" items against the [Productionization checklist](../03-ai-in-production/productionization-checklist.md)  
- [ ] (Bonus) Against [RAG practice essentials](../03-ai-in-production/rag-practice-essentials.md), write in your own words "which layer my demo belongs to"  

**Half-page production gap example (copy the structure)**

```text
What this demo can prove: retrieval + generation hallucinates a bit less than raw chat.
It still cannot go to production, because:
1. No user identity or document ACLs
2. No frozen golden set or regression tests
3. Secrets/logs not up to enterprise standards
4. No HITL or human escalation
5. Cost and latency unmeasured
Next step: add 20 golden questions before talking about frameworks.
```

---

## 3. Concept notes to read in parallel (no coding required)

Reading only: set aside 2×30 minutes each week:

| Week | What to read | Output after reading |
|----|--------|----------|
| 1 | [What is an FDE](../01-understanding-the-role/what-is-fde.md) | 200 words: why I might or might not be a fit |
| 2 | [Enterprise AI in production overview](../03-ai-in-production/enterprise-ai-in-production-overview.md), the "when not to use an LLM" part | List 3 examples where an LLM should not be used |
| 3 | The [Discover-Design-Deploy-Review](../02-delivery-methodology/discover-design-deploy-review.md) overview | Write the four stages from memory, one line each |
| 4 | The first half of [Evals and guardrails](../03-ai-in-production/eval-and-guardrails.md) | Explain "why cheering at a demo is not success" |

---

## 4. Daily rhythm template (90 minutes)

| Block | Minutes | What to do |
|----|------|--------|
| Learn | 25 | Work through one small concept from a tutorial/docs |
| Build | 45 | Work on your weekly artifact's code |
| Log | 15 | Write: what I learned today / where I'm stuck / tomorrow's first cut |
| Rest | 5 | Stop. Pick it up tomorrow; do not grind through the night  

Stuck on the same point for 3 days in a row: switch resources or break the problem into smaller pieces, rather than "watching 10 more videos".

---

## 5. Merge-in criteria (self-check before entering week 2 of the career-changer path)

- [ ] You can independently complete an API script with secret management  
- [ ] You know basic Git (read the log, make one meaningful commit)  
- [ ] You can narrate "where the request comes in and where it goes out"  
- [ ] You know what hallucination is and why evals are needed  
- [ ] You have a demonstrable mini project (even a crude one)  
- [ ] You can name that project's 5 gaps to production  

**If you miss the bar**: extend weeks 2–4; do not jump straight into Decomposition interview training — with an unstable foundation you will keep reworking things later.

---

## 6. Resource type suggestions (no single course is mandatory)

| Topic | Type | Notes |
|------|------|------|
| Python | The official Tutorial | Stable, ad-free |
| HTTP/JSON | MDN or any "HTTP basics" material | Knowing status codes is enough |
| Git | The first chapters of the official Pro Git book / short videos | Learn the five everyday commands first |
| LLM APIs | Your provider's Quickstart | The official site is the source of truth; guard against outdated material |
| Optional | Books like *Automate the Boring Stuff* | Builds scripting intuition |

This knowledge base does not bind to any paid course, to avoid link rot; pick whichever one actually lets you produce the weekly artifact.

---

## 7. Going further (optional, weeks 5–6)

If you still have capacity after four weeks, pick **one** of these:

1. Add 20 golden questions to the demo (right/wrong/should refuse)  
2. Run it in Docker (one `Dockerfile`)  
3. Add a minimal web page (Streamlit/Gradio, your pick) doing nothing but input and output  
4. Read the entry file of a small open-source project and draw the request path  

Then enter the career-changer path, and invest your time in [requirement discovery](../02-delivery-methodology/discovery-and-problem-decomposition.md) and [Decomposition](../04-interviews/decomposition-interview.md).

---

## 8. Do this right after reading

- [ ] Set up a venv + an empty Git project today  
- [ ] Put this week's artifact title on your calendar (acceptance on Friday)  
- [ ] Apply for an API key used only for learning, and set up usage alerts  

## References and sources

This note is an original catch-up map; the merge-in criteria align with [Learning path — beginners](../00-getting-started/learning-path-beginners.md).
