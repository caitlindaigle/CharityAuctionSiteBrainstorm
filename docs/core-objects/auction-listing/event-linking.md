## AuctionListing event-linking

Canonical object hub: [AuctionListing](index.md)

### Source-of-truth and convenience pointers

- `current_event_id` is a denormalized convenience pointer used to render the current auction event on the listing page.
- `current_event_id` must point to the current event selected by event-management commands.
- `current_event_id` is cleared only by `CANCEL_EVENT` when no replacement event is scheduled.
- `current_event_id` is replaced by `RESTART_EVENT` when a new event is scheduled immediately.
- `finalized_event_id`, if retained, is a convenience pointer only. The source of truth for fulfilled events is the set of associated `AuctionEvent` records in `FULFILLED`.

### Current-event uniqueness and listing lock rules

- A listing can have **at most one current auction event** at a time.
- A listing is **locked** and cannot create new auction events while it has an associated event currently in `DONATION_CONFIRMED` or `FULFILLED`. This lock is derived from event state.
- Enforcing current-event uniqueness:
  - Creating a new event for a listing requires either no current event or a command such as `RESTART_EVENT` that explicitly replaces the current event.
  - Transitions and commands that create or replace a current event must ensure the listing does not end up with more than one current event.

### Related canonical references

- [AuctionEvent lifecycle](../auction-event/lifecycle.md)
- [AuctionEvent timing](../auction-event/timing.md)
- [API → Admin event commands](../../api/admin-event-commands.md)