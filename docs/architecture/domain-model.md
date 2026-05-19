## Domain model

The canonical domain model is represented by the focused core object pages and their relationships:

- `FundraisingEvent` is the top-level container for configuration and lifecycle defaults.
- `AuctionListing` belongs to a `FundraisingEvent` and can have multiple `AuctionEvent` records over time.
- `AuctionEvent` belongs to exactly one `AuctionListing` and owns bidding/authorization lifecycle.
- `Bid` belongs to exactly one `AuctionEvent` and one `User`.
- `Donation` represents an external donation record used for matching/verification context.
- `DonationAuthorization` is a child process of `AuctionEvent` for donation verification outcomes.
- `User` places bids and may hold admin roles/capabilities.

Canonical object details live in:

- [FundraisingEvent](../core-objects/fundraising-event/fundraising-event.md)
- [AuctionListing](../core-objects/auction-listing/index.md)
- [AuctionEvent](../core-objects/auction-event/index.md)
- [Bid](../core-objects/bid/index.md)
- [Donation](../core-objects/donation/index.md)
- [DonationAuthorization](../core-objects/donation/donation-authorization.md)
- [User](../core-objects/user/index.md)
