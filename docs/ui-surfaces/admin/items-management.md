## Items management (admin view contract)

### Canonical references

- [Core object canonical: AuctionListing](../../core-objects/auction-listing/index.md)
- [Core object canonical: AuctionEvent](../../core-objects/auction-event/index.md)
- [API contract canonical: Admin event commands](../../api/admin-event-commands.md)
- [Module canonical: Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)
- [Module canonical: Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Purpose

- Provide the top-level admin entry point for managing listings and events.
- Route admins to focused management views while preserving consistent governance boundaries.

### Visible sections/data

- Navigation section linking to focused admin views:
  - [Listings view](listings-view.md)
  - [Events view](events-view.md)
- Optional summary metadata/widgets may show high-level counts by listing/event status.

### Role-specific differences

- `ADMIN` users can access child management views based on role permissions.
- Non-admin roles do not receive this admin surface.

### Actions/navigation

- Navigate to listings management.
- Navigate to events management.
- Return to broader admin navigation if available in the shell/layout.

### Empty/loading/error states

- Empty: no manageable items are currently available across linked child views.
- Loading: management summary/navigation context is being fetched.
- Error: failed load of management context or child-view navigation target.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
