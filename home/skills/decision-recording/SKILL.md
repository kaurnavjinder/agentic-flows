---
name: capture-adr
description: Guide for creating Architectural Decision Records (ADRs). Use this when asked to create, write, or capture a decision record.
---

An Architectural Decision Record (ADR) captures a single significant architecture decision that affects the structure, non-functional characteristics, dependencies, interfaces, or technology choices of software components.


## Guidelines
- Generate a markdown file that captures the ADR
- Use crisp statements and use well defined terminology for domain concepts.
- Define the terms used.
- Record alternatives considered.
- Summarize the chosen solution and why.
- Document consequences.
- 
## Template

Use **MADR version 4.0.0**. The following sections are mandatory: **Title**, **Status**, **Context**, **Decision**, and **Consequences**.

## Steps to create an ADR

1. **Name the document** using the format `YYYY-MM-DD : <Short noun phrase>`.
    - Example: `2025-01-10 : PositionManagement as independent micro-service`
    - Keep the title inside the ADR identical to the document name.
    - Order ADRs by date — the date prefix ensures correct ordering.

2. **Set the status** to one of:
    - `Request For Comment by [Date]` — when inviting opinions on a proposal
    - `Proposed` — when ready for stakeholder review
    - `Accepted` — when stakeholders have agreed; add `Supersedes [old ADR link]` if this replaces a prior decision
    - `Superseded by [new ADR link]` — when this decision has been replaced

3. **Write the Context section** — describe the situation and forces that prompted this decision. Be concise and focus only on factors that contributed to the decision.

4. **Write the Decision section** — state the chosen option and the rationale behind it clearly.

5. **Write the Consequences section** — describe the resulting context after applying the decision, including positive and negative trade-offs.

6. **Save the file** under `/docs/decisions/` in the project repository so it is accessible via Backstage.

## When to create an ADR

Create an ADR when proposing:
- A major change in domain model
- A change in technology choices
- A change in interfaces
- A major functional change that ends up changing responsibilities of a component
- A change that ends up changing dependencies
- An update to system architecture

## When NOT to create an ADR

Do not create an ADR for:
- Refactoring responsibilities of a method or class into multiple methods/classes
- Minor functional enhancements that don't change responsibilities of a component
- Updates to UI, minor database schema changes, or how a framework is consumed
- Switching between third-party utility libraries

## Handling decision changes

Never modify an accepted ADR when a decision changes. Instead:
- Create a **new ADR** that supersedes the old one
- Update the old ADR's status to `Superseded by [new ADR link]`
- An existing ADR may only be updated to add more context — never to alter the original decision



