## AuctionEvent

### What this is

A single run of an auction tied to exactly one auction listing. It contains the bidding window, the provisional winner selection, donation authorization process, and terminal outcomes.

### Scope boundaries (canonical)

- This page is the AuctionEvent object hub: use it first to navigate all auction-event rules and interactions.
- Canonical auction-event behavior lives in the AuctionEvent-focused pages linked below.
- API/UI/reference pages may describe contracts and surfaces, but should link back to this object hub for auction-event semantics.

### Canonical sections

- [AuctionEvent lifecycle](lifecycle.md)
- [AuctionEvent timing](timing.md)
- [Winner selection](../bid/winner-selection.md)
- [Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)

### Interaction map (AuctionEvent with other core objects)

- `AuctionEvent` <-> `AuctionListing`
  - `AuctionEvent.listing_id` ties each event to exactly one listing.
  - Listing-level pointers (for example `current_event_id`) determine which event is surfaced as current.
  - Canonical references: [AuctionListing](../auction-listing/index.md), [AuctionEvent lifecycle](lifecycle.md).
- `AuctionEvent` <-> `Bid`
  - `Bid.event_id` scopes bids to one event.
  - Winner/runner-up are derived from eligible bid ordering and reflected as denormalized pointers on `AuctionEvent`.
  - Canonical references: [Bid](../bid/index.md), [Winner selection](../bid/winner-selection.md).
- `AuctionEvent` <-> `DonationAuthorization`
  - Donation authorization is evaluated for the event winner and can trigger fallback/reselection behavior.
  - `current_authorization_id` may point to the active authorization record for the event.
  - Canonical references: [DonationAuthorization](../donation/donation-authorization.md), [Winner selection](../bid/winner-selection.md).
- `AuctionEvent` <-> interfaces
  - User and admin command contracts: [API → User bidding](../../api/user-bidding.md), [API → Admin event commands](../../api/admin-event-commands.md).
  - Primary surfaces: [UI → Auction listing page](../../ui-surfaces/pages/auction-listing.md), [UI → Admin events view](../../ui-surfaces/admin/events-view.md).

### State classifications

- Canonical event states and transitions are defined in [AuctionEvent lifecycle](lifecycle.md).
- Canonical timing/window behavior is defined in [AuctionEvent timing](timing.md).
- Cross-surface visibility behavior by event state is defined in [UI surfaces → Visibility rules](../../ui-surfaces/visibility-rules.md).
- Winner and authorization-dependent fallback outcomes are defined in [Winner selection](../bid/winner-selection.md) and [DonationAuthorization](../donation/donation-authorization.md).

### Data model (fields)

- event_id
- listing_id
- event_status
- start_time
- end_time
- authorization_window_start
- authorization_window_end
- winner/runner-up are derived from `Bid` records scoped by `event_id`; `bid_ids` is not a canonical stored field
- winner_bid_id (denormalized convenience; recomputed by winner selection algorithm)
- runner_up_bid_id (denormalized convenience; recomputed by winner selection algorithm)
- current_authorization_id (optional denormalized convenience pointer to current `DonationAuthorization`)

### Interfaces / surfaces

- Rendered on the Auction listing page as the “current auction event”
- Appears in Admin “Events view” (Items management)
