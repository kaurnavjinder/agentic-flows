# Error Communication

Clear and structured error communication helps create a better developer experience and a more robust integration surface. It allows API clients to reliably interpret issues and respond appropriately — while supporting consistency across teams.

Having a unified structure for conveying errors caters for uniform handling from the consumer's perspective, but also allows the producer to convey errors in the same way without having to reinvent the wheel.

A well-designed error structure:

* Promotes consistent behavior across APIs
* Simplifies debugging and troubleshooting
* Helps avoid security pitfalls
* Enables automation and smarter error handling in clients

---

## ✅ Use Correct HTTP Status Codes

Use [standard HTTP status codes](https://datatracker.ietf.org/doc/html/rfc7231#section-6) to reflect the outcome of an API request. At CatalystOne, we typically classify errors as:

* [**Client errors (4xx)**](https://datatracker.ietf.org/doc/html/rfc7231#section-6.5) – The client sent something invalid (e.g. malformed input, violated a business rule). These should be fixed on the client side.

* [**Server errors (5xx)**](https://datatracker.ietf.org/doc/html/rfc7231#section-6.6) – The server encountered an issue while processing a valid request. These are typically temporary and retryable.

Using the correct status code helps clients interpret and handle responses predictably.

---

## ✅ Express Error According to Problem Details

[RFC9457 Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457) 
(previously [RFC7807](https://datatracker.ietf.org/doc/html/rfc7807)) defines a "problem detail" structure known as `application/problem+json` for expressing erroneous situations — both 4xx and 5xx.

This approach helps make error payloads self-explanatory and easier to handle across different client implementations.

---

### Suggested Fields for Problem Responses

The following fields are part of the Problem Details format and should be used to communicate failure context clearly:

| Field       | Recommended?            | Purpose                                                                                                                                             |
|-------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`      | ✅ Required              | A URI identifying the problem type (should be documented or dereferenceable)                                                                        |
| `status`    | ✅ Required              | The HTTP status code — repeated in the body for completeness                                                                                        |
| `title`     | 🔶 Strongly Recommended | Short, static summary of the error                                                                                                                  |
| `detail`    | 🔶 Strongly Recommended | Context-specific human-readable explanation                                                                                                         |
| `instance`  | 🔶 Strongly Recommended | A URI identifying specific occurrence of the problem, and not the type of problem. (For example: `OperationId` attribute from Azure app insights)   |

> While RFC9457 makes `title`, `detail`, and `status` optional, including them improves clarity and aids debugging — and is expected across our APIs whenever feasible.

> Having `instance` helps with tracing and debugging specific error occurrences. The client can send us an `instance`, and we can jump straight to the matching request/trace in App Insights.

> 🧭 **Guidance**: Use the `application/problem+json` structure for all 4xx and 5xx responses. This improves consistency, supports better tooling, and makes it easier for clients to automate error handling.

---

### ✨ Custom Error Types (Extensions)

You may define **custom problem types** by extending the standard Problem Details object. This is particularly useful when your API needs to provide domain-specific information, such as validation failures, error codes, or correlation IDs.

When extending the payload:

* Use a stable and documented `type` URI
* Do not override the semantics of standard fields (`title`, `detail`, etc.)
* Add custom properties at the top level and name them clearly (e.g., `validationErrors`, `trackingId`)

#### Example: Custom Validation Error

```json
{
  "type": "https://example.com/probs/validation-error",
  "title": "Validation failed.",
  "detail": "One or more fields failed validation.",
  "status": 400,
  "validationErrors": [
    { "field": "startDate", "message": "Start date must be before end date." },
    { "field": "employeeId", "message": "Employee ID is required." }
  ],
  "trackingId": "abcd-1234"
}
```

---

### ✅ Example (Preferred)

```json
{
  "type": "https://example.com/probs/out-of-credit",
  "title": "You do not have enough credit.",
  "detail": "Your current balance is 30, but that costs 50.",
  "status": 403,
  "instance": "urn:request-id:550e8400-e29b-41d4-a716-446655440000"
}
```

### ✅ Minimal Example (Only if context is obvious)

```json
{
  "type": "https://example.com/probs/out-of-credit",
  "status": 403
}
```

> ⚠️ Use minimal responses only when the `type` is well-known and additional context is unnecessary. Prefer clarity when in doubt.

---
## ✅ Document Errors Properly
Errors that are expected to occur should be documented in your [API specification](api-specification.md).

Ensure that documentation is precice, succinct and exhaustive. Any custom problem types, like extensions to Problem Details, are to be documented.

Help consumers know what to expect by documenting:

* Common and expected error types
* The associated `type` URIs and status codes
* Example payloads (especially for custom errors)

This documentation supports clarity, tooling, and testing.

---

## ✅ Think About Security When Returning Errors

Be careful not to reveal sensitive internal logic or behavior through error messages. Consider how a malicious user might interpret or probe your responses.

For example:

* Avoid leaking whether a user exists during login attempts (e.g. don’t distinguish 404 vs 400 too clearly)
* Avoid revealing validation rules that could be gamed
* Keep internal error structures and messages private

---

## ❌ Avoid Leaking Sensitive Data

Don’t include personally identifiable information (PII), credentials, or system internals in error messages. These may be logged and retained long-term — creating risks under GDPR and internal compliance.

---

## ❌ Do not Expose Stack Traces
Have you ever received a stack dump when expecting a proper JSON response from an API? Sudden stack traces are impossible for an API client to handle, but they also do not provide a good developer experience.

From a security perspective, exposing your stack might also provide a malicious user with valuable insights into how your service is built. This can potentially be leveraged to identify vulnerabilities that can be used as an attack vector.

Stack traces in error responses:

* Aren’t helpful for clients
* May reveal internal logic or library usage
* Increase the attack surface for potential misuse

Instead, always return structured, purpose-built error messages using `application/problem+json`.
