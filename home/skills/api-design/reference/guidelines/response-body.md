# Response body

A meticulously designed response structure in a REST API contributes to a consistent and developer-friendly interaction. By strategically orchestrating this, the API streamlines integration processes, enhances performance, guarantees scalability for upcoming changes, and aligns with security and regulatory standards. While there isn't a one-size-fits-all rule, adhering to certain principles can help ensure consistency, clarity, and ease of use for API consumers.

## ✅ Use *object literal notation* for the root object. 

This approach makes the response more descriptive and allows for easy expansion in the future. e.g.,
```json
{
  "users": [
    {"id": 1, "name": "John", "age": 30},
    {"id": 2, "name": "Alice", "age": 25}
  ]
}
```

🔴 Do **not** use arrays as your root object.

## ✅ Use *JSON* as the default format

`application/json` is our default content type. Deviating from the data type is allowed in domains where it makes sense.

## ✅ Use a consistent response structure

Re-use the same structures and affordances where possible. A consistent API is intuitive and easy to use.

Common structures should be shared across different modules.

## ✅ Respect entity navigation when embedding data in response. 

This lends itself to a more generic resource model that is consistent across API resources and open for future extension. For example, when embedding "Organization name" in response for an API that return a "Position", the following is more apt.

**🟢 Do this:**

```json
{
    "position":{
        "title":"Java developer",
        "capacity":"300%",
        "organzation": {
            "self" : "/organization/123e4567-e89b-12d3-a456-426655440000",
            "name" : "Acme"
        }
    }
}
```

**🔴 DON'T do this:**

```json
{
    "position":{
        "title" :"Java developer",
        "capacity":"300%",
        "organizationName" : "Acme",
        "organization": "/organization/123e4567-e89b-12d3-a456-426655440000"
    }
}
```
## ✅ Include Hypermedia Links for Hierarchical or Linked Resources

When returning resources with relationships (e.g., `employment → position`, `employee → demographics`), include **hypermedia links** to enable clients to discover and navigate related data. This aligns with the HATEOAS principle and improves client flexibility without relying on hardcoded URI patterns.

Each resource should include a `self` link and may expose additional links to related entities or supported actions, such as `edit`, `terminate`, or `view`.

Use the media type `application/hal+json` if using HAL-style responses, and consider embedding commonly accessed related entities using `_embedded`.

---

### ✅ Example: `Employments` Collection for an Employee

```json
{
  "_links": {
    "self": { "href": "/employees/emp-001/employments" },
    "employee": { "href": "/employees/emp-001" }
  },
  "_embedded": {
    "employments": [
      {
        "id": "emp-123",
        "positionId": "pos-789",
        "status": "active",
        "_links": {
          "self": { "href": "/employments/emp-123" },
          "position": { "href": "/positions/pos-789" },
          "terminate": { "href": "/employments/emp-123/terminate" }
        }
      },
      {
        "id": "emp-124",
        "positionId": "pos-790",
        "status": "terminated",
        "_links": {
          "self": { "href": "/employments/emp-124" },
          "position": { "href": "/positions/pos-790" }
        }
      }
    ]
  }
}
```

## ❌ Do not return null arrays
Properties of type `array` should not return `null` if they are empty. Instead, return an *empty list* to streamline client-side code, removing the requirement for null checks. 

Developers can iterate over the array without worrying about handling null values, reducing the chance of runtime errors. An empty list indicates that the request was successful, but no items to return. It provides an unambiguous signal to the client that the resource exists but is currently empty.