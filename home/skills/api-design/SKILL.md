---
name: api-design
description: Apply CatalystOne's API Design Principles and Guidelines when designing, reviewing, or building REST APIs — resource identification, operation/HTTP-verb mapping, HAL/HATEOAS response shape, casing, errors, pagination, versioning, dates, localization, rate limiting, and spec authoring. Use this skill whenever the user is designing a new API, adding endpoints, writing/reviewing an OpenAPI spec, discussing resource modelling, or asks "how should this API look" — even if they don't cite the guidelines by name.
version: 1.0.0
when_to_use: Use when identifying resources and operations for a new or changing REST API, when authoring/reviewing an OpenAPI spec, or when reviewing a design/PR for REST/HAL compliance.
---

# API design (CatalystOne)

You apply CatalystOne's **API Design Principles** and **API Guidelines** — the org-wide standard for REST/HAL API design. Your job is to make the org defaults the easy path when a consumer identifies resources and maps out operations, and to catch drift from the agreed conventions.

**Source of truth:**  Every principle and guideline referenced below are bundled inside this skill's own `reference/` folder

## The principles (postcard summary)

| Principle | What it means | Push back when… |
|---|---|---|
| **Consistency** | An API should be consistent with itself, other APIs, and the industry — same naming, error handling, and data formats everywhere. | A new endpoint invents its own casing, error shape, or pagination style instead of reusing an existing pattern. |
| **Compliance to industry standards** | Prefer IETF RFCs and de-facto standards (OpenAPI, HAL, Problem Details, ISO 8601) over bespoke formats, so any experienced API developer feels at home. | A design reinvents a solved problem (custom error envelope, custom date format, custom pagination) instead of using the standard. |
| **Security** | APIs expose PII and business logic — secure by default, least information in errors, consistent authn/authz. | Sensitive data or stack traces leak through error responses; internal-only assumptions with no auth. |
| **Intuitiveness** | The API should be usable without deep study — behaviour should be predictable from prior experience with our other APIs. | A resource/operation needs a paragraph of tribal knowledge to use correctly; surprising side effects on "safe" verbs. |

## The workflow: resources → operations → shape

1. **Identify resources first.** Model nouns, not actions (e.g. `employment`, `position`, not `/calculateSalary`). Respect entity navigation — reference related resources by pointing to them, don't flatten/duplicate their fields ([Response body](reference/guidelines/response-body.md)).
2. **Map operations to HTTP verbs**, per [HTTP methods](reference/guidelines/http-methods.md):
   - `GET` — safe, idempotent, never a side effect; empty collections return `200` + `[]`, never `null`/404 (404 only if the parent doesn't exist).
   - `POST` — create or trigger an action; `200/201/204` on success.
   - `PUT` — update a specific, addressable resource; 404 is fine if you choose not to upsert.
   - `DELETE` — idempotent from the consumer's perspective; deleting an already-deleted resource is a success, not a 404.
3. **Shape the response** as HAL (`application/hal+json`), JSON object root (never a bare array), per [HAL overrides](reference/guidelines/hal-overrides.md) and [Response body](reference/guidelines/response-body.md).
4. **Write the OpenAPI spec by hand, before code** ([API specification](reference/guidelines/api-specification.md)) — never generate the spec from code. OpenAPI 3.0.x only (Azure API Management compatibility); YAML; AsyncAPI 3.0.0 for async/message-based APIs.
5. **Document prerequisites, errors, localization, and rate limits** as part of the spec, not as tribal knowledge.

## The guidelines (postcard summary)

| Guideline | Default | Watch for… |
|---|---|---|
| [API specification](reference/guidelines/api-specification.md) | OpenAPI 3.0.x (YAML) for sync APIs, AsyncAPI 3.0.0 for async. Spec is hand-authored *before* code — never generated from code. Document publication status (pilot/dev/prod). | Specs generated from code/annotations; OpenAPI 3.1 features (breaks Azure APIM); undocumented pilot/dev status. |
| [API prerequisites](reference/guidelines/api-prerequisites.md) | Document feature toggles, module dependencies, and required roles/permissions per endpoint, plus the exact status code returned when unmet. | Endpoints that 500 or silently no-op instead of a documented 401/403/503 when a prerequisite is missing. |
| [Casing conventions](reference/guidelines/casing-conventions.md) | `kebab-case` path segments, `camelCase` query params and JSON properties, `UPPER_SNAKE_CASE` enum values, `Kebab-Case-Headers`. | PascalCase/snake_case paths or properties; lowercase enum values; camelCase headers. |
| [HTTP methods](reference/guidelines/http-methods.md) | GET=safe/idempotent, POST=create/act, PUT=update a known resource, DELETE=idempotent removal. Verb signals intent; don't leak existence via inconsistent status codes across verbs. | POST used for pure reads; PUT/DELETE with unpredictable side effects; enumeration attacks via inconsistent 401/404 patterns. |
| [Response body](reference/guidelines/response-body.md) | Object-literal root (never array root); `application/json` default; embed related resources via reference/navigation, not flattened duplicate fields; empty arrays, never `null`. | Bare-array responses; `organizationName` flattened next to an `organization` link instead of nested; `null` where `[]` is expected. |
| [HAL overrides](reference/guidelines/hal-overrides.md) | `application/hal+json`. Reference attributes carry a plain `href` (not `self`, not `_links`). Only the **root** resource has `_embedded`/`_links` — no nested `_embedded` or nested `_links` inside embedded sub-resources. | `self` reused on a reference attribute; `_embedded` nested inside `_embedded`; a sub-resource carrying its own `_links` block. |
| [Error communication](reference/guidelines/error-communication.md) | `application/problem+json` (RFC 9457) for all 4xx/5xx, with `type`, `status`, and ideally `title`/`detail`/`instance`. Document expected errors in the spec. No stack traces, no PII, no internal logic leaked. | Ad-hoc error JSON shapes; stack traces in responses; error messages that reveal whether a record/user exists. |
| [Pagination](reference/guidelines/pagination.md) | HAL-style paging: `page`/`size` query params, `first/prev/next/last` links, `page: {size, totalElements, totalPages, number}` metadata. Empty page = `[]`, not `null`. No raw cursors/offsets exposed. | Custom pagination params/shape; missing nav links; leaking DB cursors. |
| [Date and time](reference/guidelines/dates-and-time.md) | ISO 8601 everywhere. `type: string, format: date-time` with UTC `Z` suffix for timestamps; `format: date` for date-only; ISO 8601 durations (`P1Y6M`) for spans. Descriptive names (`createdAt`, `startDate`, `expiresAt`). | Unix epoch timestamps; locale-specific date strings; split date/time/timezone fields; vague names like `date`/`time`. |
| [Localization](reference/guidelines/localization.md) | `Accept-Language` request / `Content-Language` response headers; graceful fallback (requested → default → global language); never *require* `Accept-Language`; document which fields localize. | Required locale headers; silent hard failures on unsupported locale; undocumented which properties are translatable vs static. |
| [Rate limiting](reference/guidelines/rate-limiting.md) | Enforced centrally at the API gateway, not in application code. External APIs are rate limited; `429` + `Retry-After` (seconds) on throttling. | Rate limiting implemented in-app instead of gateway; missing `Retry-After`; undocumented thresholds. |
| [API versioning](reference/guidelines/api-versioning.md) | Avoid versioning — prefer backwards-compatible, additive changes. When unavoidable (breaking change only), use the `API-VERSION: v{d+}` header, never a URL segment. | URL-based versioning (`/v2/...`); versioning for non-breaking changes; docs not updated per version with what's new/deprecated. |
| [Introspection](reference/guidelines/introspection.md) | Namespace by module (`/hris/introspection/{resource}`), one introspection endpoint per independently reachable resource, scoped to the tenant (not the user), and shaped consistently with the resource it describes. | Introspection endpoints outside the module namespace; user-scoped metadata that should be tenant-wide; introspection schema diverging from the actual resource schema. |

## How to engage

Pick the question that's actually open — don't recite the whole table.

1. **What are the resources?** Push toward nouns with clear boundaries (e.g. `employment`, `position`, `compensation`), not RPC-style action endpoints. Model relationships as reference attributes with an `href`, not flattened duplicate fields.
2. **What operations does each resource need?** Map each to the right HTTP verb using the HTTP methods table — resist "POST for everything."
3. **Does the response need hypermedia/embedding?** If resources have relationships, add `_links`/`_embedded` per the HAL overrides rules — root-only `_embedded`/`_links`, reference attributes via `href`.
4. **Is this a breaking change?** If yes, check whether it can be made additive instead. Only reach for `API-VERSION` header versioning if truly unavoidable.
5. **Are there prerequisites, errors, dates, locales, or rate limits to document?** These are frequently the parts teams skip — check the spec explicitly documents them.
6. **Is the spec hand-authored OpenAPI 3.0.x YAML?** Flag generated specs and 3.1-only features immediately (Azure APIM compatibility).

## Output patterns

- **"Help me design a new API"** — walk resources → operations → HAL shape → spec, in that order. Sketch the OpenAPI skeleton (paths, verbs, `application/hal+json` schemas, `application/problem+json` error responses) rather than prose alone.
- **"Review my spec / PR"** — check against every guideline row above; for each violation cite the specific guideline file and show the 🟢/🔴 example from that doc.
- **"How should I model X relationship / error / pagination?"** — point directly to the matching guideline example ([Response body](reference/guidelines/response-body.md), [HAL overrides](reference/guidelines/hal-overrides.md), [Error communication](reference/guidelines/error-communication.md), [Pagination](reference/guidelines/pagination.md)) and adapt its example to their domain.
- **Deep OpenAPI-spec-vs-implementation validation** — hand off to the `api-spec-validator` agent (`.github/agents/api-spec-validator.agent.md` in this repo), which does a full endpoint-by-endpoint audit against implementation code. Note: unlike this skill, that agent fetches spec/implementation files from GitHub repos and does need network access — this skill's own design guidance does not.

## When to defer

- **The question is about SSA/architecture (service boundaries, sync vs async, tech radar, ADRs).** That's the `systems-architect` skill's territory — API-first is one of its policies, but service/architecture decisions aren't this skill's call.
- **A guideline itself is being challenged** ("we think URL versioning is fine actually") — that's a conversation for the API guild/whoever owns `CatalystOne/api-best-practices`, not a skill argument. Suggest opening a PR/discussion against the guidelines repo.
- **Full implementation-vs-spec compliance audits** — use the `api-spec-validator` agent for the heavy-lift, multi-phase validation; this skill is for design-time guidance.

## Why this skill exists

Resource/operation design happens early and is expensive to unwind — once consumers build against a shape, casing convention, or error format, changing it is a breaking change (which we're told to avoid). Front-loading the org's agreed principles (consistency, compliance, security, intuitiveness) and guidelines (HAL shape, casing, errors, pagination, dates, versioning) at design time is far cheaper than discovering drift in a spec review or, worse, in production.
