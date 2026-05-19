## Elevated admin actions

Canonical object hub: [User](index.md)

### What belongs here

- Role-scoped elevated actions that are executed by user actors with admin privileges.
- User/admin constraints that affect how elevated actions can be performed.

### Core elevated actions (high level)

- Manage user status transitions (suspend/ban/re-enable).
- Invalidate/retract bids via administrative action.
- Execute listing/event administration commands.
- Manage donation authorization decisions.
- Manage admin users and roles (`SUPER_ADMIN` only).

### Guardrails

- Elevated actions must respect assigned roles and role-union semantics.
- Break-glass controls (reason, confirmation, audit logging) apply to sensitive override actions.
- Detailed command taxonomy and preconditions are canonical in policy/API docs.

### Canonical references

- Policy: [Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md)
- Policy: [Audit logging](../../policies/audit-logging.md)
- API contract: [Admin event commands](../../api/admin-event-commands.md)
- Operation-level permissions: [Role-permission matrix](../../modules/authorization-admin-controls/role-permission-matrix.md)
