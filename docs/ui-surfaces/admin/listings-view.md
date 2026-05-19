## Listings view (admin view contract)

### Canonical references

- [Core object canonical: AuctionListing](../../core-objects/auction-listing/index.md)
- [Core object canonical: AuctionListing lifecycle](../../core-objects/auction-listing/lifecycle.md)
- [Core object canonical: AuctionListing event linking](../../core-objects/auction-listing/event-linking.md)
- [Module canonical: Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)
- [Module canonical: Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Purpose

- Provide an admin table for browsing and managing auction listings.
- Provide role-conditioned listing actions while keeping mutation semantics in canonical command/policy docs.

### Visible sections/data

- Listing table with `listing_id`, title, `listing_status`, `current_event_id` (if any), current event status (if any), and last-updated timestamp.
- Table controls: full-text search by listing id/title; sort by listing status/current event status/last-updated; filter by listing status and “has current event”.

### Role-specific differences

- `ADMIN` users see listing actions and data visibility according to [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md).
- Non-admin roles do not receive this admin surface.

### Actions/navigation

- Open listing detail/context from table rows.
- Expose only actions allowed by role (for example: create, update, publish, archive, delete, restore).
- Route write semantics through canonical admin controls and command handlers.

### Interaction states (optional)

- `Idle`: table rendered and interactive.
- `Submitting`: a listing action is in progress.
- `Success`: listing state/metadata updates and row refreshes.
- `Denied`/`Failed`: permission/precondition/command failure shown with retry guidance.

### Validation and guardrails (optional)

- UI action gating should mirror role permissions but remain server-authoritative.
- Listing lifecycle and event-linking constraints are enforced by canonical object and command semantics.

### Empty/loading/error states

- Empty: no listings match current filters.
- Loading: listing data is being fetched.
- Error: failed table fetch or failed listing action command.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
