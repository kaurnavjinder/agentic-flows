# API Prerequisites and Dependencies

Some APIs cannot function without specific features being enabled, modules being installed, or specific configurations being in place. Failing to clearly document these prerequisites creates a poor developer experience: consumers spend time troubleshooting "why doesn't this work?" when the answer is simply "because you don't have module X."

Clear documentation of prerequisites is essential for helping consumers understand what they need before consuming your API.

---

## Prerequisite Types

Prerequisites are **requirements that must be met before an API or endpoint can be used successfully**. In practice, they are usually one of these:

- Feature toggle
- Module/service
- Permission or role

---

## How to Document Prerequisites

### Keep It Short and Clear

Document prerequisites in the endpoint description or a short "Prerequisites" section:

```markdown
POST /payroll/calculate-taxes

Calculate tax withholdings for an employee.

### Prerequisites
- Payroll Service module must be available
- Feature toggle 'advanced-tax-calc' must be enabled
- Caller must have 'payroll-admin' role

### Behavior if Prerequisites Not Met
- Module not enabled: Returns 503 Service Unavailable
- Feature not enabled: Returns 403 Forbidden
- Missing role: Returns 401 Unauthorized
```

### Use the Same Pattern

Use the same pattern for feature toggles, module dependencies, and permissions:

- name the prerequisite
- state what is required
- state the result if it is missing

Keep the wording short. A single line is enough when the impact is obvious.
