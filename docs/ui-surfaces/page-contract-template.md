## UI surface page/view contract template

Use this template to harmonize formatting and section ordering across `docs/ui-surfaces/pages/*` and `docs/ui-surfaces/admin/*`.

### Usage notes

- Keep each section concise and contract-focused.
- Do not duplicate canonical object lifecycle or API command semantics; link to canonical sources.
- Remove sections that are not applicable, but preserve heading order for sections you keep.

### Title

`## <Surface name> (<type>)`

Examples:

- `## Auction listing (page contract)`
- `## Events view (admin view contract)`
- `## Bidding (auction listing subpage contract)`

### Canonical references

List canonical links first so ownership boundaries are clear.

- [Core object canonical](../../core-objects/<object>/index.md)
- [API contract canonical](../../api/<contract>.md)
- [Module/policy canonical](../../modules/<module>/<doc>.md)

### Purpose

- State what this surface is for in 1–3 bullets.

### Visible sections/data

- List what a user/admin can see here (panels, fields, tables, badges, status indicators).

### Role-specific differences

- Describe meaningful behavior differences by role (`Guest`, `USER`, `ADMIN`, etc.).

### Actions/navigation

- List allowed actions and outbound navigation paths from this surface.

### Interaction states (optional)

- Include when the surface has command-driven states (e.g., `Idle`, `Submitting`, `Success`, `Denied`).

### Validation and guardrails (optional)

- Include client-side validation posture and server-authoritative rules when relevant.

### Empty/loading/error states

- Define expected UX for no-data, loading, and failure conditions.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](index.md)
- Shared visibility behavior (if applicable): [Visibility rules](visibility-rules.md)
