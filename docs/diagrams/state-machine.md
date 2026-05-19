## System state machine diagram

Canonical sources for status values and transition semantics:
- `docs/reference/canonical-enums.md`
- `docs/core-objects/auction-event/lifecycle.md`
- `docs/core-objects/bid/lifecycle.md`
- `docs/core-objects/bid/winner-selection.md`
- `docs/core-objects/donation/donation-authorization.md`
- `docs/core-objects/donation/lifecycle.md`

### End-to-end orchestration

```mermaid
stateDiagram-v2
    [*] --> EVENT_SCHEDULED

    EVENT_SCHEDULED --> EVENT_OPEN: admin start bidding
    EVENT_OPEN --> EVENT_OPEN: place valid bid
    EVENT_OPEN --> EVENT_OPEN: retract or supersede bid
    EVENT_OPEN --> EVENT_CLOSED: admin end bidding or timer expired

    EVENT_CLOSED --> CLOSED_NO_WINNER: no eligible active bids
    EVENT_CLOSED --> AUTH_PENDING: winner resolved and auth window starts

    AUTH_PENDING --> AUTH_PENDING: fast path evidence upload
    AUTH_PENDING --> AUTH_PENDING: winner recomputed and window reset
    AUTH_PENDING --> AUTHORIZED_NO_DONATION: admin manual email authorization
    AUTH_PENDING --> AUTHORIZED_WITH_DONATION: admin authorizes linked donation
    AUTH_PENDING --> AUTH_EXPIRED: auth window expires
    AUTH_PENDING --> AUTH_REJECTED: admin rejects authorization
    AUTH_PENDING --> AUTH_REVERTED: admin revert authorization

    AUTH_EXPIRED --> AUTH_PENDING: admin reopen or extend window
    AUTH_REJECTED --> AUTH_PENDING: admin reopen for re review
    AUTH_REVERTED --> AUTH_PENDING: admin reopen for re review

    AUTHORIZED_WITH_DONATION --> DONATION_CAPTURED
    DONATION_CAPTURED --> DONATION_MATCHED: donor drive match success
    DONATION_CAPTURED --> DONATION_UNMATCHED: awaiting match
    DONATION_UNMATCHED --> DONATION_MATCHED: later match success
    DONATION_CAPTURED --> DONATION_REJECTED: invalid evidence or denial
    DONATION_CAPTURED --> DONATION_VOIDED: admin void action

    CLOSED_NO_WINNER --> [*]
    AUTHORIZED_NO_DONATION --> [*]
    DONATION_MATCHED --> [*]
    DONATION_REJECTED --> [*]
    DONATION_VOIDED --> [*]
```

### AuctionEventStatus machine

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED
    SCHEDULED --> OPEN: START_BIDDING
    OPEN --> CLOSED: END_BIDDING or TIMER_EXPIRED
    CLOSED --> DONATION_CONFIRMED: winner auth confirmed
    DONATION_CONFIRMED --> FULFILLED: fulfillment completed

    SCHEDULED --> CANCELLED: CANCEL_EVENT
    OPEN --> CANCELLED: CANCEL_EVENT
    CLOSED --> CANCELLED: CANCEL_EVENT break glass

    CLOSED --> OPEN: REOPEN_BIDDING break glass
```

### FundraisingEventStatus machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> SCHEDULED: publish schedule
    SCHEDULED --> LIVE: fundraising campaign starts
    LIVE --> ENDED: campaign ends
    ENDED --> ARCHIVED: archive campaign

    DRAFT --> CANCELLED: cancel before launch
    SCHEDULED --> CANCELLED: cancel before launch
```

### AuctionListingStatus machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PUBLISHED: publish listing
    PUBLISHED --> ARCHIVED: archive listing
    ARCHIVED --> PUBLISHED: restore listing

    DRAFT --> DELETED: delete draft
    ARCHIVED --> DELETED: delete archived listing
```

### BidStatus machine

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> SUPERSEDED: higher valid bid accepted
    ACTIVE --> RETRACTED: bidder retract or admin retract
    ACTIVE --> INVALIDATED: admin invalidate

    SUPERSEDED --> RETRACTED: admin cleanup optional
```

### DonationAuthorizationStatus machine

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> AUTHORIZED: AUTHORIZE_DONATION
    PENDING --> REJECTED: admin reject evidence
    PENDING --> EXPIRED: authorization window timeout

    AUTHORIZED --> REVERTED: REVERT_DONATION_AUTHORIZATION
    EXPIRED --> PENDING: EXTEND_AUTHORIZATION_WINDOW or reopen
    REJECTED --> PENDING: reopen for new evidence
    REVERTED --> PENDING: reopen after revert
```

### DonationStatus machine

```mermaid
stateDiagram-v2
    [*] --> CAPTURED
    CAPTURED --> MATCHED: donor drive donation matched
    CAPTURED --> UNMATCHED: no match yet
    UNMATCHED --> MATCHED: delayed match success
    CAPTURED --> REJECTED: evidence rejected
    CAPTURED --> VOIDED: admin void or rollback
```

### UserStatus machine

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> DISABLED: disable account
    ACTIVE --> SUSPENDED: suspend account
    ACTIVE --> BANNED: ban account

    DISABLED --> ACTIVE: re enable account
    SUSPENDED --> ACTIVE: unsuspend account
    BANNED --> ACTIVE: unban account

    ACTIVE --> DELETED: hard delete account
    DISABLED --> DELETED: hard delete account
    SUSPENDED --> DELETED: hard delete account
    BANNED --> DELETED: hard delete account
```

### Diagram notes
- `DonationAuthorization -> Donation` may be `0..*`; manual authorization can complete with no `Donation`, while fast path uploads usually create one `Donation` and edge cases may create multiple.
- `Donation` does not reference `DonationAuthorization` directly; `DonationAuthorization` holds `donation_ids`.
- Winner recomputation while authorization is `PENDING` resets the active authorization window and keeps flow in pending review.