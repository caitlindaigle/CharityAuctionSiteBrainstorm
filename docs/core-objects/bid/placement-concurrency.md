## Bid placement concurrency

Canonical object hub: [Bid](index.md)

Bid placement must be transactional:

1. Lock/read the current highest eligible bid for the event.
2. Validate that the event is `OPEN`.
3. Validate user eligibility.
4. Validate bid amount is at least current highest eligible bid + configured increment.
5. Supersede previous `ACTIVE` bid(s) by the same user for the same event.
6. Insert the new bid with the next event-scoped `bid_sequence`.
7. Recompute winner and runner-up.
8. Commit atomically.

If any step fails, bid placement must fail without partially updating bid status, winner fields, or audit state.
