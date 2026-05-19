## Forbidden (page contract)

### Canonical references

- [User permissions](../../core-objects/user/permissions.md)
- [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)
- [Identity/account management](../../modules/identity-auth/identity-account-management.md)

### Purpose

- Provide a global 403-style page for actors attempting to access resources they are not permitted to use.

### Visible sections/data

- User-safe access-denied message.
- High-level explanation that permission/role or ownership requirements were not met.
- Primary navigation back to safe destinations.

### Role-specific differences

- Non-authenticated users: may be redirected to [Login](login.md) before or instead of forbidden display.
- Authenticated non-privileged users: show access denied outcome with safe navigation.
- Admin users without required role/action permission: show denied outcome consistent with canonical permission matrix.

### Actions/navigation

- Navigate to [Home](home.md), [Auction gallery](auction-gallery.md), or [User profile](user-profile.md).
- Optional admin navigation shortcut to [Items management](../admin/items-management.md) only when actor is permitted.

### Empty/loading/error states

- Optional loading state while access policy decision is being evaluated.
- Error fallback when authorization check fails unexpectedly.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
