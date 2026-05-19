## AuctionListing lifecycle

Canonical object hub: [AuctionListing](index.md)

### Source-of-truth

- `listing_status` is the source of truth for listing lifecycle and public listing visibility.
- Listing states are separate from event states.

### Listing statuses (canonical behavior)

- `DRAFT`
  - Only visible to admins with sufficient privileges.
  - Not eligible to have auction events created.
- `PUBLISHED`
  - Publicly visible.
  - Eligible for event creation if not locked by event state.
- `ARCHIVED`
  - Intentional historical retention.
  - Not public or searchable.
  - Visible in normal admin views.
  - Not eligible for new event creation.
  - Restorable only by explicit admin action.
- `DELETED`
  - Soft delete state (record retained).
  - Only visible to admins with sufficient privileges.
  - Hidden from normal admin workflows unless “show deleted” is enabled.
  - Not eligible to have auction events created.
  - Used for records that should not participate in normal workflows.

### Related canonical references

- [AuctionListing event-linking](event-linking.md)
- [UI surfaces → Visibility rules](../../ui-surfaces/visibility-rules.md)
- [Canonical enums](../../reference/canonical-enums.md)