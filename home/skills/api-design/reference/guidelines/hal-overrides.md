# HAL API Design Guidelines

We use [HAL](https://datatracker.ietf.org/doc/html/draft-kelly-json-hal) (`application/hal+json`) as the baseline hypermedia format for our REST APIs. We deliberately deviate from a few parts of the HAL spec to keep payloads predictable, avoid redundant nesting, and make relations easier for clients to consume.

## ✅ Keep what HAL already gives us

- Every resource is represented as a JSON object with its own attributes plus reserved `_links` and (optionally) `_embedded` objects.
- `_links.self` identifies the resource being returned, when the resource is independently addressable.
- `_embedded` inlines full/partial representation of related resources to save clients a round trip.
- Media type is always `application/hal+json`.

## ✅ Support reference type attributes for clear expression of relationship

When a resource has an attribute that points to another resource (e.g. an Employment 'reportTo' another Employment), model it as a regular JSON object that carries a link to that resource as an attribute, along with any other attribute of this object that is valuable to the context of parent resource.
**🟢 Do this** :

```json
{
  "employee": {
    "status": "ACTIVE",
    "manager": {
      "name": "Andrew Garfield",
      "href": "/employments/550e8400-e29b-41d4-a716-446655440000"
    }
  }
}
```

**🔴 DON'T do this** — expose the relation only as a `_links` entry or as an embedded sub-resource, it fails to express the relationship of manager attribute with employee.
```json
{
  "employee": {
    "status": "ACTIVE",
    "_links": {
      "manager": {
        "href": "/employments/550e8400-e29b-41d4-a716-446655440000"
      }
    }
  }
}
```
OR
```json
{
  "employee": {
    "status": "ACTIVE",
    "_embedded": {
      "manager": {
        "name": "Andrew Garfield",
        "href": "https://{hostname}/mono/employments/550e8400-e29b-41d4-a716-446655440000"
      }
    }
  }
}
```

## ✅ Reserve `self` for a resource's own representation as specified by HAL, do not use for 'referecne attributes' or related resources.

A reference attribute's representation is intentionally cut down to whatever fields are relevant in the *referencing* resource's context — it is never the full related resource. So the link it carries must not be a `self` link, it's a pointer to a related resource. Reserve the `self` relation strictly for the link that resolves to a resource's own canonical representation.

**🟢 Do this:**

```json
{
  "employee": {
    "status": "ACTIVE",
    "manager": {
      "name": "Andrew Garfield",
      "href": "https://{hostname}/mono/employments/550e8400-e29b-41d4-a716-446655440000"
    }
  }
}
```

**🔴 DON'T do this** — reuse `self` for the link carried by a reference attribute.

```json
{
  "employee": {
    "status": "ACTIVE",
    "manager": {
      "name": "Andrew Garfield",
      "self": "https://{hostname}/mono/employments/550e8400-e29b-41d4-a716-446655440000"
    }
  }
}
```

## ✅ Do not use nested `_embedded` schema

Whether embedding a resource (e.g. `JobRole`) , do not nest '_embedded' inside another '_embedded'. This adds traversal complexity for consumers.

**🟢 Do this** — only the top-level (root) resource carries `_embedded`. Resources nested inside `_embedded` never carry their own `_embedded`:

```json
{
    "employee": {
      "status": "ACTIVE",
      "_embedded": {
        "jobRole": {
          "title": "Software Engineer",
          "position": {
            "href": "https://{hostname}/mono/positions/550e8400-e29b-41d4-a716-446655440000"
          }
        }
      }
    }
}
```

**🔴 DON'T do this** — nest `_embedded` inside an already-embedded resource:

```json
{
  "employee": {
    "status": "ACTIVE",
    "_embedded": {
      "jobRole": {
        "title": "Software Engineer",
        "_embedded": {
          "position": {
            "href": "https://{hostname}/mono/positions/550e8400-e29b-41d4-a716-446655440000"
          }
        }
      }
    }
  }
}
```

## ✅ Do not use nested `_links` schema

A sub-resource returned inside `_embedded` contains only its own attributes(including refernce-attributes) — no `_links` block of its own. All navigation happens through the parent resource's `_links`. Since these links are usually related, this leads to duplication of links.

**🟢 Do this:**

```json
{
  "employee": {
    "status": "ACTIVE",
    "_embedded": {
      "jobRole": {
        "title": "Software Engineer",
        "position": {
        "href": "https://{hostname}/mono/positions/550e8400-e29b-41d4-a716-446655440000"
        }
      }
    },
    "_links": {
      "self": {
        "href": "https://{hostname}/mono/employee/550e8400-e29b-41d4-a716-446655440000"
      },
      "jobRole": {
        "href": "https://{hostname}/mono/employments/550e8400-e29b-41d4-a716-446655440000/job-role"
      }
    }
  }
}
```

**🔴 DON'T do this** — repeat a `self` (or any other) link inside the embedded sub-resource:

```json
{
  "employee": {
    "status": "ACTIVE",
    "_embedded": {
      "jobRole": {
        "title": "Software Engineer",
        "position": {
          "href": "https://{hostname}/mono/positions/550e8400-e29b-41d4-a716-446655440000"
        },
        "_links": {
          "self":
            { 
              "href": "https://{hostname}/mono/employments/550e8400-e29b-41d4-a716-446655440000/job-role"
            }
        }
      }
    },
    "_links": {
      "self": {
        "href": "https://{hostname}/mono/employee/550e8400-e29b-41d4-a716-446655440000"
      }
    }
  }
}
```

## ✅ Always reach for contextual resources via the context of their parent

A piece of data can be identified as a 'resource' even if it does not have a URI to reach it in isolation, but can be reached via the context of their parent(e.g. `compensation.customData`, the group of custom fields configured for the compensation resource). However, it needs to be modelled as a resource to allow for independent reachability in future.
**🟢 Do this** — Model it as its own nested object (a "resource shape"), even though it carries no `_links` today.

```json
{
  "employee":{
    "status": "ACTIVE",
    "_embedded": {
      "compensation": {
        "basicSalary": { "name": "Basic salary", "dataType": "PeriodicPay" },
        "customData": {
          "cfAllowance": { "name": "Allowance", "dataType": "PeriodicPay" }
        }
      }
    }
  }
}

```

**🔴 DON'T do this**
```json
{
  "employee":{
    "status": "ACTIVE",
    "_embedded": {
      "compensation": {
        "basicSalary": { "name": "Basic salary", "dataType": "PeriodicPay" },
        "cfAllowance": { "name": "Allowance", "dataType": "PeriodicPay" }
      }
    }
  }
}

```