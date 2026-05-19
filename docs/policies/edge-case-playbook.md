## Edge-case playbook

Operational playbook for high-risk scenarios where admins need clear handling guidance.

### No eligible bids when auction closes

- Result: winner and runner-up are both null.
- Action: notify admins; keep event in `CLOSED`; decide whether to restart event.
- Required audit: winner recomputation outcome with null winner metadata.

### Donation arrives after authorization window expiry

- Result: authorization is already `EXPIRED` unless manually changed.
- Action: admin evaluates evidence/donation timing and may use approved fallback/restart controls.
- Required audit: decision reason and selected action.

### External donation API unavailable

- Result: automated lookup cannot complete.
- Action: keep event in `CLOSED`; allow evidence-assisted manual review until service restored.
- Required audit: outage-impacted decision or deferral.

### Evidence malware scan fails

- Result: evidence is not accepted as trusted attachment.
- Action: block file from normal display, notify uploading user/admin, request alternate evidence path.
- Required audit: failed scan and any subsequent evidence-clear/upload actions.
