## Donation

### What this is

A core-object hub for donation records referenced from an external fundraising platform (DonorDrive/Extra Life). This application does not process payments, but it tracks donation records used for winner verification and authorization workflows.

### Scope boundaries (canonical)

- This page is the `Donation` object hub: use it first for donation semantics and donation interactions.
- `Donation` represents external donation facts (for example DonorDrive `donationID`, amount, donor identity signals, and created timestamp).
- `Donation` does **not** store payment method details.
- `DonationAuthorization` remains the source of truth for authorization outcomes; `Donation` is supporting evidence/match context.

### Canonical sections

- [Donation lifecycle](lifecycle.md)
- [DonationAuthorization](donation-authorization.md)
- [DonorDrive donation reference](../../integrations/donor-drive-api.md)

### Interaction map (Donation with other core objects)

- `Donation` <-> `DonationAuthorization`
  - One `DonationAuthorization` may reference zero, one, or multiple `Donation` records (edge-case retries/replacements).
  - Path behavior:
    - Manual email + admin review may authorize without creating a `Donation` object.
    - Fast-path evidence upload creates a `Donation` object and associates it to the authorization.
  - Canonical references: [DonationAuthorization](donation-authorization.md), [Donation lifecycle](lifecycle.md).
- `Donation` <-> `AuctionEvent`
  - Donation matching is evaluated against the current winning bid for an event in/after `CLOSED`.
  - Canonical references: [AuctionEvent](../auction-event/index.md), [DonationAuthorization](donation-authorization.md).
- `Donation` <-> `Bid`
  - Donation amount/timing/match signals are compared against winner bid requirements.
  - Canonical references: [Winner selection](../bid/winner-selection.md), [DonationAuthorization](donation-authorization.md).
- `Donation` <-> `User`
  - Winning users can submit fast-path donation evidence that results in a `Donation` record.
  - Canonical references: [User permissions](../user/permissions.md), [Auction listing page](../../ui-surfaces/pages/auction-listing.md).
- `Donation` <-> interfaces
  - External source contract: [DonorDrive API reference](../../integrations/donor-drive-api.md).
  - Surface/API contracts: [UI → Auction listing page](../../ui-surfaces/pages/auction-listing.md), [API → Admin event commands](../../api/admin-event-commands.md).

### State classifications

- Canonical `DonationStatus` lifecycle is defined in [Donation lifecycle](lifecycle.md).
- `DonationAuthorization.authorization_status` is still canonical for winner authorization outcome in [DonationAuthorization](donation-authorization.md).

### Data model (fields)

- donation_id (internal object identifier)
- status
- source_system (`DONORDRIVE` in v1)
- source_event_id (external event identifier)
- source_donation_id (external donation identifier)
- source_donor_id (optional)
- amount
- donated_at
- donor_email_hash (optional, derived/minimized)
- donor_display_name (optional)
- evidence_ids (optional)
- created_by_user_id (optional; present for fast-path submission flow)
- created_at
- updated_at

### Interfaces / surfaces

- Fast-path winner evidence upload on [UI → Auction listing page](../../ui-surfaces/pages/auction-listing.md)
- Admin review/authorization flow in [UI → Admin events view](../../ui-surfaces/admin/events-view.md)
- External donation ingestion/matching via [DonorDrive API reference](../../integrations/donor-drive-api.md)
