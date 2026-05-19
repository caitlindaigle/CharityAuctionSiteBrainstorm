## Events view (admin view contract)

### Canonical references

- [Core object canonical: AuctionEvent](../../core-objects/auction-event/index.md)
- [Core object canonical: AuctionEvent lifecycle](../../core-objects/auction-event/lifecycle.md)
- [API contract canonical: Admin event commands](../../api/admin-event-commands.md)
- [Module canonical: Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)
- [Module canonical: Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Purpose

- Provide an admin event table for monitoring event state and related winner context.
- Provide role-conditioned admin action entry points for event operations.

### Visible sections/data

- Event table columns: `event_id`, `listing_id`, `event_status`, `winner_bid_id` (if any), `runner_up_bid_id` (if any), timer start/end (if any), last-updated timestamp.
- Table controls: full-text search by event/listing/title terms; sort by status/listing/start/end/last-updated; filters by event status and “has winner”.
- Action affordances prefer explicit admin action controls instead of a raw status dropdown.

### Role-specific differences

- `ADMIN` users see row-level actions according to [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md).
- Non-admin roles do not receive this admin surface.

### Actions/navigation

- Open event detail context from table rows.
- Execute role-conditioned admin actions from canonical command set.
- Require confirmation and reason input for break-glass actions.
- Show audit-linked result feedback after command execution.

### Interaction states (optional)

- `Idle`: table rendered and interactive.
- `Submitting`: event command in progress.
- `Success`: command accepted and table row/status refreshes.
- `Denied`/`Failed`: permission/precondition/command failure shown with retry guidance.

### Validation and guardrails (optional)

- UI action availability should mirror role permissions but remain server-authoritative.
- Write-path constraints and state-transition validity are enforced by canonical command handlers.

### Empty/loading/error states

- Empty: no events match current filters.
- Loading: event table data is being fetched.
- Error: failed fetch or failed command execution, with retry guidance.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
