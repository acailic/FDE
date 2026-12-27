<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/09-校验与转换Validation.md sha256:1933350ced1ac4450bc9429b53e661e246b6534f2b5b495b46828267aac1e994 -->
# 09 · Validation and transformation

One-sentence intuition: nothing a client sends is trustworthy — before running business logic or touching the database, use **validation** to confirm "is the shape right, does it make sense", and use **transformation** to settle the data into a clean form the server can work with.

## What problem this lesson solves

API design is not just routing and business logic; it is also about **data integrity and security**. This lesson answers:

1. At which architectural layer, at which moment of the request lifecycle, does validation happen?
2. What do syntactic / semantic / type validation each cover?
3. Why can server-side validation never be skipped even when "the frontend validated it"?
4. How do transformation, normalization, and sanitization work alongside validation?
5. What about cross-field / conditional validation, how are errors aggregated, and which information must never go back to the client?

## Core concepts in detail

### 1. Layering recap: Repository → Service → Controller

Typical backend layering (consistent with lesson 10):

| Layer | Responsibility, intuitively |
|----|----------|
| **Repository** | Database connections, queries, inserts/updates/deletes; persistence details |
| **Service** | Business-logic orchestration: calls several repos, sends email, notifications, webhooks… |
| **Controller / Handler** | The HTTP boundary: status codes, response format, **input validation and transformation**; then calls the Service |

Why split Controller from Service: separating "HTTP-related" concerns (status codes, serialization shape, validation) from "pure business" makes testing and reuse easier.

A simplified path of one call:

```
Request → route match → Controller
         → (validation + transformation)
         → Service → (optional) Repository
         → data returns to the Controller → HTTP response
```

### 2. Where validation happens

**The ideal spot:** after routing has matched the corresponding Controller method and **before any significant business logic runs / the Service is called / the database is touched**.

What gets validated includes everything the client brings:

- The JSON body
- Query parameters
- Path parameters
- Relevant headers (when the business depends on them)

The approach: reusable validation middleware/utilities plus a **schema for that specific API**, checked field by field.

### 3. Why validation must happen at the entrance (a counterexample)

Suppose creating a book requires `name: string` (length 5–100). If you skip validation:

1. The client sends `name: 0` (a number).
2. The data falls all the way down to the Repository's INSERT.
3. The PostgreSQL column is `text NOT NULL` → type mismatch → the query fails.
4. If error handling is crude → the client receives **500 Internal Server Error** ("something went wrong on the server").

For the user this is a terrible experience; for you it is dressing up a **client error** as a **server failure**.

The right way: the entrance spots the mismatch → **400 Bad Request**, clearly saying which constraint was not met, and the system **never enters** an "unexpected state" that crashes it.

### 4. The three common kinds of validation

The course stresses: this taxonomy is not dogma, it is a checklist to use when designing APIs.

#### 4.1 Syntactic validation

Does the data match the **agreed structure / format**?

| Example | What is being checked |
|------|----------|
| Email | Whether it looks like `local@domain.tld` |
| Phone number | Patterns such as country code + digit count |
| Date string | Whether it matches an agreed format such as `YYYY-MM-DD` |

Demo intuition: an empty body → "email / phone / date are all required"; a badly formed email → invalid format; a phone sent as a number instead of a string → type/format error. After fixing them → 200.

#### 4.2 Semantic validation

The format is fine — does the **meaning hold up**?

| Example | Why it is rejected |
|------|----------|
| A date of birth in the future | Physiologically impossible |
| age = 365 or 430 | Outside a plausible human age range (say 1–120) |

Semantic rules come from the business and common sense, and can be adjusted as the product evolves.

#### 4.3 Type validation

Is each field the expected JSON/local type: string, number, boolean, array, object; array elements can be constrained further too (such as "must all be strings").

### 5. Relational and conditional validation

Real forms are not single-field:

1. **Field equality**: `password` and `passwordConfirmation` must match; the password may also have a minimum length (say ≥ 8).
2. **Conditional requiredness**: when `married === true`, `partner` (the spouse's name) must be provided; when `married === false`, `partner` is optional.

These are **cross-field / condition-dependent** constraints; the validation pipeline must support "look at A, then decide about B".

### 6. Transformation, normalization, and sanitization

#### 6.1 Validation vs transformation

- **Validation**: confirm the constraints are satisfied; on failure return 400.
- **Transformation**: **rewriting** the data before/after validation into the shape downstream expects.

They usually live in the same "validation and transformation pipeline", so the rules do not scatter everywhere.

#### 6.2 The classic case: query parameters are always strings

In `GET /bookmarks?page=2&limit=20`, `page`/`limit` arrive at the server **typed as strings** (the nature of HTTP query strings).

If the schema says "must be a number and 0 < page < 500" but no transformation happens → it falsely reports "expected number, got string".

**Correct:** **cast** first (`string → number`), then validate the numeric range. This is the server's responsibility, not the client "sending it wrong".

You can also transform **after** validation, settling the data into the shape the Service finds most convenient.

#### 6.3 A normalization example (the course demo)

The client writes an email with random casing, a phone without `+`, a date in some format → the server, in the pipeline:

- email → all lowercase;
- phone → add the `+`;
- date → normalize to the internal format.

Then hand it to the Service. This is **normalization**: one authoritative representation per meaning.

#### 6.4 Sanitization awareness

Data that passes validation may still contain dangerous characters (HTML/script fragments for rich text, and so on). Depending on the use:

- sanitize or encode before storing;
- encode when outputting into HTML (against XSS);
- never concatenate unsanitized strings into SQL (use parameterized queries).

Sanitization is security hygiene; it complements "format validation", it does not replace it.

### 7. Error aggregation and information redaction

#### 7.1 Error aggregation

When several fields in one request are wrong, **return all the errors at once** (an array) instead of fixing one and retrying. The benefits:

- better UX;
- with an empty body the error list itself works like a "mini document", telling you which fields the API expects (especially useful when documentation is missing).

#### 7.2 Information redaction and its boundary

| Can be fairly specific (business validation) | Must stay vague (see lesson 8, authentication) |
|------------------------|---------------------------|
| "Invalid email format", "age must be ≤ 120" | "Authentication failed" |
| "Password must be at least 8 characters", "passwords don't match" | Do not hint at whether the user exists |

Also: do **not** return stack traces, SQL, internal paths, or secrets in 400/500 responses. Give the client a **stable error code + a readable message**; details stay in server-side logs.

### 8. Frontend vs backend validation (the iron rule)

|  | Frontend validation | Backend validation |
|--|----------|----------|
| Purpose | **UX**: instant feedback, one fewer round trip | **Security and data integrity** |
| Can it be skipped | Can be weakened (worse experience) | **Cannot be skipped** |
| Attack surface | Can be bypassed (altered requests, Postman) | The last line of defense |

The server may be called by many kinds of clients: polished web forms, Insomnia/Postman, other backends, mobile apps. If the backend "trusts that the frontend already validated" → a different client either crashes it or feeds it dirty data.

**Design principle: server-side validation should be as strict and specific as possible; depend not at all on what client-side validation looks like.**

A demo of the two working together: the frontend first blocks an invalid email → no request is sent; once it passes, the request goes out → the backend validates again → 200.

### 9. How strict to be

Validation can be loose or tight, depending on the business. Checklist thinking:

- What is required?
- Types and formats?
- Length / range / enums?
- Cross-field and conditional rules?
- Defaults and transformations?
- How are errors aggregated, and what wording goes to the outside?

## Backend rules and best practices (checklist)

- [ ] All external input (body/query/path/critical headers) passes validation before entering business logic.
- [ ] Failure returns **400** (or an agreed 422), not 500.
- [ ] Query strings get cast first, then numeric constraints are validated.
- [ ] Give list-type parameters sane upper and lower bounds (guarding against `limit=1000000`).
- [ ] Return multi-field errors in one shot; authentication-related errors follow the separate vague-wording policy.
- [ ] Transformation/defaults/normalization are centralized in the pipeline; the Service receives already-clean data.
- [ ] Both ends can validate, but **the backend is the authority**.
- [ ] Sanitize for HTML/script contexts; use parameter binding for SQL.
- [ ] Keep the schema and the OpenAPI documentation in sync, reducing "guessing fields from error messages".

## Common pitfalls and anti-patterns

| Anti-pattern | Consequence | Correction |
|--------|------|------|
| Validating only in the frontend | Any client pours in dirty data / 500s | Enforce the schema on the server |
| Validation scattered across Service/Repository | Missed paths, hard to maintain | One unified pipeline at the entrance |
| Treating query params as numbers without casting | Legitimate requests rejected by mistake | Transform first, then validate |
| Reporting one error at a time | High trial-and-error cost | Error aggregation |
| Validation errors leaking internals | Aids attackers | Redaction + stable codes |
| Treating "the format is right" as "the business value is right" | Future birth dates enter the database | Add semantic validation |
| Blindly trusting nesting depth / array length | DoS | Limit size and depth |

## Relation to the previous and next lessons

- **Before: serialization (lesson 7)** — bytes become structures first; this lesson makes sure the structures are **valid and sensible**.
- **Before: authentication (lesson 8)** — the wording policy for authentication failures differs from ordinary validation; do not mix them.
- **After: handlers/middleware (lesson 10)** — validation usually sits at the Handler's entrance or in dedicated middleware; transformation can set defaults such as `sort`.
- **After: REST (lesson 11)** — a list API's page/limit/sort/filter all need validation + defaults.

## References and sources

- Source subtitles: `待整理的后端开发课程/9.validations.md` (where layering puts it, the three kinds of validation, transformation, complex conditions, frontend/backend responsibilities, the Insomnia demo)
- Expanded explicitly in this note: normalization/sanitization, error aggregation and redaction, and the connections to lessons 8/10/11
