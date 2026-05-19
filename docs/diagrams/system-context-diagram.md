## System context diagram

Canonical sources for system boundaries and interactions:
- `docs/modules/identity-auth/identity-account-management.md`
- `docs/modules/authorization-admin-controls/admin-break-glass.md`
- `docs/integrations/integrations-systems.md`
- `docs/integrations/donor-drive-api.md`
- `docs/policies/notifications.md`
- `docs/policies/audit-logging.md`
- `docs/ui-surfaces/index.md`

```mermaid
flowchart LR
    Visitor[Anonymous visitor]
    User[Authenticated user bidder winner]
    Admin[Admin operator]

    IdP[Hosted identity provider]
    DonorDrive[DonorDrive platform]
    Notify[Notification delivery service]

    System[Runkle Charity Auction Platform]

    Visitor -->|Browse public pages and listings| System
    Visitor -->|Start sign in flow| System

    User -->|Place bid • retract bid • view status • submit donation evidence| System
    Admin -->|Manage events listings • review authorization • execute break glass commands| System

    System -->|OIDC OAuth authorization redirect| IdP
    IdP -->|Identity claims and tokens| System
    System -->|Logout and session termination requests| IdP

    System -->|Lookup and validate donation records| DonorDrive
    DonorDrive -->|Donation record metadata and match outcomes| System

    System -->|Send event and decision notifications| Notify
    Notify -->|Delivery outcomes and optional webhook callbacks| System
```

### Diagram notes
- The platform is the system boundary. Internal objects such as `AuctionEvent`, `Bid`, `DonationAuthorization`, and `Donation` are intentionally excluded from context scope.
- Authentication is delegated to a hosted identity provider. The platform does not store user passwords.
- Donation verification depends on external donation records from DonorDrive and may drive `Donation` lifecycle outcomes.
- Notification delivery is modeled as an external dependency with optional callback flow for delivery reconciliation.