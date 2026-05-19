## Admin controls & break-glass actions (policy)

### Design goal

Minimize “manual corrections” by favoring a small set of intent-based admin actions that are hard to misuse under livestream pressure.

### Standard vs break-glass

- Standard actions: the primary UI controls; safe and commonly used during the event.
- Break-glass actions: rare overrides that can change historical outcomes or invalidate expectations; these must:
    - Require explicit confirmation with consequence-focused copy
    - Require a “reason” text field
    - Be appended to the audit trail
    - Show an admin-visible banner on the event indicating the override occurred

### Canonical event/admin command taxonomy

This is the canonical action taxonomy for event management behavior in v1. UI surfaces and object pages should link here instead of duplicating full command lists.

#### Standard actions

- Start auction (`SCHEDULED` -> `OPEN`)
- End auction (`OPEN` -> `CLOSED`)
- Cancel auction (`SCHEDULED`/`OPEN` -> `CANCELLED`)
- Restart auction (`CLOSED` -> `OPEN`; resets bids/replaces current event according to restart policy)
- Fall back to runner-up / next eligible bid (`CLOSED` -> `CLOSED`; may change winner)
- Mark donation authorized (`CLOSED` -> `DONATION_CONFIRMED`)
- Mark shipped/complete (`DONATION_CONFIRMED` -> `FULFILLED`)
- Extend authorization window (`CLOSED`; one-time/limited)

#### Break-glass actions

- Revert donation authorization (`DONATION_CONFIRMED` -> `CLOSED`)
- Shorten bidding by X minutes (`OPEN`)
- Set exact bidding end time (`OPEN`)
