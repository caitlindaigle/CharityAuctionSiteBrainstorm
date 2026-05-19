## Auction listing (page contract)

### Canonical references

- [AuctionListing](../../core-objects/auction-listing/index.md)
- [AuctionEvent](../../core-objects/auction-event/index.md)
- [Bid](../../core-objects/bid/index.md)
- [DonationAuthorization](../../core-objects/donation/donation-authorization.md)
- [User bidding contract](../../api/user-bidding.md)
- [Bidding](bidding.md)

### Purpose

- Show a single listing with current auction context and role-conditioned actions.
- Provide a stable parent surface for bidding and winner donation next-step cues.

### Visible sections/data

- Image carousel of listing photos.
- Listing identity and metadata (name, description, country of origin/shipping).
- Auction status for the current event (if one exists).
- Current high bid (when active).
- Auction countdown timer (when active).

### Role-specific differences

- All actors: can view listing content and publicly visible auction status.
- Authenticated users: can access bidding controls through [Bidding](bidding.md) when eligible.
- Admins: may modify images/name/status/description/country of origin/timer/listing status and inspect bid history.
- Winning bidder: sees winner-specific messaging and donation submission next-step cues.

### Actions/navigation

- Open bidding interactions via [Bidding](bidding.md).
- For winners, navigate to donation progress tracking via [Donation status](donation-status.md).
- Navigate to [Invalid listing page](invalid-listing-page.md) when listing/event visibility rules require redirect.

### Interaction states (optional)

- Read-only listing state when no active event exists.
- Active-event state with countdown/high-bid context and bidding panel availability.
- Winner state with donation submission instructions.

### Validation and guardrails (optional)

- Place/retract command semantics are API-authoritative in [User bidding contract](../../api/user-bidding.md).
- Winner recomputation and authorization-window side effects follow [Winner selection](../../core-objects/bid/winner-selection.md) and [DonationAuthorization](../../core-objects/donation/donation-authorization.md).

### Empty/loading/error states

- Loading state while listing/event/bid context is fetched.
- Empty/no-current-event state where listing is visible but active auction controls are unavailable.
- Error state for fetch or command failures with retry affordances.
- Cancelled auction events redirect to [Invalid listing page](invalid-listing-page.md) (unless admin).

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
