## DonationAuthorization

### What this is

A child process record of `AuctionEvent` representing verification that a winning bid has been matched by a qualifying external donation, allowing the event to proceed toward fulfillment.

### Core rules

- A `DonationAuthorization` belongs to exactly one `AuctionEvent`.
- A `DonationAuthorization` is created when an event enters `CLOSED`.
- If the winner changes while the event is in `CLOSED`, the authorization window resets and the current authorization record must reflect the new winner or a new authorization record must be created.
- A `DonationAuthorization` may reference zero, one, or multiple `Donation` records.
  - Manual email path: authorization may complete with zero linked `Donation` objects.
  - Fast-path evidence upload path: a `Donation` object is created and associated to the active authorization.
- Source-of-truth:
    - `DonationAuthorization` is a child process record of `AuctionEvent`.
    - `DonationAuthorization.authorization_status` is the source of truth for the donation authorization process.
    - `Donation.status` is the source of truth for donation-record lifecycle (captured/matched/rejected/voided), not authorization outcome.
    - `AuctionEvent.event_status = DONATION_CONFIRMED` reflects the event lifecycle result of an authorized donation, but the authorization record remains the source of truth for authorization details.
    - `current_authorization_id`, if stored on `AuctionEvent`, is a denormalized convenience pointer to the active/current authorization record.

### Status model

- `PENDING`: Waiting for admin review / qualifying donation.
- `AUTHORIZED`: Admin confirmed the donation.
- `REJECTED`: Admin determined the donation does not qualify.
- `EXPIRED`: Authorization window ended without successful authorization.
- `REVERTED`: A prior authorization was reversed via break-glass action.

### Decision options (admin actions)

- Canonical admin command/action taxonomy is defined in [Admin controls & break-glass actions](../../modules/authorization-admin-controls/admin-break-glass.md).
- Winner fallback behavior and recomputation side effects are canonical in [Winner selection](../bid/winner-selection.md).
- Donation object lifecycle is canonical in [Donation lifecycle](lifecycle.md).

### “Matched pledge” criteria

- donation ≥ winning bid
- donation made within a window of auction end through end of authorization window
- identity correlation (v1)
    - Optional fast-path: receipt uploaded (evidence attachment), used to speed admin review. This path creates a `Donation` object.
    - Canonical matching: match the winning bidder’s email to donation identity signals in Extra Life / DonorDrive results.
    - An admin may authorize without evidence attached; this must be recorded in the audit trail (reason optional unless break-glass policy requires it).

### Data handling stance (explicit)

- We do not store payment details.
- We may store normalized external donation references on `Donation` (for example `source_donation_id`) for verification traceability.

- Retention requirements are defined in [Data retention](../../policies/data-retention.md).

### Evidence privacy & handling

- Evidence uploads are private.
- Evidence is visible only to authorized admins and the uploading user.
- Evidence files require malware scanning if feasible.
- Evidence file URLs must be signed/temporary, not public.
- Evidence retention period must be defined.

### Edge cases

- Canonical operational handling for high-risk scenarios is defined in [Edge-case playbook](../../policies/edge-case-playbook.md).
- Object-level invariant: if winner evidence is removed, authorization status does not automatically change; evidence mutation must be audited.

### Data model (fields)

- event_id
- winning_bid_id
- authorization_status
- authorization_window_start
- authorization_window_end
- decision
- admin_notes
- donation_ids (0..n references to `Donation` records)
- evidence_ids (legacy/convenience evidence pointers; canonical donation evidence belongs on `Donation`)

### Interfaces / surfaces

- Admin action on events in `CLOSED` (Items management: Events view)
- Evidence upload surface for winning bidder (listing page)
