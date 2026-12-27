<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/18-日志监控与可观测性.md sha256:935915bec8f73a2152a2ddf95f0931666108e3259a038cd05efbbd26fe3789ee -->
# 18. Logging, monitoring, and observability

## One-sentence intuition

Logs tell you "what happened", metrics tell you "trends and health", tracing tells you "which components one request passed through and where it got stuck" — only when the three come together is the system truly "observable".

## Questions this lesson answers

- What are Logging / Monitoring / Observability, respectively? Why are they a "spectrum" rather than a perfect-score checklist?
- How do the "three pillars" of observability — logs / metrics / traces — collaborate to debug?
- Why does production need structured (JSON) logs while local development prefers readable text?
- How do you choose between Prometheus / Grafana / Jaeger and New Relic / Datadog?
- How do you set alerts so people don't get "alert fatigue"?

---

## Core concepts in detail

### 1. Mindset first: practice is a spectrum; there is no "100% observable"

Logging, Monitoring, and Observability could each fill an entire course on their own; and the industry has no perfect-score state of "our company has implemented every best practice" — everyone advances along the spectrum as resources allow. Knowing this first means the pile of product names later won't intimidate you.

This lesson leans practical, combining code-based intuition (most courses in the series deliberately avoid code; this one is the exception).

### 2. Why you need it: the distributed reality

Modern backends run on many servers across many regions, with users distributed worldwide. You need tools and methodology to track: **what is happening inside the services and what state the infrastructure is in**.

A rough division:

| Concept | Intuition | Output |
|------|------|------|
| **Logging** | Recording important/suspicious/security-relevant events + metadata | "What happened" |
| **Monitoring** | Continuously watching health and performance, aggregating history and near-real-time state | "Trends and whether something is abnormal" |
| **Observability** | Inferring internal state from external outputs | "Observable" only once all three pillars are in place |

"Near real time" usually carries about a **10–15 second** delay: if you shove data in every millisecond, the observability system itself gets flattened.

### 3. The three pillars of observability

1. **Logs**: records of request lifecycles, startup/shutdown, business events, and so on.
2. **Metrics**: quantifiable numbers — QPS, error rates, latency, business volume (like how many Todos were created); strongly tied to monitoring.
3. **Traces**: treat one request as a "transaction": from the entrance (frontend / LB / backend) through Handler → Validation → Service → Repository → DB, see which components it reached and where it failed.

#### Monitoring vs observability (a one-sentence comparison)

- **Traditional monitoring**: tells you "there's a problem" (an alert), but often stops there.
- **Observability**: once you've instrumented correctly, it not only says "there's a problem" but can point at "where the problem is".

#### The collaborative debugging workflow (the course's core story)

1. Set thresholds: e.g. error rate > 80% → Slack webhook alert.
2. Open **Metrics**: look at throughput, errors, latency, etc.
3. Jump from the metrics to the relevant **logs** (logs of failed requests).
4. Jump from a log line to the **trace**: which function the request entered, where it was passed, where it died.
5. Locate and fix quickly based on that.

The common open-source stack: **Grafana (dashboards) + Prometheus (metrics) + Loki/Promtail (logs) + Jaeger (tracing)**; or all-in-one commercial options like **New Relic / Datadog** (this course demos with New Relic).

### 4. Logging in depth

#### 4.1 Log levels

| Level | Use |
|------|------|
| **debug** | Local troubleshooting, lots of detail; usually off in production, otherwise it floods the screen |
| **info** | Normal business events (like a Todo created successfully), successful operations |
| **warn** | Between success and error, like a user mistyping a password — usually not a system fault |
| **error** | Real errors: validation failures, failed DB queries |
| **fatal** | Extremely severe; the process usually exits and gets restarted by the orchestrator |

#### 4.2 Structured vs unstructured

- **Development**: leans toward **human-readable** console text (colorable), so you can spot problems at a glance.
- **Production**: **structured logs**, most commonly **JSON** (status, message, userId, requestId…), easy for ELK, Loki, Grafana etc. to parse and search. Plain text lines make it hard to reliably extract userId / requestId.

The principle: **readable locally, parseable in production**.

#### 4.3 Practical points (the concepts behind the code demo)

- Choose the level by environment at startup: local → debug/info; production → info.
- Request-entry middleware: create a **transaction / span**, write in service, env, IP, UA, requestId, userId, email, tenant, etc., put it into the **request context**, and downstream Services take it out and keep attaching attributes.
- Every important step: instrument with `info`/`debug`/`error`; on failure attach the error to the trace; on success emit the business-event log (Todo created + id/title/category/priority).
- **Instrumentation**: the practice of measuring function/request attributes.
- **OpenTelemetry**: the cross-language open standard with its SDK/ecosystem; even with New Relic you can hook up the OTel Collector for more control.

### 5. Monitoring and metrics

Monitoring = continuously watching health and performance, tracking patterns over time.

**Metrics** = concrete numbers (a historical window or the last few tens of minutes):

- How many requests were handled and how many failed (anything at or above some non-success status-code convention is usually counted as failure)
- Business metrics: Todos created, failures
- Runtime: GC, memory, throughput, average response time, etc.

On the dashboard: from the error rate → relevant logs → a single log line's fields (app, env, error code, host, IP, level, method, path, spanId, timestamp) → the linked trace → the transaction detail for a given route.

### 6. Tooling-selection intuition

| Route | Components | Fits |
|------|------|------|
| Open-source Grafana stack | Prometheus + Grafana + Loki/Promtail + Jaeger | Staffed teams that want control and predictable cost |
| Commercial all-in-one | New Relic, Datadog, etc. | Small teams that want less ops and fast onboarding |

Standing up a full observability setup is not simple; without experience or headcount, commercial options are often more pragmatic. Either way, you need:

- **Development**: logging from code, embedding metrics, passing trace context
- **DevOps / infrastructure**: collection, storage, dashboards, alerting pipelines

### 7. Alerting and "alert fatigue"

Where the roadmap and this lesson agree:

- Define meaningful thresholds
- Alerts should be **actionable**
- Alert only on what is genuinely necessary, so screen-flooding doesn't train people to ignore real failures

(Example: a spiking error rate pings Slack, not every debug line paging a human.)

### 8. Security and compliance reminders (a nod from the roadmap)

Avoid writing passwords, API keys, and other sensitive data into logs; log retention and access must also satisfy compliance — echoing lesson 17 on configuration and lesson 20 on security.

---

## Checklist

- [ ] Understands what question logs / metrics / traces each answer
- [ ] Structured JSON in production; readable text locally; levels switched per environment
- [ ] Key requests carry a requestId / trace; critical business events have context (userId etc.)
- [ ] Dashboards exist for throughput, error rate, latency; alerts are actionable and not excessive
- [ ] The debugging path — alert → metrics → logs → traces — is connected end to end
- [ ] Both sides are in place: development instrumentation + infrastructure collection
- [ ] No sensitive plaintext lands in logs

## Common pitfalls

1. **Monitoring without tracing**: you know "it's down" but not "where it's down".
2. **Full debug logging in production**: costs and noise explode, and details may leak.
3. **Plain-text production logs**: fragile for tools to parse; finding a userId is agony.
4. **Too many alerts**: alert fatigue → real problems drown.
5. **Thinking buying Datadog makes you observable automatically**: without code instrumentation, the dashboards are empty.
6. **Passwords / tokens in logs**: the observability system becomes a leak channel.

## Lessons before and after

- **Before**: lesson 16 on error handling already mentioned Sentry, ELK, and alerting; lesson 17 on configuration decides log levels and export targets.
- **After**: lesson 19 on graceful shutdown — the process should log clearly while shutting down; lesson 20 covers audit logs and security events; lesson 21 uses tracing/profiling to **measure before optimizing**; lesson 29 on DevOps touches collection and release pipelines.

## References and sources

- Source subtitles: `待整理的后端开发课程/18.md`
- Course roadmap: Logging / Monitoring / Observability, the three pillars, structured logs, Prometheus/Grafana, avoiding alert fatigue
