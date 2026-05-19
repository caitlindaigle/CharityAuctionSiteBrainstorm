## FundraisingEvent

### What this is

A top-level entity representing a single annual 24-hour charity livestream instance, such as “Extra Life 2026.” It defines global configuration for all listings/events that run under it.

### Scope boundaries (canonical)

- This page is the FundraisingEvent object hub: use it first to navigate fundraising-event rules and interactions.
- Canonical fundraising-event behavior lives on this page and in linked policy/reference docs.
- API/UI/reference pages may describe contracts and surfaces, but should link back to this object hub for fundraising-event semantics.

### Canonical sections

- [Data contract conventions](../../reference/data-contract-conventions.md)
- [Canonical enums](../../reference/canonical-enums.md)
- [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Interaction map (FundraisingEvent with other core objects)

- `FundraisingEvent` <-> `AuctionListing`
  - Listings are scoped to a fundraising event and inherit fundraising-level defaults where applicable.
  - Canonical references: [AuctionListing](../auction-listing/index.md), [UI → Listings gallery](../../ui-surfaces/pages/listings-gallery.md).
- `FundraisingEvent` <-> `AuctionEvent`
  - Auction events run under listings that are part of the fundraising event context.
  - Fundraising-level defaults (for example authorization-window duration and baseline increment) provide event/listing initialization policy.
  - Canonical references: [AuctionEvent](../auction-event/index.md), [Key decisions](../../project/key-decisions.md).
- `FundraisingEvent` <-> `User`
  - Admin roster/provenance and operational control posture are governed by user roles/permissions.
  - Canonical references: [User](../user/index.md), [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md).
- `FundraisingEvent` <-> interfaces
  - Primary user/admin surfaces: [UI → Auction gallery](../../ui-surfaces/pages/auction-gallery.md), [UI → Listings gallery](../../ui-surfaces/pages/listings-gallery.md), [UI → Admin items management](../../ui-surfaces/admin/items-management.md).
  - Command-level behavior references: [API → Admin event commands](../../api/admin-event-commands.md).

### State classifications

- Canonical fundraising-event lifecycle posture is represented by `fundraising_event_status` in [Canonical enums](../../reference/canonical-enums.md).
- Cross-surface visibility behavior is defined in [UI surfaces → Visibility rules](../../ui-surfaces/visibility-rules.md).
- Decision-controlled defaults and thresholds are tracked in [Key decisions](../../project/key-decisions.md).

### Data model (fields)

- fundraising_event_id
- name
- fundraising_event_status
- start_time (optional)
- end_time (optional)
- default_authorization_window_duration (default: 1 hour)
- default_bid_increment (default: $1)
- high_volume_bid_retraction_threshold (default: 10)

### Interfaces / surfaces

- Appears as:
    - Auction/listings gallery context for the active fundraising period
    - Admin “Items management” operational context