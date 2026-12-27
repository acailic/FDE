<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/07-序列化与反序列化.md sha256:4b1bac6160c39ad547422b83ed3253dcd934bed7c1ada314f5717005649c1cc1 -->
# 07 · Serialization and deserialization

One-sentence intuition: the client and the server speak different "dialects" (JS objects vs Rust structs), and only bits can travel over the network — serialization is the two sides agreeing on a **common intermediate format**: "pack" before sending, "unpack" after receiving.

## What problem this lesson solves

The frontend (usually JavaScript) and the backend (possibly Go / Rust / Python / Node) have **completely different data types**: one side is dynamic, the other strictly compiled. Yet the two must exchange business data over HTTP / gRPC / WebSocket.

The core questions:

1. How does an in-memory structure on machine A become a byte stream that can travel over the network?
2. How does machine B turn the byte stream back into a data structure its language understands, run business logic on it, and send a reply?
3. Why is a "common standard" needed, instead of each side sending arbitrary binary?

This lesson's answer: **serialization** = your language's data → the common format; **deserialization** = the common format → your language's data. The whole round trip together is what lets the client and the server "understand each other".

> Course note: the backend field has a huge number of technologies (protocols, databases, and serialization formats each come in piles). The learning strategy is to master the **one path industry uses most** first (HTTP + REST + JSON + something like PostgreSQL), then expand as needed.

## Core concepts in detail

### 1. Client–server and the transport channel

The typical model:

- **Client (frontend)**: a JS app in the browser, such as React / Vue / Angular.
- **Server (backend)**: a process on your machine or in the cloud (AWS / GCP / Azure).
- **Communication**: HTTP (traditional REST), gRPC, WebSocket, and so on. The main line of this series is **HTTP / REST**.

An HTTP request is roughly: method + URL, headers, and an (optional) body. Responses work the same way. This lesson focuses on **how the two sides "understand" the data in the body**.

### 2. Why a common standard is needed (language-independent)

Suppose JS sends `{ name: "..." }` and the Rust server needs to turn what it receives into a `struct`. Without an agreement:

- JS's number / string / object cannot map directly onto Rust's `i64` / `String` / `struct`;
- the network understands only bits, not "objects".

The solution (thought experiment → industrial practice):

1. Both sides **agree in advance** on a set of format rules (a standard).
2. Sender: your language's data → **serialize** into that format → onto the network.
3. Receiver: get that format from the network → **deserialize** into your language's types → run the business logic.
4. When replying, do the whole thing in reverse.

So: **serialization/deserialization = converting back and forth, at transmission (or storage) time, between a domain/language-specific representation and the common standard**, with the goal of being **understandable across languages and environments**.

### 3. The OSI mental model (which layer should a backend engineer care about)

OSI has multiple layers (application layer ↔ … ↔ physical layer). Data becomes frames, IP packets, and eventually 0/1 and electrical/optical signals.

**A backend engineer's mental model:**

- You are responsible for the **common format** at the **application layer** (JSON, for example).
- How the middle layers unpack things and turn them into bits is **not your day-to-day responsibility**.
- On the server side the bits are finally restored to the same application-layer format; you only read/write JSON (or whichever other format was chosen).

### 4. The serialization format families: text vs binary

| Category | Common formats | Characteristics |
|------|----------|------|
| **Text-based** | JSON, XML, YAML | Human-readable; debugging-friendly; relatively large in size |
| **Binary** | Protobuf, Avro, MessagePack, etc. | More compact, faster to parse; needs a schema / code generation; not directly human-readable |

The HTTP REST main path of this series picks **JSON** (the course estimates it covers roughly 80% of everyday cases). The other formats are just as common in configuration, logs, service-to-service RPC, and similar settings.

### 5. JSON in detail (this lesson's main format)

**JSON = JavaScript Object Notation**. It looks like a JS object but is **not limited to JS**: config files, REST bodies, and structured logs all use it heavily.

**Basic rules (must memorize):**

- An object is wrapped in `{ }`; an array in `[ ]`.
- **Keys must be double-quoted strings**; numbers/booleans cannot be keys.
- Values can be: strings, numbers, booleans, `null`, arrays, **nested objects**.
- Nested objects follow the same rules: double-quoted keys plus the value types above.

An example for intuition:

```json
{
  "id": 1,
  "title": "Book",
  "author": "Alice",
  "address": {
    "country": "India",
    "phone": 3456
  }
}
```

**Pros:** human-readable, a huge ecosystem, naturally close to the frontend.  
**Cost:** size and parsing cost are higher than binary formats; type expressiveness is limited (see the pitfalls below).

### 6. JSON / XML vs Protobuf (selection intuition)

| Dimension | JSON | XML | Protobuf |
|------|------|-----|----------|
| Readability | High | Medium (verbose) | Low (binary) |
| Size/speed | Average | Usually larger | Usually better |
| Schema | Optional (JSON Schema) | XSD and others | **Mandatory `.proto`** |
| Typical use | Public REST, frontend–backend | Legacy enterprise integration, some SOAP | Internal microservices, gRPC |
| Interop | Libraries in almost every language | Broad but "enterprise"-flavored | Needs generated code; still strong across languages |

**Interoperability essentials:**

- "Being able to interoperate" ≠ "sending whatever you like". Both sides must agree on the **same schema / same field semantics**.
- JSON relies on agreed field names and types; Protobuf on the `.proto` file and field numbers; XML on tags and namespaces.
- Switching formats usually means changing several things at once: client libraries, server encoding/decoding, documentation, and the versioning policy.

**Rough selection guidance:**

- Public REST APIs and browser clients → **JSON** is the default first choice.
- High-QPS internal RPC and strongly contracted evolution → seriously evaluate **Protobuf + gRPC**.
- Integrating with old systems that only accept XML → keep an XML adapter layer; JSON/Proto can still be used internally.

### 7. Nested structures

JSON (and most formats) allow nesting to arbitrary depth: an order contains a user, the user contains an address, the address contains coordinates…

The rules:

- Nested levels still follow the same type rules.
- When deserializing, the target language's types must **map one-to-one** onto the nesting (nested Go structs, nested TS interfaces, and so on).
- Too-deep nesting adds parsing cost and cognitive load; API designs often "flatten" it or split resources (see resource-orientation in lesson 11).

### 8. `null`, dates, and time zones (very easy to trip over)

Serialization formats often **have no** "date type" — JSON only has string / number / bool / null / object / array.

| Problem | Explanation | Practical advice |
|------|------|----------|
| **`null` vs missing field** | `{"a": null}` and `{}` mean different things; some languages map it to `Optional`, others error outright | Document it clearly; have the validation layer spell out "required / nullable / omittable" |
| **Dates** | Usually stored as ISO-8601 strings, such as `"2025-11-05T01:11:00Z"` | **Agree on one string convention**; forbid every client inventing its own |
| **Time zones** | `"2025-11-05"` has no time zone; mixing local time with UTC causes "off by one day" | Prefer **UTC** for storage and transport; convert to the user's time zone in the display layer |
| **Number precision** | JS `Number` is IEEE double precision; large integers can lose precision | Use **strings** or a dedicated decimal convention for big IDs / money |
| **Booleans** | Some clients send the string `"true"` | Reject at the validation layer; or define an explicit conversion rule (see lesson 9) |

Protobuf and the like have more explicit scalar types plus `google.protobuf.Timestamp`, but you still need to agree on time-zone semantics at the business layer.

### 9. Schema validation

"Parses as JSON" ≠ "is the data the business wants".

Recommended layering:

1. **Syntax layer**: is it valid JSON / valid XML / valid Protobuf binary.
2. **Schema layer**: do the fields exist, do the types match, are enum values legal, does the nesting follow the agreement (JSON Schema, OpenAPI, `.proto`, XSD).
3. **Business semantics layer**: a birth date cannot be in the future, an age cannot be 365 (see lesson 9).

**Principle: after deserialization succeeds and before business logic, run schema / validation.** Validation failure returns **400 Bad Request** — do not drag it down to the database layer and blow up as a **500**.

### 10. Security: validation before (and right after) deserialization

Deserialization is an attack surface:

- **Oversized payloads**: deliberately sending huge JSON → CPU/memory maxed out → limit size, use timeouts.
- **Deep nesting / giant arrays**: parser recursion or allocation explodes → limit depth and element counts.
- **Type confusion**: an array where you asked for an object; or unexpected fields (if the framework "auto-binds to objects" they may overwrite sensitive properties — depends on the language/framework; configure an allowlist or use explicit DTOs).
- **Untrusted data**: always assume the body/query/headers **come from an untrusted client**; validate before storing, before building SQL, and before executing anything as a command.
- **Do not treat deserialization results as a trusted identity**: take user IDs, roles, and the like from the authentication context instead of blindly trusting client JSON (see lessons 8 and 10).

The mantra: **validate first, trust later; rate-limit and size-limit before parsing; after parsing, still run schema + semantic validation.**

### 11. A real request flow (the course demo, for intuition)

Take `POST /api/books` as an example:

1. The client sends JSON: `{ "id", "title", "author" }`.
2. It passes through the network layers, and the server's application layer gets the JSON again.
3. The server deserializes → writes into a business structure → maybe appends it to a list.
4. The response is serialized back into JSON (for example `{ "books": [ {...}, ... ] }`).
5. The client deserializes and renders the UI.

That whole round trip is what serialization and deserialization look like in a real system — few concepts, but **everywhere**.

## Backend rules and best practices (checklist)

- [ ] The team agrees: **JSON by default for external APIs**; whether internal RPC uses Protobuf is a separate decision written into the spec.
- [ ] Documentation (or OpenAPI) states each field's type, nullability, date format, and time zone.
- [ ] Content-Type matches the actual body (for example `application/json`).
- [ ] Deserialization failure → **400**, with an actionable error message (no stack-trace leakage).
- [ ] Limit body size, JSON depth, and array length.
- [ ] Keep nested DTOs separate from domain models; do not expose ORM entities directly to clients.
- [ ] Big integers / money / high precision: avoid round-tripping bare JS numbers.
- [ ] Structured data in logs can be JSON too, but **redact** (passwords, tokens, PII).
- [ ] Make field changes **backward compatible** (adding optional fields is easy; deleting or changing them is hard) — binary schemas especially need a versioning policy.

## Common pitfalls and anti-patterns

| Anti-pattern | Why it is bad | Better practice |
|--------|--------|----------|
| Assuming "if the frontend validated it, it is safe" | Postman / scripts can bypass the frontend | The server must validate (lesson 9) |
| Dates as local strings with no convention | Chaos across time zones | UTC + ISO-8601 |
| Mixing `null`, missing, and empty string | Downstream NPEs / dirty data | The schema defines the three states explicitly |
| Blindly trusting auto-binding | Mass assignment, unexpected fields written | Explicit DTOs + allowlist |
| Returning the whole table in one list | Serialization crushes CPU/bandwidth | Pagination (lesson 11) |
| Switching public APIs straight to Protobuf | Heavy friction with browsers and the ecosystem | JSON outside; Proto is fine inside |

## Relation to the previous and next lessons

- **Before: HTTP / routing** — how a request reaches the server; this lesson explains what the body "looks like and how it is understood".
- **After: validation and transformation (lesson 9)** — right after deserialization, run syntactic/type/semantic validation and normalization.
- **After: handler layering (lesson 10)** — the Handler binds JSON → local types; this can be pushed down into middleware.
- **After: REST design (lesson 11)** — a resource's representation is exactly what serialization produces; field naming must be consistent (camelCase, for example).

## References and sources

- Source subtitles: `待整理的后端开发课程/7.serializationdeserialization.md` (serialization/deserialization, the OSI mental model, text vs binary, JSON rules and demo)
- Related extensions: lesson 9 validation, lesson 10 binding and middleware, lesson 11 resource representations and consistent responses
