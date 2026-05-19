## Auction gallery (page contract)

### Canonical references

- [AuctionListing](../../core-objects/auction-listing/index.md)
- [AuctionEvent](../../core-objects/auction-event/index.md)
- [Visibility rules](../visibility-rules.md)

### Purpose

- Browse listings that currently have publicly viewable auction events.

### Visible sections/data

- Card/table collection of `PUBLISHED` listings with current event status in:
  - `OPEN`
  - `CLOSED`
  - `DONATION_CONFIRMED`
  - `FULFILLED`
- Search input for listing discovery.
- Sort controls (at minimum by event status and recency).

### Role-specific differences

- Publicly viewable by anonymous and authenticated non-admin users.
- Admins may have additional shortcuts/actions based on role permissions.

### Actions/navigation

- Open a listing by navigating to [Auction listing](auction-listing.md).

### Empty/loading/error states

- Empty state: “No active or recently completed auction events available.”
- Loading state while fetching gallery results.
- Error state for gallery-fetch failures with retry action.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior (if applicable): [Visibility rules](../visibility-rules.md)
