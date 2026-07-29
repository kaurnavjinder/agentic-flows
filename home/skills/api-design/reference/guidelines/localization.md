# Localization and Internationalization

When APIs are used to retrieve information to be presented for an end-user, we usually
wish this information to be rendered in the end-user's language and locale.

It is important to consider whether your API will be used for providing information
directly to end-users or not. It is equally important to determine which pieces of information 
should be localized and which should remain unchanged.

If you have localization requirements in your API, you should adhere to the following.

> 🔍 **Note:** Localization may involve just translating text (**language**) or formatting data (e.g., dates, numbers, currencies) based on the **locale**. We recomend representing dates in acordance with ISO-8601 and avoid the need for localization by separating the value and for example currency.

```json
{
  "salary":
  {
    "value":100,
    "currency":"NOK"
  }
}
```

APIs should support both use cases where applicable:
- Accept full locale identifiers (e.g., `fr-CH`) via the `Accept-Language` header.
- Use language for content translation.
- Use locale for formatting values appropriately.



## Terminology
> - **Global language**: the language set as the application global language
> - **Default language**: might be same as global language, but some features may also define defaults locally. An example may be that for a workflow template, a different language is the default. This means that what the default language is may vary from context to context inside the application.

---

## ✅ Use content negotiation

### Receive the desired locale through the [`Accept-Language`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language) HTTP header.

Example:
> Accept-Language: fr-CH

### Respond with the actual locale through the [`Content-Language`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Language) HTTP header.

The `Content-Language` header must contain a single language value representing the language of the response body.
This helps the client know whether they are receiving the requested language or a fallback.
The value is a best-effort match to the requested language; if that content is unavailable, the fallback mechanism serves the closest available translation.
Document, for each API, what "best effort" entails so consumers know what to expect when a perfect match is not available.
Remember that "best effort" applies to each individual value in the payload—you might return a mix of languages when different properties have different fallback results.

---

## ✅ Fallback to default language

Consumers should be able to request data in their preferred language. If data is available in that language, respond accordingly. If requested language is not supported or not enabled, follow this fallback mechanism, which applies to all APIs:

1. Values in the response are given in the requested language.
2. Values in the response are given in the Default language of the context that is requested. The context of an API call will depend of the API and who is calling. If for example the call is made on behalf of a user, the users preferred language can be selected.
3. Values in the response are given in the Global language.

This also means that we cannot guarantee data in an up-front defined language, but we do guarantee data in some language if there is data there.

---

## ❌ Do not *require* localization

Clients should not be required to send Accept-Language. If omitted, the server should gracefully fall back to the default language.

---

## ✅ Document Accept-Language in API specification

API operations that can be localized should express this in the OpenAPI specification:

```yaml
paths:
  /messages:
    get:
      parameters:
        - name: Accept-Language
          in: header
          required: false
          schema:
            type: string
            example: en-GB
```

## ✅ Document Content-Language in API specification

API operations that can be localized should document the Content-Language response header in the OpenAPI specification:

```yaml
paths:
  /messages:
    get:
      responses:
        '200':
          headers:
            Content-Language:
              description: Language of localized content
              schema:
                type: string
```

## ✅ Document which properties will be localized

Since some properties are not meant to be localized, for example, values used in programmatic logic, it's important to explicitly document which response fields will be localized.
This is best done in the OpenAPI schema using the description field for each property, for example:

```yaml
properties:
  message:
    type: string
    description: |
      The message shown to the user. Localized based on Accept-Language.
  errorCode:
    type: string
    description: |
      Static error code. Not localized.
```

