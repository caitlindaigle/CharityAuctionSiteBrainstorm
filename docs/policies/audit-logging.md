## Audit logging

### Core policy

- Audit records are append-only and must not be edited or deleted through normal application workflows.
- Admin decisions and sensitive actions must be logged, including:
    - Donation authorization decisions
    - Bid retractions and invalidations
    - Time edits and pauses
    - User bans/suspensions
    - Address access
    - Evidence uploads/clears
    - Winner recomputation caused by eligibility changes

### Minimum audit record schema (v1)

- audit_id
- timestamp (server time)
- actor_type (`ActorType`)
- actor_user_id, actor_admin_id, or system identifier as applicable
- action_type (`AuditActionType`)
- action_risk_level (`ActionRiskLevel`)
- target identifiers (fundraising_event_id, listing_id, event_id, bid_id, user_id, authorization_id as applicable)
- old_state → new_state (where applicable)
- reason (required for break-glass actions; optional for standard actions)
- metadata (e.g., old_end_time/new_end_time; preserved_bids flag; winner_bid_id changes; authorization window reset cause)

- Data retention requirements are defined in [Data retention](data-retention.md).