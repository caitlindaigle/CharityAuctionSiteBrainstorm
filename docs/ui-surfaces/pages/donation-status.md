## Donation status

### Canonical references

- [Donation](../../core-objects/donation/index.md)
- [DonationAuthorization](../../core-objects/donation/donation-authorization.md)
- [Donation lifecycle](../../core-objects/donation/lifecycle.md)
- [Winner selection](../../core-objects/bid/winner-selection.md)
- [User bidding contract](../../api/user-bidding.md)

### Purpose

- Provide a single winner-facing view for donation submission progress and donation authorization outcome for the current won event.

### Visible sections/data

- Current won listing/event context (listing title, event id, winning bid amount).
- Active authorization window summary (`authorization_window_start`, `authorization_window_end`).
- Donation submission status timeline (including manual-email vs fast-path upload path indicators).
- Linked donation records summary (if any) with current donation lifecycle status.
- Admin decision outcome (`PENDING`, `AUTHORIZED`, `REJECTED`, `EXPIRED`, `REVERTED`) and reason/notes visibility policy.

### Role-specific differences

- Winning bidder (authenticated): can view their own donation/authorization status for won events.
- Non-winning authenticated users: no access; show [Forbidden](forbidden.md).
- Non-authenticated users: redirected to [Login](login.md).
- Admin users may access richer review controls in [Admin: Donation authorizations view](../admin/donation-authorizations-view.md).

### Actions/navigation

- Upload fast-path donation evidence for the active authorization.
- View linked donation evidence metadata and submission timestamps.
- Navigate back to [Auction listing](auction-listing.md) and [User profile](user-profile.md).

### Interaction states (optional)

- Idle: current donation/authorization status is displayed with no in-flight action.
- Submitting: fast-path evidence upload in progress.
- Success: timeline/status refresh reflects latest submission or decision state.
- Denied/error: actionable denial or recoverable upload error is shown.

### Validation and guardrails (optional)

- Upload eligibility and acceptance are server-authoritative.
- Donation and authorization lifecycle transitions follow canonical core-object rules.

### Empty/loading/error states

- Empty state when user has no won events requiring donation authorization.
- Loading state while authorization/donation records are fetched.
- Error state when donation status lookup fails or evidence upload is rejected.
- Access-denied state for unauthorized actor access.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
