## Donation lifecycle

Canonical object hub: [Donation](index.md)

### What this governs

- This page defines `Donation.status` progression and object-level invariants.
- `DonationAuthorization.authorization_status` remains canonical for winner authorization outcomes.

### Lifecycle states

- `CAPTURED`
  - Donation record has been captured from source data (fast-path evidence flow and/or DonorDrive match query).
  - Initial state for newly created `Donation` objects.
- `MATCHED`
  - Donation record is matched to the current authorization context (winner/event/window criteria).
  - Multiple donation records may be matched to a single authorization in edge cases.
- `UNMATCHED`
  - Donation exists but cannot currently be matched to active authorization criteria.
- `REJECTED`
  - Donation record was reviewed and explicitly rejected as non-qualifying for authorization purposes.
- `VOIDED`
  - Donation record is no longer actionable (for example duplicate/replaced/incorrect linkage), retained for audit traceability.

### Transition guidance

- `CAPTURED` -> `MATCHED`
  - Matching criteria align with active authorization context (winner identity signal, amount threshold, and window constraints).
- `CAPTURED` -> `UNMATCHED`
  - Donation is captured but does not yet satisfy match criteria.
- `MATCHED` -> `VOIDED`
  - Record superseded or invalidated by later review.
- `UNMATCHED` -> `MATCHED`
  - Later data/review resolves match criteria.
- `MATCHED|UNMATCHED|CAPTURED` -> `REJECTED`
  - Admin review determines donation should not be considered qualifying.

### Object-level invariants

- A `Donation` may exist without any linked authorization context.
- A `DonationAuthorization` may be `AUTHORIZED` with no linked `Donation` object in the manual-email path.
- Association direction is authorization-centric:
  - `DonationAuthorization` references `Donation` records.
  - `Donation` does not need an `authorization_id` field.
- All status changes and linkage mutations must be auditable under [Audit logging](../../policies/audit-logging.md).

### Related canonical references

- [DonationAuthorization](donation-authorization.md)
- [Winner selection](../bid/winner-selection.md)
- [Data retention](../../policies/data-retention.md)
