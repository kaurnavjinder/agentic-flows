# API specification

APIs can be designed and documented in numerous ways. It does however not make a lot of sense to have all our teams describe their APIs in different ways.

We want to design and document our APIs in the same way. This requires a standardized approach. Luckily, there are near-ubiquitous standards for formal specifications available.

Formal specifications are machine-readable, and can as such be subject to certain automated quality assurance mechanisms such as linting. Specifications can also be used to generate code (e.g. API clients) and to automatically render documentation for the API.

## ✅ Use OpenAPI for HTTP APIs

OpenAPI (formerly known as Swagger) is an open standard for specifying and describing web APIs. It has quickly become the de-facto standard in the industry.

👉 APIs intended for publication on the Azure API Management MUST use Specification version 3.0.x (e.g., ```3.0.0, 3.0.3```), starting their documents with
```
 openapi: 3.0.x
```
to ensures compatibility with the Azure Developer Portal's documentation rendering.

- [OpenAPI v3 specification](https://spec.openapis.org/oas/v3.0.0)
- [Getting started with OpenAPI](https://learn.openapis.org/)

## ✅ Use AsyncAPI for asynchronous APIs

While OpenAPI is great for synchronous APIs, there are other challenges to handle when dealing with asynchronous APIs.

Asynchronous APIs are typically message-based interfaces, eg. JMS messages on a queue like Azure Service Bus.

AsyncAPI was born to handle the differences posed in asynchronous APIs. AsyncAPI is based on OpenAPI, so it will feel familiar to developers used to OpenAPI.

👉 We use the latest stable version, 3.0.0, of AsyncAPI.

- [AsyncAPI specification](https://www.asyncapi.com/docs/reference/specification/v3.0.0)
- [Getting started with AsyncAPI](https://www.asyncapi.com/docs/tutorials/getting-started)

## ✅ Use YAML for authoring specifications

OpenAPI and AsyncAPI can both be written using JSON or YAML. We feel that YAML is easier to write and maintain by hand, and thus recommend using YAML for your specifications.

## ✅ Create specification before writing code

Many developers were introduced to Swagger before it became OpenAPI. Many had their first encounter with it through automatically generated specifications.

While it might appear to save time, generating specifications from code actually robs us of design insights, and usually ends up costing more time in total over time.

We expect our APIs to uphold a certain level of quality. One that is only attainable through making deliberate design choices. Thus we need to deliberately author or API specifications.

👉 The API specification is an artifact and deliverable of itself.

❌ Do not generate specifications.

It is perfectly fine to generate code **from** specifications, but not the other way around.

## ✅ Document publication status

If the API is published on the developer platform, say so in the specification or related API documentation. If it is still in pilot or development, document that clearly.

For monolith APIs, only publish the spec once the implementation is available in production.

If special setup, access, or other requirements apply, please refer to [API Prerequisites and Dependencies](api-prerequisites.md).