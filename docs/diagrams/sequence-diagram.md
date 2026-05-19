## System sequence diagrams

Canonical sources for sequence semantics and side effects:
- `docs/ui-surfaces/pages/login.md`
- `docs/ui-surfaces/pages/bidding.md`
- `docs/ui-surfaces/pages/donation-status.md`
- `docs/ui-surfaces/admin/events-view.md`
- `docs/ui-surfaces/admin/donation-authorizations-view.md`
- `docs/api/user-bidding.md`
- `docs/api/admin-event-commands.md`
- `docs/core-objects/auction-event/lifecycle.md`
- `docs/core-objects/bid/lifecycle.md`
- `docs/core-objects/bid/winner-selection.md`
- `docs/core-objects/donation/donation-authorization.md`
- `docs/core-objects/donation/lifecycle.md`
- `docs/modules/identity-auth/identity-account-management.md`
- `docs/modules/authorization-admin-controls/admin-break-glass.md`
- `docs/integrations/donor-drive-api.md`
- `docs/policies/audit-logging.md`
- `docs/policies/notifications.md`

### Authentication and session establishment

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant UI as Web UI
    participant APP as Auction Platform
    participant IDP as Hosted Identity Provider

    U->>UI: Click sign in
    UI->>APP: Request auth start
    APP-->>UI: Return OIDC OAuth redirect target
    UI->>IDP: Redirect user for authentication
    IDP-->>UI: Return auth code callback
    UI->>APP: Exchange callback for session
    APP->>IDP: Validate token and claims
    IDP-->>APP: Claims accepted
    APP-->>UI: Issue app session
    UI-->>U: Signed in experience
```

### Bid placement and winner recomputation

```mermaid
sequenceDiagram
    autonumber
    participant U as Authenticated User
    participant UI as Bidding UI
    participant APP as Auction Platform
    participant A as Audit Log

    U->>UI: Submit bid amount
    UI->>APP: PLACE_BID listing_id event_id amount
    APP->>APP: Validate event OPEN and increment rules
    APP->>APP: Persist new ACTIVE bid
    APP->>APP: Supersede previous active bid from same user in event
    APP->>APP: Recompute winner and runner up
    APP->>A: Write bid placement audit entry
    APP-->>UI: Return accepted bid and updated ranking snapshot
    UI-->>U: Show updated bid state
```

### Event close to donation authorization window

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin
    participant UI as Admin Events View
    participant APP as Auction Platform
    participant A as Audit Log
    participant N as Notification Service

    Admin->>UI: End bidding for event
    UI->>APP: END_BIDDING event_id
    APP->>APP: Transition AuctionEvent OPEN to CLOSED
    APP->>APP: Resolve winner from active eligible bids
    alt Winner exists
        APP->>APP: Create or refresh DonationAuthorization window
        APP->>N: Notify winner and admin review stakeholders
    else No eligible winner
        APP->>APP: Finalize closed without authorization window
        APP->>N: Notify no winner outcome
    end
    APP->>A: Write admin command and outcome audit entries
    APP-->>UI: Return updated event state and outcome summary
```

### Donation authorization manual path and fast path

```mermaid
sequenceDiagram
    autonumber
    participant W as Winner User
    participant UI as Donation Status UI
    participant APP as Auction Platform
    participant DD as DonorDrive
    participant Admin as Admin Reviewer
    participant A as Audit Log

    alt Fast path winner upload
        W->>UI: Upload donation evidence
        UI->>APP: Submit donation evidence payload
        APP->>APP: Create Donation object in CAPTURED status
        APP->>APP: Append donation_id to DonationAuthorization donation_ids
        APP->>DD: Validate external donation reference
        DD-->>APP: Matched or unmatched result
        APP->>APP: Update Donation status MATCHED or UNMATCHED
        Admin->>APP: AUTHORIZE_DONATION authorization_id donation_id
        APP->>APP: Set DonationAuthorization AUTHORIZED
    else Manual email path
        W-->>Admin: Send evidence by email out of band
        Admin->>APP: AUTHORIZE_DONATION authorization_id without donation_id
        APP->>APP: Set DonationAuthorization AUTHORIZED with zero donations linked
    end
    APP->>A: Write authorization decision and donation lifecycle audits
    APP-->>UI: Return updated winner status timeline
```

### Break-glass reopen after expiration

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin
    participant UI as Admin Donation Authorizations View
    participant APP as Auction Platform
    participant A as Audit Log
    participant N as Notification Service

    APP->>APP: Authorization window reaches end timestamp
    APP->>APP: Transition DonationAuthorization PENDING to EXPIRED
    APP->>N: Notify winner and admins of expiration

    Admin->>UI: Reopen authorization window with reason
    UI->>APP: EXTEND_AUTHORIZATION_WINDOW authorization_id reason
    APP->>APP: Validate break glass permissions and guardrails
    APP->>APP: Transition DonationAuthorization EXPIRED to PENDING
    APP->>APP: Set new authorization window bounds
    APP->>A: Write break glass command audit with reason and risk level
    APP->>N: Notify winner of reopened window
    APP-->>UI: Return updated pending authorization state
```

### Diagram notes
- These diagrams show interaction flow only; canonical object invariants and status definitions remain owned by `docs/core-objects/*` and `docs/reference/canonical-enums.md`.
- Manual authorization may complete with no `Donation` object; fast-path upload typically creates one `Donation`, and edge cases may link multiple donations to one `DonationAuthorization`.
- `Donation` does not reference `DonationAuthorization` directly; association is maintained on `DonationAuthorization.donation_ids`.