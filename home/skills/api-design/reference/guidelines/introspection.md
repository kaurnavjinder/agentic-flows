# Introspection API guidelines

Introspection APIs let clients discover the metadata for a resource before requesting actual data, in scenarios when the resource definition varies across tenants. An example of a resource that requires introspection API is the one that supports custom data.

## ✅ Define an introspection context per module

**🟢 Do this** — namespace every introspection endpoint by module `/hris/introspection/{resource}`.

```
GET /hris/introspection/employment
GET /hris/introspection/employment/compensation
GET /hris/introspection/employee
GET /hris/introspection/employee/demographics
```

**🔴 DON'T do this** —

```
GET /employments/introspection
GET /employments/compensation/introspection
GET /introspection?resource=employment&sub-resource=compensation
```
## ✅ Define an introspection API per independently reachable resource

**🟢 Do this** —
```
GET /hris/introspection/employment
GET /hris/introspection/employment/compensation
GET /hris/introspection/employee
GET /hris/introspection/employee/demographics
```

## ✅ Scope introspection to the tenant, not the user

**🟢 Do this** — return the same field metadata for every caller within a tenant, regardless of the logged-in user. The only thing that may vary per request is localization, via `Accept-Language`.

```
GET /introspection/employment/compensation        → tenant-wide field definitions (same for every user)
```

## ✅ Keep introspection API response consistent with that resource

**🟢 Do this** — use consistent json keys and schema structure as that of the resource, so clients can map one directly to the other.

```json
{
  "employee":{
    "status": { "name": "EmploymentStatus", "dataType": "Option" },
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
for Employee resource with response :
```json
{
  "employee":{
    "status": "ACTIVE",
    "_embedded": {
      "compensation": {
        "basicSalary": { "amount": "50000", "currency": "NOK", "typeOfPay":"MONTHLY" },
        "customData": {
          "cfAllowance": { "amount": "10000", "currency": "NOK", "typeOfPay":"MONTHLY" }
        }
      }
    }
  }
}
```