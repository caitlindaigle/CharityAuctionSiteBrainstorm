## Login (page contract)

### Canonical references

- Identity/authentication module: [Identity & account management](../../modules/identity-auth/identity-account-management.md)
- Provider selection/tradeoffs: [Identity provider evaluation](../../../../../.config/JetBrains/IntelliJIdea2026.1/scratches/FundraisingLivestreamListingApp/identity-provider-evaluation.md)

### Purpose

- Provide an entry point for authentication via hosted identity provider (IdP).

### Visible sections/data

- Login call-to-action button(s) for hosted IdP sign-in.
- Optional explanatory text describing external authentication provider usage.
- Error banner area for callback/session failures.

### Role-specific differences

- Anonymous users: see login entry actions only.
- Authenticated users: login page should redirect to [User profile](user-profile.md) or previous target.

### Actions/navigation

- Unauthenticated users choosing “Login” are redirected to the configured hosted IdP experience.
- Successful IdP callback returns users to their intended destination (or [Home](home.md) when no return target exists).
- Failed/cancelled callback returns users to Login with a user-safe error message.
- Logout terminates local session and invokes IdP logout where configured.

### Interaction states (optional)

- `Idle`: login call-to-action visible.
- `Redirecting`: temporary loading state while leaving for IdP.
- `CallbackError`: return state with user-safe error messaging.

### Empty/loading/error states

- Loading state while redirecting to IdP.
- Error state for callback failure, expired/invalid state token, or denied access.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
