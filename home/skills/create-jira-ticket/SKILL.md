---
name: create-jira-ticket
description: Create a well-structured JIRA ticket in the CatalystOne (CO) project with information from the known context or after enquiring with the user upon prompt, then always shows the draft for confirmation before creating. Use whenever the user says "create a JIRA ticket", "file a CO ticket", "raise a ticket", "add to the backlog", or similar — even when CatalystOne isn't named explicitly.
allowed-tools: mcp__claude_ai_Atlassian__createJiraIssue, mcp__claude_ai_Atlassian__getAccessibleAtlassianResources, mcp__claude_ai_Atlassian__getJiraIssueTypeMetaWithFields, mcp__claude_ai_Atlassian__getJiraIssue
---

# Create JIRA ticket (CatalystOne)

Creates a ticket in the **CatalystOne** JIRA project (key `CO`).

## Defaults

Apply these unless the user explicitly overrides one in their prompt. 

| Field | Default |
|---|---|
| Project | `CO` (CatalystOne) |
| Issue type | Epic (id:`10000`) | Story (id:`10001`) | Task (default) (id:`10002`) | Bug (id:`10004`) | Improvement (id:`10011`) |
| Team | `Morpho` (standard Atlassian Teams picker) | If the user asks for a different team not listed above, fetch it once via `getJiraIssueTypeMetaWithFields` (see step 4) |
| Assignee | *Unassigned* (do not set) |
| Priority | `P2 - High` (id:`3`)|
| Labels | `Hris-Refactoring` |
| Start date / Due date / Goals / Sprint / Epic Link / Story Points | *(do not set)* |


## Known field/option IDs (avoid metadata round-trips)

`createJiraIssue` has no top-level `priority` param — priority and Team both go through `additional_fields` as custom/system field objects keyed by `id`. These IDs are stable for the `CO` project and were confirmed via `getJiraIssueTypeMetaWithFields` — use them directly instead of re-fetching metadata:

```
additional_fields: {
  "priority": {"id": "<priority id>"},
  "customfield_10046": {"id": "<team option id>"}
}
```

## Workflow

### 1. Gather

The user describes the work in context. Read it carefully. If something essential is missing — *what* the work is, *why* it matters, or what *done* looks like — ask **one** focused clarifying question. Do not interrogate the user with a checklist.

If the user explicitly overrides a default (e.g. *"make it a Bug"*, *"assign to me"*, *"priority P2"*, *"different team"*), honor the override and skip the corresponding default.

### 2. Draft

Compose the ticket body with this structure (omit sections that don't apply rather than padding them):

```
## Description
<2–5 plain sentences. What is being asked and why. A teammate
should be able to read this cold and understand the request.>

## Scope
<Bullets. What is in scope. If non-trivial, what is explicitly out
of scope.>

## Conditions of satisfaction
<Checklist of observable outcomes. On creation this section MUST be
an ADF task list, not markdown "- [ ]" — see Content rules + step 4.>
[ ] <Observable outcome 1>
[ ] <Observable outcome 2>
[ ] ...

## References
<Links the developer will need: Slack threads, related tickets,
docs, screenshots. Omit this entire section if there are none.>
```

Title rules:
- Action-oriented and specific. ≤ ~80 characters.
- No `CO-XXXXX` prefix — JIRA assigns the key on creation.

Content rules (these matter — don't skip):
- Do **not** invent conditions of satisfaction the user didn't imply. If the request is vague, the CoS should reflect that honestly (e.g. "Behavior X works for case Y") rather than padded with speculative acceptance criteria.
- Do **not** add sections like Risks, Stakeholders, Timeline, Estimates, Dependencies — the user didn't ask for them.
- Capture every URL from the user's prompt under References (Slack, GitHub, Confluence, screenshots, etc.).
- **Conditions of satisfaction must not use bullet points** — markdown `- [ ]` breaks the checkboxes in the JIRA UI (the markdown→ADF converter doesn't recognise task syntax and escapes the brackets to literal `\[ \]`). Render the CoS as an ADF task list instead (see step 4). Scope/References keep their normal bullets.

### 3. Confirm — always

Show the drafted ticket back to the user before creating it. Format:

```
I'll create this ticket in CO:

**Title:** <title>
**Type:** Task    **Team:** Morpho
**Priority:** P2 - High    **Assignee:** Unassigned

<full body>

Create it?
```

Wait for explicit approval. If the user wants edits, redraft and re-confirm. Confirmation is non-negotiable — even when the user's prompt was detailed.

### 4. Create

Once approved, call the Atlassian MCP tool:

1. If you don't already have the CatalystOne `cloudId` from earlier in this session, call `mcp__claude_ai_Atlassian__getAccessibleAtlassianResources` once and pick the `catalystone.atlassian.net` resource (id `1fbf94b7-dc89-4a70-ab02-4157431c8623`, `catalystone.atlassian.net`).
2. Call `mcp__claude_ai_Atlassian__createJiraIssue` with:
   - `cloudId`: the CatalystOne cloudId
   - `projectKey`: `"CO"`
   - `issueTypeName`: `"Task"` (or the user's override, e.g. `"Bug"`)
   - `summary`: the drafted title
   - `description`: the drafted body — see the format rule below
   - `contentFormat`: `"markdown"` **unless** the body has a Conditions of satisfaction checklist, in which case use `"adf"` (a whole field can't mix formats)
   
3. **Do not** pass `assignee`, `labels`, `duedate`, sprint, epic link, story points, or any custom field for Goals / Start date. Leaving `assignee` unset yields *Unassigned*.

**CoS checkbox rendering — build the description as ADF.** Because markdown `- [ ]` breaks the checkboxes (brackets get escaped), pass an ADF `doc` object as `description` with `contentFormat: "adf"` whenever there's a CoS section. Render Description as `heading` + `paragraph` nodes, Scope/References as `bulletList`, and the CoS as a `taskList` of `taskItem` nodes — each with `state: "TODO"` and a unique `localId`. Inline `code` marks preserve the backticked identifiers. Minimal shape:

```json
{"type": "doc", "version": 1, "content": [
  {"type": "heading", "attrs": {"level": 2}, "content": [{"type": "text", "text": "Conditions of satisfaction"}]},
  {"type": "taskList", "attrs": {"localId": "cos"}, "content": [
    {"type": "taskItem", "attrs": {"localId": "cos-1", "state": "TODO"}, "content": [{"type": "text", "text": "<Observable outcome 1>"}]},
    {"type": "taskItem", "attrs": {"localId": "cos-2", "state": "TODO"}, "content": [{"type": "text", "text": "<Observable outcome 2>"}]}
  ]}
]}
```

The ids above are already confirmed for project `CO` — no need to call `getJiraIssueTypeMetaWithFields` before creating. Only fall back to it if the user asks for a team/priority not in the table, or if `createJiraIssue` ever rejects one of these ids (schema may have changed) — call it with `projectIdOrKey: "CO"` and `issueTypeId` (from the issue-type table above, not the name), find the field's actual key/option id, retry, and update the tables above.

### 5. Report

Output the created ticket's key and URL so the user can open it:

```
✅ Created **CO-XXXXX** — https://catalystone.atlassian.net/browse/CO-XXXXX
```

If creation failed, surface the API error verbatim (don't paper over it) and ask the user how to proceed.

## What NOT to do

- Do not add Labels, Goals, Start date, Due date, Sprint, Epic Link, or Story Points unless the user explicitly asked.
- Do not pad the description with sections the user didn't request.
- Do not create the ticket without showing the draft and getting approval first.
- Do not render Conditions of satisfaction as markdown `- [ ]` bullets — it breaks the JIRA checkboxes. Use an ADF task list (step 4).
- Do not change the default project. If the user asks for a different project (not `CO`), confirm explicitly before proceeding — this skill defaults to CatalystOne.
- Do not retry on `createJiraIssue` failure with guessed field names; inspect the field metadata first.

## Example

**User:** *Create a JIRA ticket for fixing the position-tree drag-and-drop bug where dropping onto a collapsed node loses the child positions. Repro: collapse a manager node, drag a position onto it, expand — children are gone. Slack: https://catalystone.slack.com/archives/CXXXX/p123.*

**Draft shown for confirmation:**

> **Title:** Fix position-tree drag-and-drop losing children on collapsed-node drop
> **Type:** Task   **Team:** Morpho   **Priority:** P2 - High   **Assignee:** Unassigned
>
> ## Description
> Dropping a position onto a collapsed manager node causes that manager's existing children to disappear when the node is expanded again. Reported via Slack with a reliable repro.
>
> ## Scope
> - Drag-and-drop behavior in the position-tree component on the org chart view.
>
> ## Conditions of satisfaction
> *(shown here as a checklist; created as an ADF task list, not `- [ ]` bullets)*
> [ ] Dropping onto a collapsed node preserves the target's existing children
> [ ] Manual repro from the Slack thread no longer reproduces
> [ ] Regression test covers the collapsed-target drop case
>
> ## References
> - Slack thread: https://catalystone.slack.com/archives/CXXXX/p123
>
> Create it?

After approval → build the description as ADF (CoS as a `taskList`) → create with `contentFormat: "adf"` → report `CO-12345` + URL.
