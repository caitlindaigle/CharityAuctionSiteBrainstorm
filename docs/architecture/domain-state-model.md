## Domain lifecycle/state model (v1)

### Primary object relationship flow

`FundraisingEvent` -> `AuctionListing` -> `AuctionEvent` -> (`Bid`*, `DonationAuthorization`)

### Auction event high-level state path

| State                | Typical next state(s)                                              | Notes                                           |
|----------------------|--------------------------------------------------------------------|-------------------------------------------------|
| `SCHEDULED`          | `OPEN`, `CANCELLED`                                                | Not publicly viewable as active auction event   |
| `OPEN`               | `CLOSED`, `CANCELLED`                                              | Bidding allowed only in this state              |
| `CLOSED`             | `DONATION_CONFIRMED`, `OPEN` (reopen/restart), `CLOSED` (fallback) | Winner may change due to recomputation triggers |
| `DONATION_CONFIRMED` | `FULFILLED`, `CLOSED` (break-glass revert)                         | Listing lock applies while in this state        |
| `FULFILLED`          | terminal                                                           | Publicly browsable as historical result         |
| `CANCELLED`          | terminal                                                           | Public direct access invalid                    |

### Cross-object lifecycle side effects

- Winner changes in `CLOSED` reset authorization window state.
- Listing lock derives from event states `DONATION_CONFIRMED` and `FULFILLED`.
- `DonationAuthorization.authorization_status` remains the source of truth for donation decision details.
