## User

### What this is

A system account actor that can bid, manage their profile data, and (optionally) hold one or more elevated administrative roles.

### Scope boundaries (canonical)

- This page is the User object hub: use it first to navigate user/account semantics and user interactions with other core objects.
- Canonical user status semantics live here and in [Roles](roles.md) and [Permissions](permissions.md).
- Elevated/admin override actions are tracked canonically in [Elevated admin actions](elevated-admin-actions.md) and policy docs.

### Canonical sections

- [Roles](roles.md)
- [Permissions](permissions.md)
- [Elevated admin actions](elevated-admin-actions.md)

### Interaction map (User with other core objects)

- `User` <-> `Bid`
  - `Bid.user_id` ties bids to a single user account.
  - User status and permissions can affect bid placement/retraction eligibility.
  - Canonical references: [Bid](../bid/index.md), [Permissions](permissions.md).
- `User` <-> `DonationAuthorization`
  - Winner/provisional-winner users may upload donation evidence.
  - Canonical references: [DonationAuthorization](../donation/donation-authorization.md), [Permissions](permissions.md).
- `User` <-> `AuctionEvent`
  - Elevated roles can execute admin event commands under role and break-glass constraints.
  - Canonical references: [AuctionEvent](../auction-event/index.md), [Elevated admin actions](elevated-admin-actions.md).
- `User` <-> interfaces
  - Identity and account policy: [Identity & account management](../../modules/identity-auth/identity-account-management.md).
  - Role operation matrix: [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md).
  - User surface contract: [UI → User profile](../../ui-surfaces/pages/user-profile.md).

### State classifications

- `ACTIVE`: Normal account with baseline user capabilities.
- `DISABLED`: Account disabled, possibly reversible.
- `SUSPENDED`: Temporarily restricted from bidding.
- `BANNED`: Permanently restricted from bidding.
- `DELETED`: Soft-deleted/deactivated account record.

### Data model (fields)

- user_id
- user_status
- roles (set)
- email
- username
- shipping_address (optional)
- identity_provider_subject_id (optional)

### Interfaces / surfaces

- User account/profile surface: [UI → User profile](../../ui-surfaces/pages/user-profile.md)
- User bidding contract: [API → User bidding](../../api/user-bidding.md)
- Admin command contract: [API → Admin event commands](../../api/admin-event-commands.md)
