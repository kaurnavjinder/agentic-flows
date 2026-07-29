# Casing Conventions

dOeS y_ouR APi lo-ok LIKE `__this__`?

One of the easiest things we can do to align our API designs and make them
feel consistent and intuitive, is to enforce shared conventions for casing and
capitalization in our URIs, paths, requests, resources etc.

This guideline helps you understand what kind of casing scheme to use in
different components. 

## ✅ Use kebeb-case for path segments

Path segments are the different segments delimited by `/` in a URI path.

These segments must use [kebab-case](https://developer.mozilla.org/en-US/docs/Glossary/Kebab_case) (also referred to as hyphenated lowercase).

Path segments are restricted to ASCII matching regex `^[a-z][a-z\-0-9]*$`. 
The first character must be a lower case letter, and subsequent characters can be a 
letter, or a dash(`-`), or a number.

**🟢 Do this:**

```
/employment-contracts/{contract-id}
```

**🔴 DON'T do this:**

```
/EmploymentContracts/
/employmentContracts/
/employment_contracts/
/EMPLOYMENT_CONTRACTS/
```

## ✅ Use camelCase for query parameters

Query parameters are the parameters that are given through a query string.

These parameters must use [camelCase](https://developer.mozilla.org/en-US/docs/Glossary/Camel_case). They shall **not** use PascalCase, ie. the first letter should never be
capitalized.

**🟢 Do this:**
```
?employeeId=xyz&filterStatus=123
```

**🔴 DON'T do this:**
```
?employee-id=xyz&filter-status=123
?EmployeeId=xyz&FilterStatus=123
?employee_id=xyz&filter_status=123
```

## ✅ Use camelCase for property names

Property names are the "fields" in your JSON structures.

They are restricted to ASCII camelCase string matching `^[a-z][a-Z0-9]*$`.
The first character must be a lower case letter, and subsequent characters can be
a letter or a number.

**🟢 Do this:**
```json
{
    "employeeNumber": "..",
    "dateOfBirth": "..",
    "manager": ".."
}
```

**🔴 DON'T do this:**
```json
{
    "employee-number": "..",
    "date_of_birth": "..",
    "Manager": ".."
}
```

## ✅ Use UPPER_SNAKE_CASE for enum values

Enumerations should be represented as `string` typed OpenAPI definitions of request
parameters or model properties. Enum values (using `enum`) need to consistently use the 
upper-snake case format, e.g. `VALUE` or `YET_ANOTHER_VALUE`. This approach allows to 
clearly distinguish values from properties or other elements.

**Exception:** This rule does not apply for case sensitive values sourced from outside API 
definition scope, e.g. for language codes from [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

**🟢 Do this:**
```yaml
  status:
    type: string
    enum:
      - ACTIVE
      - ON_LEAVE
```

**🔴 DON'T do this:**
```yaml
  status:
    type: string
    enum:
      - active
      - OnLeave
```

## ✅ Use kebab-case with uppercase separate words for HTTP headers

HTTP headers are to be declared with Uppercase-Separate-Words-With-Kebab-Case.

This convention is followed by most of the standard headers defined as in 
[RFC 2616](https://tools.ietf.org/html/rfc2616), [RFC 4229](https://tools.ietf.org/html/rfc4229) and [RFC 9110](https://tools.ietf.org/html/rfc9110).

**🟢 Do this:**
```
If-Modified-Since
Accept-Encoding
Content-ID
Language
```

**🔴 DON'T do this:**
```
ifModifiedSince
ACCEPT_ENCODING
content-id
language
```

Note that while the HTTP standard defines headers to be case-insensitive, we strongly
believe that following a consistent casing scheme allows for better readability. Exceptions
are common abbrevations like `ID`.