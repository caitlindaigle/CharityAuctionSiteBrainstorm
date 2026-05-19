## Bidding (auction listing subpage contract)

### Canonical references

- [Bid](../../core-objects/bid/index.md)
- [User bidding contract](../../api/user-bidding.md)
- [Winner selection](../../core-objects/bid/winner-selection.md)
- [DonationAuthorization](../../core-objects/donation/donation-authorization.md)

### Purpose

- Define the bidding interaction contract shown within the Auction listing page.
- Provide a focused contract for place/retract bid interactions without duplicating canonical bid semantics.

### Visible sections/data

- Current high bid (if available for the listing’s active event)
- My active bid (for authenticated users with an active bid in `OPEN`/`CLOSED`)
- Bid amount input + submit action (eligible authenticated users)
- Retract action (when user has an active retractable bid)
- Event countdown/context badge (when event is active)

### Role-specific differences

- Guest users: read-only bid context; no place/retract controls.
- Authenticated users: bid placement and retraction controls based on current event/listing eligibility.
- Admins: retain admin controls defined in [Auction listing](auction-listing.md) and admin views; bidding semantics remain canonical in Bid/API docs.

### Interaction states

- Idle: controls available per eligibility and event status.
- Submitting: controls disabled while request is in-flight.
- Success: local view reflects canonical bid/winner recomputation outcome.
- Conflict/denied: show command failure state and preserve user-entered value where safe.

### Validation and guardrails

- Client validation can pre-check amount format and obvious minimum/increment constraints for UX.
- Server/API decision is final for eligibility, increment validity, concurrency, and acceptance.

### Empty/loading/error states

- Loading: show non-blocking loading state for bid panel data.
- Empty: if no active event, show no-bidding-available state.
- Error: show recoverable error states for command failures and retry affordance.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent page contract: [Auction listing](auction-listing.md)
- Shared visibility behavior: [Visibility rules](../visibility-rules.md)
