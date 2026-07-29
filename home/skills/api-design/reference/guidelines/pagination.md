# Pagination

When dealing with large datasets, pagination helps manage the amount of data transferred in each request. Proper pagination improves API performance, reduces network load, and provides a better experience for API consumers.

> **Note:** Throughout this document, `items` and `item` are used as generic placeholders for illustration purposes. When building your own API, remember to follow the [consistency](../01-principles/consistency.md) and [intuitiveness](../01-principles/intuitiveness.md) principles — give your resources clear, descriptive, and meaningful names that reflect your domain.
> 
## ✅ Use HAL specification for pagination

[HAL (Hypertext Application Language)](https://datatracker.ietf.org/doc/html/draft-kelly-json-hal) is a simple format that gives a consistent and easy way to hyperlink between resources in your API. Using HAL for pagination provides a standardized way to handle paginated responses.

A HAL-compliant paginated response should look like this:

```json
{
    "_links": {
        "first": { "href": "/api/items?page=1&size=10" },
        "prev": { "href": "/api/items?page=1&size=10" },
        "next": { "href": "/api/items?page=3&size=10" },
        "last": { "href": "/api/items?page=5&size=10" }
    },
    "items": [
      // ... items
    ],
    "page": {
        "size": 10,
        "totalElements": 42,
        "totalPages": 5,
        "number": 2
    }
}
```

## ✅ Include standard pagination parameters

Use these standard query parameters for pagination:

- `page`: The page number (1-based indexing)
- `size`: The number of items per page

Example:
```
GET /api/items?page=2&size=10
```

## ✅ Include pagination metadata

Always include pagination metadata in the response to help clients navigate through the data:

- `totalElements`: Total number of items across all pages
- `totalPages`: Total number of pages
- `size`: Number of items per page
- `number`: Current page number

## ✅ Provide navigation links

Include the following HAL links to enable easy navigation:

- `first`: First page
- `prev`: Previous page (when available)
- `next`: Next page (when available)
- `last`: Last page

## ✅ Use reasonable defaults

- Set a default page = 1 if not specified
- Set a default page size = 0 if not specified, this means no pagination (return all items)

Example:
```json
{
    "items": [
        // ... items
    ],
    "page": {
        "size": 100,
        "totalElements": 100,
        "totalPages": 1,
        "number": 1
    }
}
```

## ❌ Don't return null for empty pages

When a page has no items, return an empty array rather than null:

```json
{
    "items": [],
    "page": {
        "size": 0,
        "totalElements": 0,
        "totalPages": 0,
        "number": 1
    }
}
```

## ❌ Don't expose internal cursor values

Avoid exposing internal database cursors or offsets in your pagination links. Stick to page numbers and sizes that are meaningful to API consumers.
