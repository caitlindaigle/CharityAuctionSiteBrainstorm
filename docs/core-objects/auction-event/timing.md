## AuctionEvent timing

Canonical object hub: [AuctionEvent](index.md)

### Timing model

- Source of truth for time: server time only.
- Store timestamps in UTC.
- Display timestamps in the viewer/admin’s configured timezone or a fixed event timezone.
- Timer calculations must be based on server time, not client time.

### Time control actions

- Extend bidding by X minutes (standard action)
- Shorten bidding by X minutes (break-glass)
- Set exact end time (break-glass)

For any time change:

- Append to the audit trail
- Show an admin-visible banner on the event with old and new times
- Require confirmation for changes that shorten time windows

### Donation authorization window behavior

- The default donation authorization time window is defined by `FundraisingEvent.defaultAuthorizationWindowDuration` (default: 1 hour).
- The donation authorization window automatically begins when the event enters `CLOSED`.
- When an event enters `CLOSED`, create a `DonationAuthorization` child record for the current provisional winner.
- Authorization window reset rule (canonical): while in `CLOSED`, if the winner changes for any reason, reset:
  - `authorizationWindowStart = now` (server time)
  - `authorizationWindowEnd = now + duration`
  - audit log entry with cause metadata
- Winner-change semantics are canonical in [Winner selection](../bid/winner-selection.md).
- Supported admin decisions are canonical in [Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md).
