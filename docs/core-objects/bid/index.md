## Bid

### What this is

An immutable record of a user’s offer amount on a specific auction event.

### Scope boundaries (canonical)

- This page is the Bid object hub: use it first to navigate all bid rules and bid interactions.
- Canonical bid behavior lives in the Bid-focused pages linked below.
- API/UI/reference pages may describe contracts and surfaces, but should link back to this object hub for bid semantics.

### Canonical sections

- [Bid lifecycle](lifecycle.md)
- [Winner selection](winner-selection.md)
- [Bid placement concurrency](placement-concurrency.md)

### Interaction map (Bid with other core objects)

- `Bid` <-> `AuctionEvent`
  - `Bid.event_id` scopes bids to one auction event.
  - Event winner/runner-up are derived from bid eligibility and ordering.
  - Canonical references: [AuctionEvent](../auction-event.md), [Winner selection](winner-selection.md).
- `Bid` <-> `User`
  - `Bid.user_id` ties bids to one user actor.
  - User status changes (ban/suspend/re-enable) can change bid eligibility.
  - Canonical references: [User](../user/index.md), [Bid lifecycle](lifecycle.md).
- `Bid` <-> `DonationAuthorization`
  - Authorization is evaluated against the winning bid and can trigger fallback behaviors.
  - Canonical references: [DonationAuthorization](../donation/donation-authorization.md), [Winner selection](winner-selection.md).
- `Bid` <-> interfaces
  - User command contract: [API → User bidding contract](../../api/user-bidding.md).
  - Primary user surface: [UI → Auction listing page](../../ui-surfaces/pages/auction-listing.md).
  - Visibility matrix: [UI → Visibility rules](../../ui-surfaces/visibility-rules.md).

### State classifications

- Canonical visibility and event-state behavior is defined in [UI surfaces → Visibility rules (v1)](../../ui-surfaces/visibility-rules.md).
- `current_event_id` pointer semantics are defined canonically in [AuctionListing](../auction-listing/index.md).
- Listing lock semantics are defined canonically in [Terms & definitions](../../reference/terms-definitions.md) and [AuctionListing](../auction-listing/index.md).

### Data model (fields)

- bid_id
- event_id
- user_id
- amount
- status

### Interfaces / surfaces

- Place bid (listing page) -> [API `PLACE_BID`](../../api/user-bidding.md)
- Retract bid (listing page) -> [API `RETRACT_BID`](../../api/user-bidding.md)
- Admin tools affecting bids: invalidate bid; ban/suspend user (which can invalidate bids)
