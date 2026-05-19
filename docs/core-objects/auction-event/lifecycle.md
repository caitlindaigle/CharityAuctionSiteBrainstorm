## AuctionEvent lifecycle

Canonical object hub: [AuctionEvent](index.md)

### Core invariants / rules

- Each auction event belongs to exactly one auction listing.
- `event_status` is the source of truth for event lifecycle.
- `winner_bid_id` and `runner_up_bid_id`, if stored on the event, are denormalized convenience fields.
- Winner/runner-up computation and fallback behavior are canonical in [Winner selection](../bid/winner-selection.md).
- `CANCELLED` and `FULFILLED` are terminal states.
- Moving forward from `CANCELLED` requires creating a new event associated with the same listing. Bids do not carry over.
- Prefer intent-based admin actions over arbitrary state edits. Backwards movement is supported only via audited break-glass actions.

### Event state transitions (single source of truth)

All state transitions are executed via intent-based admin commands rather than arbitrary state edits. Canonical command taxonomy is in [Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md).

| From state           | To state             | Trigger                                           | Allowed?          | Preserved                                                    | Reset / cleared                                                                  | Actions / side effects                                                          |
|----------------------|----------------------|---------------------------------------------------|-------------------|--------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| `SCHEDULED`          | `OPEN`               | Admin: Start Auction                              | Yes               | Event, listing association, current bids if any              | None                                                                             | Start timer, enable bid placement                                               |
| `OPEN`               | `CLOSED`             | Timer reaches 0 or admin ends auction             | Yes               | Bids, listing association                                    | Bidding ability                                                                  | Stop timer, select winner+runner-up, create/start donation authorization window |
| `OPEN`               | `CANCELLED`          | Admin: Cancel Auction                             | Yes               | Event history, bids, audit trail                             | Bidding ability; listing `current_event_id` if no replacement event is scheduled | Stop timer, disable bidding, clear listing pointer if no replacement            |
| `SCHEDULED`          | `CANCELLED`          | Admin cancel or delete listing                    | Yes               | Event history, audit trail                                   | Listing `current_event_id` if no replacement event is scheduled                  | Clear listing pointer if no replacement                                         |
| `CLOSED`             | `OPEN`               | Admin: Restart/Reopen Auction                     | Yes               | Listing association/event history (restart) or bids (reopen) | Prior timer end; bids reset for restart according to policy                      | Audit + command-specific side effects                                           |
| `CLOSED`             | `CLOSED`             | Admin: Fall back to runner-up / next eligible bid | Yes               | Event, bids, audit trail                                     | Authorization window reset if winner changes                                     | Select next eligible bid, notify admins, audit action                           |
| `CLOSED`             | `DONATION_CONFIRMED` | Admin: Authorize Donation                         | Yes               | Event, bids, authorization record                            | None                                                                             | Mark authorization as `AUTHORIZED`, apply listing lock, audit decision          |
| `DONATION_CONFIRMED` | `CLOSED`             | Admin: Revert Authorization                       | Yes (break-glass) | Event, bids, audit trail                                     | Authorization state becomes `REVERTED`; listing lock removed                     | Require warning + reason; audit and banner                                      |
| `DONATION_CONFIRMED` | `FULFILLED`          | Admin: Mark Shipped/Complete                      | Yes               | Event, bids, authorization record                            | None                                                                             | Mark fulfilled, audit action                                                    |

### Cancelled event visibility

- Direct public access to a cancelled event is invalid.
- Admins with sufficient privileges may view cancelled events in event history.
- A published listing remains publicly visible after its current event is cancelled, but the cancelled event is not rendered as the current public event unless viewed by an authorized admin.
