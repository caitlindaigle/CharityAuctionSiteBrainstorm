## Listings gallery (page contract)

### Canonical references

- Visibility source of truth: [Visibility rules](../visibility-rules.md)
- Listing semantics: [AuctionListing](../../core-objects/auction-listing/index.md)

### Purpose

- Browse all publicly visible `PUBLISHED` listings, including listings without a currently active event.

### Visible sections/data

- Gallery of `PUBLISHED` listings with summary metadata.
- Search input for listing discovery.
- Sort controls (at minimum listing status and recency).

### Role-specific differences

- Publicly viewable by anonymous and authenticated non-admin users.
- Admins may access additional management surfaces through separate admin navigation.

### Actions/navigation

- Open listing detail: [Auction listing](auction-listing.md).

### Empty/loading/error states

- Empty state: “No published listings available.”
- Loading state while fetching listings.
- Error state for fetch/search failures with retry action.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior: [Visibility rules](../visibility-rules.md)
