## System domain model diagram

Canonical sources for object semantics and states:
- `docs/core-objects/fundraising-event/fundraising-event.md`
- `docs/core-objects/auction-listing/index.md`
- `docs/core-objects/auction-event/index.md`
- `docs/core-objects/bid/index.md`
- `docs/core-objects/donation/index.md`
- `docs/core-objects/donation/donation-authorization.md`
- `docs/core-objects/user/index.md`
- `docs/reference/canonical-enums.md`

```mermaid
classDiagram
    direction LR

    class FundraisingEvent {
      +id
      +status
      +default_authorization_window_duration
      +default_bid_increment
      +high_volume_bid_retraction_threshold
    }

    class AuctionListing {
      +id
      +status
      +fundraising_event_id
      +current_event_id
      +winner_bid_id
      +title
      +starting_bid
    }

    class AuctionEvent {
      +id
      +status
      +listing_id
      +start_time
      +end_time
      +authorization_window_start
      +authorization_window_end
    }

    class Bid {
      +id
      +status
      +event_id
      +listing_id
      +bidder_user_id
      +amount
      +placed_at
      +retracted_at
    }

    class DonationAuthorization {
      +id
      +authorization_status
      +event_id
      +listing_id
      +winning_bid_id
      +winning_user_id
      +donation_ids
      +authorization_window_start
      +authorization_window_end
      +authorized_at
      +authorized_by_user_id
      +decision_reason
    }

    class Donation {
      +id
      +status
      +event_id
      +listing_id
      +winning_bid_id
      +submitted_by_user_id
      +external_donation_id
      +external_donor_email_hash
      +donation_amount
      +donation_timestamp
      +created_at
      +updated_at
    }

    class User {
      +id
      +status
      +role
      +identity_provider_subject
      +display_name
      +email
    }

    class AuditLogEntry {
      +id
      +action_type
      +actor_type
      +actor_user_id
      +target_type
      +target_id
      +risk_level
      +reason
      +created_at
    }

    class IdentityAccount {
      +provider_name
      +provider_subject
      +tenant_id
      +linked_at
    }

    FundraisingEvent "1" --> "0..*" AuctionListing : owns
    FundraisingEvent "1" --> "0..*" AuctionEvent : configures_defaults_for

    AuctionListing "1" --> "0..*" AuctionEvent : scheduled_as
    AuctionListing "1" --> "0..*" Bid : receives
    AuctionListing "0..1" --> "1" Bid : winner_bid

    AuctionEvent "1" --> "1" AuctionListing : runs_for
    AuctionEvent "1" --> "0..*" Bid : accepts
    AuctionEvent "1" --> "0..1" DonationAuthorization : opens_window

    Bid "0..*" --> "1" User : placed_by

    DonationAuthorization "1" --> "1" Bid : authorizes_winning_bid
    DonationAuthorization "1" --> "1" User : winner_user
    DonationAuthorization "0..1" --> "1" User : authorized_by_admin
    DonationAuthorization "1" --> "0..*" Donation : links_donations

    Donation "0..*" --> "1" User : submitted_by

    User "1" --> "0..1" IdentityAccount : federated_identity

    AuditLogEntry "0..*" --> "0..1" User : actor
    AuditLogEntry "0..*" --> "0..1" AuctionEvent : target_event
    AuditLogEntry "0..*" --> "0..1" AuctionListing : target_listing
    AuditLogEntry "0..*" --> "0..1" Bid : target_bid
    AuditLogEntry "0..*" --> "0..1" DonationAuthorization : target_authorization
    AuditLogEntry "0..*" --> "0..1" Donation : target_donation
```

### Diagram notes
- `DonationAuthorization -> Donation` is `1 -> 0..*` to support both manual path and fast-path upload edge cases.
- `Donation` intentionally does not carry `authorization_id`; association is maintained from `DonationAuthorization` through `donation_ids`.
- Status values are canonicalized in `docs/reference/canonical-enums.md`.