## Admin event commands contract (v1)

### Command execution rules

- Commands are intent-based; there is no freeform "set event state" operation.
- Every command must emit an audit record with actor, target, and reason (required for break-glass).
- Break-glass commands require confirmation and reason text.

### Supported command families

- Event lifecycle commands:
  - `START_BIDDING`, `END_BIDDING`, `CANCEL_EVENT`, `REOPEN_BIDDING`, `RESTART_EVENT`
- Donation lifecycle commands:
  - `AUTHORIZE_DONATION`, `REVERT_DONATION_AUTHORIZATION`, `EXTEND_AUTHORIZATION_WINDOW`
- Winner correction command:
  - `FALL_BACK_TO_RUNNER_UP`
- Time-control commands:
  - `EXTEND_BIDDING_TIME`, `SHORTEN_BIDDING_TIME`, `SET_BIDDING_END_TIME`

### Preconditions and error posture

- Lifecycle commands require event/listing preconditions consistent with current state; invalid transitions must return `INVALID_STATE_TRANSITION`.
- Break-glass commands must require reason text and confirmation; missing inputs must return `BREAK_GLASS_REQUIREMENTS_MISSING`.
- Authorization commands must validate winner/authorization context; mismatches must return `AUTHORIZATION_CONTEXT_INVALID`.
- Any command targeting a missing or inaccessible resource must return `TARGET_NOT_FOUND_OR_FORBIDDEN`.
- Concurrent command execution must reject stale/conflicting writes with `CONCURRENCY_CONFLICT`.

### Response and audit expectations

- Successful command execution returns updated event status and key derived fields impacted by the command.
- Every command emits an audit record with actor, command type, target identifiers, and metadata.
- Break-glass command audits must include reason text and before/after values for changed fields.

### Canonical references

- Command semantics and break-glass classification: [Admin controls & break-glass actions](../modules/authorization-admin-controls/admin-break-glass.md)
- Event transition semantics: [AuctionEvent lifecycle](../core-objects/auction-event/lifecycle.md)
- Data conventions: [Data contract conventions](../reference/data-contract-conventions.md)
