## Donation authorizations view (admin view contract)

### Canonical references

- [Core object canonical: DonationAuthorization](../../core-objects/donation/donation-authorization.md)
- [Core object canonical: Donation](../../core-objects/donation/index.md)
- [Core object canonical: Donation lifecycle](../../core-objects/donation/lifecycle.md)
- [API contract canonical: Admin event commands](../../api/admin-event-commands.md)
- [Module canonical: Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)
- [Module canonical: Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Purpose

- Provide an admin queue and detail workflow for reviewing `DonationAuthorization` records and linked `Donation` records.
- Allow authorized admins to execute review and correction actions with required audit posture.

### Visible sections/data

- Queue table with `authorization_id`, `event_id`, `listing_id`, `winning_bid_id`, `authorization_status`, `authorization_window_end`, `donation_count`, and last-updated timestamp.
- Table controls: full-text search by authorization/event/listing/winner/source-reference terms; sort by status/window/decision/last-updated; filters by authorization status and evidence presence.
- Detail view panels:
  - Linked donations (`donation_status`, source reference id, amount, submitted/verified timestamps).
  - Evidence with uploader metadata and secure retrieval posture.
  - Decision panel with reason/notes requirements for policy-defined actions.

### Role-specific differences

- `ADMIN` users see row/detail actions based on [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md).
- Non-admin roles do not receive this admin surface.

### Actions/navigation

- Open authorization detail from queue rows.
- Execute role-conditioned actions such as authorize, reject, and break-glass revert where permitted.
- Show audit-linked action-result feedback after mutation commands.
- Navigate to related event/listing context where linked references are available.

### Interaction states (optional)

- `Idle`: queue/detail rendered with no pending command.
- `Submitting`: action command in progress for authorize/reject/revert operations.
- `Success`: command completed and queue/detail data refreshes with updated status.
- `Denied`/`Failed`: permission/precondition/command failure shown with retry guidance.

### Validation and guardrails (optional)

- Require reason/notes for policy-defined high-risk actions before command submission.
- UI gating must never replace server-authoritative permission and precondition checks.

### Empty/loading/error states

- Empty: no authorizations match current filters.
- Loading: queue/detail records are being fetched.
- Error: failed fetch, failed authorization decision command, or failed evidence retrieval.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
