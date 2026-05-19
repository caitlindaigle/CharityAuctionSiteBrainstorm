## Home (page contract)

### Canonical references

- Auction/event visibility behavior: [Visibility rules](../visibility-rules.md)
- Identity/session behavior: [Identity & account management](../../modules/identity-auth/identity-account-management.md)
- Role-conditioned access posture: [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)

### Purpose

- Introduce the fundraiser-auction concept and participation flow.
- Provide clear routing to active auctions, listing browsing, and account entry surfaces.

### Visible sections/data

- Short project intro and participation overview.
- Primary navigation links: Auction Gallery, Listings Gallery, Login/Profile.
- Status/announcement area for major event-wide notices.

### Role-specific differences

- Anonymous users: see public navigation and login call-to-action.
- Logged-in users: see profile shortcut and participation reminders.
- Admin users: may see shortcut links to admin surfaces based on role permissions.

### Actions/navigation

- Go to [Auction Gallery](auction-gallery.md).
- Go to [Listings Gallery](listings-gallery.md).
- Go to [Login](login.md) or [User profile](user-profile.md) based on session state.

### Empty/loading/error states

- Optional loading state while homepage announcement content is fetched.
- Error fallback when announcement/status content fails to load; navigation remains available.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior: [Visibility rules](../visibility-rules.md)
