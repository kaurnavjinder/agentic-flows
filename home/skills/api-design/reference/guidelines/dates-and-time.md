# Date and Time

Consistent representation of dates and time is crucial for APIs that operate across different time zones, locales, and systems. Clear temporal data handling prevents ambiguity, reduces integration errors, and ensures reliable data exchange.

This guideline establishes the standard approach for representing dates, times, and timestamps in our APIs.

---

## ✅ Use ISO 8601 format

All date and time values should use the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. This international standard provides unambiguous representation of temporal data and is widely supported across programming languages and platforms.

ISO 8601 ensures:

* Clear, machine-readable format
* No ambiguity between date formats (e.g., MM/DD/YYYY vs DD/MM/YYYY)
* Built-in timezone support
* Native support in JSON Schema and OpenAPI specifications

---

## ✅ Use appropriate data types in OpenAPI

When defining date and time fields in your OpenAPI specification, use the correct `type` and `format` combination:

### Date-time (timestamp with time zone)

For points in time that include both date and time with timezone information:

```yaml
type: string
format: date-time
```

**Example values:**
```json
"2026-02-20T14:30:00Z"
"2026-02-20T14:30:00+01:00"
"2026-02-20T14:30:00.123Z"
```

**🟢 Do this:**

```yaml
createdAt:
  type: string
  format: date-time
  description: Timestamp when the resource was created
  example: "2026-02-20T14:30:00Z"
```

### Date only

For calendar dates without time information:

```yaml
type: string
format: date
```

**Example values:**
```json
"2026-02-20"
"1990-12-31"
```

**🟢 Do this:**

```yaml
birthDate:
  type: string
  format: date
  description: Employee's date of birth
  example: "1990-05-15"
```

**🔴 DON'T do this:**

```yaml
# Don't use date-time for date-only fields
birthDate:
  type: string
  format: date-time  # ❌ Wrong - adds unnecessary time complexity
```

### ❌ Avoid non-standard formats

Unless there is strong business justification, avoid these patterns:

**Unix timestamps (epoch time):**

```yaml
# ❌ Avoid - not human-readable, loses timezone context
createdAt:
  type: integer
  description: Creation timestamp
  example: 1708441800
```

**Custom string formats:**

```yaml
# ❌ Avoid - ambiguous, non-standard
eventDate:
  type: string
  description: Date of the event
  example: "20/02/2026"  # DD/MM/YYYY? MM/DD/YYYY?
```

**Separate date/time components:**

```yaml
# ❌ Avoid - unnecessarily complex for clients
eventDate:
  type: string
  example: "2026-02-20"
eventTime:
  type: string
  example: "14:30:00"
eventTimezone:
  type: string
  example: "Europe/Oslo"
```

Instead, use a single `date-time` field: `"2026-02-20T14:30:00+01:00"`

**Localized string representations:**

```yaml
# ❌ Avoid - locale-specific, not machine-readable
createdAt:
  type: string
  example: "February 20th, 2026 at 2:30 PM CET"
```

> **When exceptions might apply:** Legacy system integrations, specific regulatory requirements, or when integrating with third-party systems that mandate alternative formats. In such cases, clearly document the deviation and rationale.

---

## ✅ Always use UTC for timestamps

For timestamps (date-time values), always use UTC (Coordinated Universal Time) and denote it with the `Z` suffix.

**🟢 Do this:**

```json
{
  "createdAt": "2026-02-20T14:30:00Z",
  "updatedAt": "2026-02-20T15:45:30Z"
}
```

**🔴 DON'T do this:**

```json
{
  "createdAt": "2026-02-20T14:30:00",        // ❌ Missing timezone
  "updatedAt": "20/02/2026 15:45:30",        // ❌ Non-ISO format
  "modifiedAt": "2026-02-20T15:45:30+02:00"  // ❌ Avoid non-UTC unless required
}
```

### When to use non-UTC timezones

In rare cases where timezone context is business-critical (e.g., scheduling systems, shift planning), you may include offset information:

```json
{
  "shiftStart": "2026-02-20T08:00:00+01:00",
  "shiftEnd": "2026-02-20T16:00:00+01:00"
}
```

However, consider also providing a UTC equivalent field for consistency.

---

## ✅ Be consistent with field naming

Use clear, descriptive names for temporal fields that indicate what they represent:

**🟢 Recommended naming patterns:**

* `createdAt` / `created` - When a resource was created
* `updatedAt` / `modified` - When a resource was last modified
* `deletedAt` - When a resource was soft-deleted
* `startDate` / `endDate` - Date ranges without time
* `startTime` / `endTime` - Timestamp ranges
* `effectiveDate` - When something takes effect
* `expiresAt` - When something expires

**🔴 Avoid ambiguous names:**

```json
{
  "date": "2026-02-20",           // ❌ Too vague - date of what?
  "time": "14:30:00",             // ❌ Incomplete - missing date and timezone
  "timestamp": "1708441800"       // ❌ Unix timestamp - not human-readable
}
```

---

## ✅ Handle partial dates appropriately

When dealing with partial or approximate dates (e.g., "born in May 1990" or "sometime in 2025"), consider these approaches:

### Option 1: Use separate fields

```yaml
birthYear:
  type: integer
  example: 1990
birthMonth:
  type: integer
  minimum: 1
  maximum: 12
  example: 5
birthDay:
  type: integer
  minimum: 1
  maximum: 31
  example: 15
```

### Option 2: Use ISO 8601 reduced precision

ISO 8601 supports reduced precision formats:

* Year only: `"1990"`
* Year and month: `"1990-05"`
* Full date: `"1990-05-15"`

Document clearly in your API specification which precision levels are accepted.

---

## ✅ Validate date and time inputs

Always validate date and time inputs to ensure they conform to the expected format and are semantically valid:

* Reject invalid dates (e.g., `"2026-02-30"`)
* Reject invalid times (e.g., `"25:00:00"`)
* Reject malformed ISO 8601 strings
* Check that date ranges are logical (e.g., `endDate` is after `startDate`)

Return clear error messages when validation fails, following the [Error Communication](error-communication.md) guidelines.

---

## ✅ Duration and time intervals

For representing durations or time intervals, use ISO 8601 duration format:

```yaml
contractDuration:
  type: string
  format: duration
  description: Duration of the employment contract
  example: "P1Y6M"  # 1 year and 6 months
```

**Common ISO 8601 duration examples:**

* `P1Y` - 1 year
* `P6M` - 6 months
* `P1W` - 1 week
* `P3D` - 3 days
* `PT2H30M` - 2 hours and 30 minutes
* `P1Y2M3DT4H5M6S` - 1 year, 2 months, 3 days, 4 hours, 5 minutes, 6 seconds

Alternatively, for simpler cases, consider using separate numeric fields with explicit units:

```yaml
contractDurationMonths:
  type: integer
  description: Contract duration in months
  example: 18
```

---

## 📚 References

* [ISO 8601 - Wikipedia](https://en.wikipedia.org/wiki/ISO_8601)
* [RFC 3339 - Date and Time on the Internet](https://datatracker.ietf.org/doc/html/rfc3339)
* [OpenAPI Data Types](https://swagger.io/docs/specification/data-models/data-types/)
* [JSON Schema Date/Time Format](https://json-schema.org/understanding-json-schema/reference/string#dates-and-times)
