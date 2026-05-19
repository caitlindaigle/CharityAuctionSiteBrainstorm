## User permissions

Canonical object hub: [User](index.md)

### Baseline user capabilities

- Browse gallery and listings.
- Place/retract bids if eligible.
- Upload receipt evidence if they are the provisional winner/winner.
- Edit profile fields permitted by product surface contracts.

### Administrative capabilities (high level)

- Create/modify auction listings.
- Create/manage auction events (start, stop, cancel, pause, time edits).
- View bid history.
- Invalidate bids.
- Ban/suspend users.
- Manage donation authorization decisions.
- View shipping addresses (role-constrained).
- Leave internal notes per listing/event.
- View audit trail.

### Privacy-constrained permissions

- Only these roles can view other users' shipping addresses:
  - `SUPER_ADMIN`
  - `ADMIN`
  - `FULFILLMENT_MANAGER`
- Address access is audited.
- Users can edit their own address.
- Address retention is defined in [Data retention](../../policies/data-retention.md).

### Eligibility requirements

- Email verification required before bidding.
- Shipping address required before bidding.

### Canonical references

- Operation-level matrix: [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)
- Break-glass governance for elevated actions: [Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)
