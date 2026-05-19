## Visibility rules (v1)

Canonical visibility matrix for listings and events across viewer types.

Bid-derived winner semantics are canonical in [Bid](../core-objects/bid/index.md) and [Winner selection](../core-objects/bid/winner-selection.md).

- `PUBLISHED` listings are publicly viewable even when they have **no current event** (browsable gallery + listing page).
- `SCHEDULED` events are not publicly viewable; however, the listing page remains publicly viewable and should show “Not currently being auctioned.”
- Direct public access to a `CANCELLED` event is invalid.
- Admins with sufficient privileges may view `CANCELLED` events in event history.
- A `PUBLISHED` listing remains publicly visible after its current event is cancelled, but the cancelled event is not rendered as the current public event.
- `FULFILLED` events are publicly viewable for browsing past auctions (archive-style browsing), scoped under the `FundraisingEvent` concept.
- `DELETED` listings redirect to the Invalid listing page for non-admin viewers.
- `ARCHIVED` listings are not public and not searchable; they redirect to the Invalid listing page for non-admin viewers. Admins with sufficient privileges can still view and interact with them.

| Viewer                     | Listing: DRAFT | Listing: PUBLISHED | Listing: DELETED | Listing: ARCHIVED | Event: none                    | Event: SCHEDULED | Event: OPEN | Event: CLOSED | Event: DONATION_CONFIRMED | Event: FULFILLED | Event: CANCELLED |
|----------------------------|----------------|--------------------|------------------|-------------------|--------------------------------|------------------|-------------|---------------|---------------------------|------------------|------------------|
| Anon                       | NO             | YES                | NO               | NO                | Listing visible if `PUBLISHED` | Event hidden     | YES         | YES           | YES                       | YES/archive      | Invalid event    |
| Logged-in user             | NO             | YES                | NO               | NO                | Listing visible if `PUBLISHED` | Event hidden     | YES         | YES           | YES                       | YES/archive      | Invalid event    |
| Admin with sufficient role | YES            | YES                | YES              | YES               | YES                            | YES              | YES         | YES           | YES                       | YES              | YES              |
| Winning bidder             | NO             | YES                | NO               | NO                | Listing visible if `PUBLISHED` | Event hidden     | YES         | YES           | YES                       | YES/archive      | Invalid event    |