## Winner selection

Canonical object hub: [Bid](index.md)

### Ordering

- Highest bid wins.
- Use a server-assigned monotonic sequence per event (`bid_sequence`) as the tie-breaker (lowest `bid_sequence` wins ties).

### Winner selection algorithm (canonical)

1. Define eligible bids as bids that are:
   - `ACTIVE`
   - Not `SUPERSEDED`
   - Not `RETRACTED`
   - Not `INVALIDATED`
   - Not placed by a banned/disabled user at time of evaluation
2. Sort eligible bids by:
   - amount descending
   - `bid_sequence` ascending (server-assigned monotonic sequence per event)
3. Winner = first bid in sorted list, or null if none.
4. Runner-up = second bid in sorted list, or null if none.
5. If the winner changes while the event is in `CLOSED`, reset the donation authorization window.

### Winner recomputation triggers (canonical)

Recompute winner + runner-up and apply any required side effects whenever any of the following occurs:

- A bid is placed
- A bid is superseded by a newer bid from the same user
- A bid is retracted by a user or admin
- A bid is invalidated by an admin
- A user is banned/suspended or re-enabled, and eligibility of their bids changes
- Bidding closes because the timer reaches 0 or an admin ends auction
- An admin triggers “fall back to runner-up / next eligible bid”
- Immediately before donation authorization to ensure the provisional winner is still eligible

### Winner fallback and edge cases

- If there is no runner-up or all bids become ineligible, notify admins.
- If the runner-up is banned/suspended, selection must skip that user and choose the next highest eligible bid.
- This system does not currently use validity thresholds beyond eligibility/status rules. If thresholds are added later, winner selection must include them.
- If the winner uploads evidence and later retracts their bid:
  - Notify the admin that the bid was retracted.
  - Recompute winner and runner-up.
