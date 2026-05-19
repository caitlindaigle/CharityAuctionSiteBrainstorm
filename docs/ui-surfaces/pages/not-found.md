## Not found (page contract)

### Canonical references

- Visibility posture: [Visibility rules](../visibility-rules.md)
- Permission posture: [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Purpose

- Provide a global 404-style page for routes/resources that do not exist.

### Visible sections/data

- User-safe message that the requested page/resource was not found.
- Primary navigation back to public entry points.

### Role-specific differences

- Public users: see standard not-found message and public navigation links.
- Authenticated users: same baseline content plus shortcut to [User profile](user-profile.md).
- Admin users: may also see shortcut links to admin views.

### Actions/navigation

- Navigate to [Home](home.md), [Auction Gallery](auction-gallery.md), or [Listings Gallery](listings-gallery.md).
- Admin shortcut links to [Items management](../admin/items-management.md) when permitted.

### Empty/loading/error states

- No loading state required for static route misses.
- Error fallback when route-classification lookup itself fails.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior: [Visibility rules](../visibility-rules.md)
