## AuctionListing

### What this is

A persistent record representing the auctioned item/listing content. A listing can be auctioned multiple times via multiple auction events over time.

### Scope boundaries (canonical)

- This page is the AuctionListing object hub: use it first to navigate all listing rules and interactions.
- Canonical listing behavior lives in the AuctionListing-focused pages linked below.
- API/UI/reference pages may describe contracts and surfaces, but should link back to this object hub for auction-listing semantics.

### Canonical sections

- [AuctionListing lifecycle](lifecycle.md)
- [AuctionListing event-linking](event-linking.md)

### Interaction map (AuctionListing with other core objects)

- `AuctionListing` <-> `AuctionEvent`
  - `AuctionEvent.listing_id` ties each event to exactly one listing.
  - Listing-level pointers (for example `current_event_id`) determine which event is surfaced as current.
  - Canonical references: [AuctionEvent](../auction-event/index.md), [AuctionListing event-linking](event-linking.md).
- `AuctionListing` <-> `Bid`
  - Bid activity is scoped via auction events linked to the listing.
  - Listing visibility and current-event pointer shape how bid context is surfaced to users.
  - Canonical references: [Bid](../bid/index.md), [AuctionListing event-linking](event-linking.md).
- `AuctionListing` <-> `FundraisingEvent`
  - Listings exist within the broader fundraising context and are surfaced in listing/auction galleries.
  - Canonical references: [FundraisingEvent](../fundraising-event/fundraising-event.md), [UI → Listings gallery](../../ui-surfaces/pages/listings-gallery.md).
- `AuctionListing` <-> interfaces
  - User/admin command contracts: [API → User bidding](../../api/user-bidding.md), [API → Admin event commands](../../api/admin-event-commands.md).
  - Primary surfaces: [UI → Auction listing page](../../ui-surfaces/pages/auction-listing.md), [UI → Listings gallery](../../ui-surfaces/pages/listings-gallery.md), [UI → Admin listings view](../../ui-surfaces/admin/listings-view.md).

### State classifications

- Canonical listing states and state-level behavior are defined in [AuctionListing lifecycle](lifecycle.md).
- Canonical current-event pointer and listing lock behavior are defined in [AuctionListing event-linking](event-linking.md).
- Cross-surface visibility behavior by listing state is defined in [UI surfaces → Visibility rules](../../ui-surfaces/visibility-rules.md).

### Data model (fields)

- listing_id
- title
- description
- picture_ids
- shipping notes / country of origin (shipping)
- listing_status
- current_event_id (optional convenience)
- finalized_event_id (optional convenience)

### Interfaces / surfaces

- Appears as:
    - Gallery cards/search results
    - Auction listing page (renders the current auction event, if any)
    - Admin “Listings view” (Items management)
