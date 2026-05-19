## User profile (page contract)

### Canonical references

- User object semantics: [User](../../core-objects/user/index.md)
- Permission semantics: [User permissions](../../core-objects/user/permissions.md)
- Identity/account module: [Identity & account management](../../modules/identity-auth/identity-account-management.md)

### Purpose

- Show and manage profile/account data for the current authenticated user.

### Visible sections/data

- Account identity summary.
- Contact/profile details as permitted by role and ownership.
- Shipping address details required for bidding eligibility.

### Role-specific differences

- Active user: can view/edit own allowed profile fields.
- Admin with sufficient role: may view user profile context according to permission policy.
- Non-authenticated users: redirected to [Login](login.md).

### Actions/navigation

- Save allowed profile edits.
- Navigate to auction surfaces ([Auction Gallery](auction-gallery.md), [Listings Gallery](listings-gallery.md)).

### Empty/loading/error states

- Loading state while profile data is fetched.
- Validation/error state when profile updates fail.
- Access-denied state when actor lacks permission.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
