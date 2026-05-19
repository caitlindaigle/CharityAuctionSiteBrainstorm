## Bid lifecycle

Canonical object hub: [Bid](index.md)

### Core invariants / rules

- Bid economic fields are immutable after creation.
- Bid status and eligibility metadata may change.
- All bid status changes must emit audit records.
- New bid rule: a new bid must be at least (current_highest + increment).
- Bid increment is $1 unless otherwise configured in the `FundraisingEvent` configuration.
- For now, only manual increments are implemented (proxy/max bids are a possible future improvement).

### Eligibility rules (who can place bids)

- Bidding is only allowed after email verification for users who have added a shipping address to their profile and have not been disabled by admins.

### Status model & transitions

- Bids are immutable, but can be marked with statuses and are preserved for audit.
- A newly placed bid starts as `ACTIVE`.
- New bids by a user automatically mark all previous bids by that user for that auction event as `SUPERSEDED`.
- A bid intentionally cancelled by a user or admin is marked `RETRACTED`.
- A bid removed from eligibility by an admin/system action due to fraud, policy violation, correction, or user suspension/ban is marked `INVALIDATED`.

### Cancellation / retraction rules

- A user may retract their bid at any time before the donation is confirmed.
- During `OPEN`, if a user retracts their bid and they are the current highest bidder, recompute winner and runner-up.
- If the winning bidder retracts their bid during `CLOSED`, fall back to the runner-up and notify the admins.
- If winner/runner-up changes while the event is `CLOSED` (including retraction paths), reset the active donation authorization window.
- If the provisional winner retracts after donation is confirmed, notify the admin that the provisional winner retracted.
- Bid retractions are kept in an audit log.
- Notify admins when a user has a high volume of retracted bids. Use 10 or more retractions for a single user as the default threshold unless changed in `FundraisingEvent` configuration.
