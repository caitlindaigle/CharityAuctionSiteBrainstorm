## Terms & definitions

- **Fundraising event**: The top-level annual 24-hour charity livestream instance, such as “Extra Life 2026.” It acts as the parent container for auction listings and auction events.
- **Auction listing**: The persistent page/record describing the thing being auctioned (title, description, images, shipping notes, etc.). A listing can be reused across multiple auction events over time.
- **Auction event**: A single run of an auction for one auction listing (`SCHEDULED` → `OPEN` → `CLOSED` → `DONATION_CONFIRMED` → `FULFILLED`, or `CANCELLED`). `CANCELLED` and `FULFILLED` are terminal event states.
- **Current auction event**: The auction event, if any, that the auction listing page displays for bidding/status. `current_event_id` is cleared only by specific event-management actions, not automatically for every terminal state transition.
- **Current-event states**: Event states that may be referenced by `current_event_id`: `SCHEDULED`, `OPEN`, `CLOSED`, `DONATION_CONFIRMED`, and `FULFILLED`.
- **Bidding-allowed state**: Bidding is only allowed while an auction event is in `OPEN`.
- **Terminal states**
    - **Event-terminal**: `CANCELLED` ends the auction event without fulfillment. `FULFILLED` ends the auction event after shipment/fulfillment.
    - **Listing lock (derived)**: A listing is considered **locked** and cannot create new auction events while it has an associated event currently in `DONATION_CONFIRMED` or `FULFILLED`. This lock is derived from event state.
- **Bid**: A record representing an offer amount by a user on a specific auction event. Bid economic fields are immutable after creation. Eligibility/status metadata may change and all status changes must be audited.
- **Winning bid / provisional winner**: The current highest eligible bid at the end of `OPEN`. This winner is provisional until donation is confirmed.
- **Runner-up**: The next-highest eligible bid during the auction event’s bidding window, used if the winning bid is retracted, invalidated, or fails donation authorization.
- **Donation**: A contribution made via Extra Life (outside this system). Used to “match” a winning bid for authorization.
- **Donation authorization window**: The time window, starting when an event enters `CLOSED` and resetting if the winning bid changes due to retraction/invalidation, during which the winner must make a qualifying donation. Default target is 1 hour unless changed in the `FundraisingEvent` configuration.
- **Donation authorization**: The admin decision that the donation matched the pledge criteria and the auction can proceed toward fulfillment.
- **Admin**: A privileged user who can perform one or more elevated actions based on assigned roles.
- **Extra Life / DonorDrive API**: The external system and API used to validate donations and retrieve donation information. All payments/donations occur outside this application.
- **Source of truth for “current state”**: The `AuctionEvent` lifecycle state is the source of truth. Any `current_event_id` fields on the listing are denormalized convenience pointers and must follow source-of-truth rules.
