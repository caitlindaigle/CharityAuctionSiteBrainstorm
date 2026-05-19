## User bidding contract (v1)

Bid object semantics are canonical in [Bid](../core-objects/bid/index.md) and its Bid-focused canonical sections.

### Place bid

- Command: `PLACE_BID`
- Preconditions:
  - Event is `OPEN`
  - User is eligible to bid
  - Amount >= current highest eligible bid + increment
- Side effects:
  - Insert new bid with next `bid_sequence`
  - Apply canonical bid supersede behavior for prior same-user bids in the event
  - Apply canonical winner/runner-up recomputation behavior
  - Emit audit record
- Denial/error outcomes:
  - `EVENT_NOT_OPEN`: event is not in `OPEN`
  - `USER_NOT_ELIGIBLE`: actor status/eligibility does not allow bidding
  - `BID_INCREMENT_VIOLATION`: amount does not satisfy minimum increment rule
  - `CONCURRENCY_CONFLICT`: stale read or conflicting write detected; caller should retry safely

### Retract bid

- Command: `RETRACT_BID`
- Preconditions:
  - Bid exists and belongs to actor or authorized admin action path
  - Event not yet finalized past donation-confirmation lock rules
- Side effects:
  - Mark bid `RETRACTED`
  - Apply canonical winner/runner-up recomputation behavior
  - Apply canonical authorization-window reset behavior when winner changes during `CLOSED`
  - Emit audit record
- Denial/error outcomes:
  - `BID_NOT_FOUND_OR_NOT_OWNED`: bid cannot be retracted by this actor path
  - `EVENT_LOCKED`: event state does not permit this retraction path

### Canonical references

- Bid object hub and interaction map: [Bid](../core-objects/bid/index.md)
- Bid lifecycle and supersede/retraction semantics: [Bid lifecycle](../core-objects/bid/lifecycle.md)
- Winner recomputation and fallback semantics: [Winner selection](../core-objects/bid/winner-selection.md)
- Donation-authorization window reset semantics: [DonationAuthorization](../core-objects/donation/donation-authorization.md)
- Concurrency semantics: [Bid placement concurrency](../core-objects/bid/placement-concurrency.md)
- Data conventions: [Data contract conventions](../reference/data-contract-conventions.md)
