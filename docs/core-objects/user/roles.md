## User roles

Canonical object hub: [User](index.md)

### Role model

- A user can have multiple roles.
- Effective administrative capability is the union of all assigned roles.

### Canonical role set

- `USER`
  - Base authenticated non-admin role.
  - Can use baseline user capabilities (browse, bid if eligible, manage own profile data).
  - Does not grant elevated administrative capabilities.

- `SUPER_ADMIN`
  - Has all abilities.
  - Can manage admin users and super-admin assignments.
- `ADMIN`
  - Has most operational abilities.
  - Cannot manage `ADMIN` or `SUPER_ADMIN` users.
- `LISTING_MANAGER`
  - Can manage listings.
  - Can see non-public listings.
- `EVENT_MANAGER`
  - Can manage events.
  - Can see non-public events.
- `DONATION_MANAGER`
  - Can manage donation authorizations.
  - Can see user donation evidence.
- `FULFILLMENT_MANAGER`
  - Can manage shipping fulfillment.
  - Can see user shipping addresses.

### Canonical references

- Operation-level permissions: [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)
- Elevated actions governance: [Elevated admin actions](elevated-admin-actions.md)
