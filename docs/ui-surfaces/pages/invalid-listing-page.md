## Invalid listing page (page contract)

### Canonical references

- Visibility source of truth: [Visibility rules](../visibility-rules.md)
- Listing semantics: [AuctionListing](../../core-objects/auction-listing/index.md)
- Event semantics: [AuctionEvent](../../core-objects/auction-event/index.md)

### Purpose

- Provide a safe terminal UI for listing/event URLs that are not viewable for the current actor.

### Visible sections/data

- User-safe invalid/unavailable message.
- Primary return navigation to public gallery surfaces.

### Role-specific differences

- Public/non-admin users: redirected here when requesting non-viewable listing/event states.
- Admin users with sufficient role may still access admin-permitted listing/event history views.

### Actions/navigation

- Return to [Auction Gallery](auction-gallery.md) or [Listings Gallery](listings-gallery.md).

### Empty/loading/error states

- Optional loading state while validating listing/event visibility.
- Error fallback if visibility lookup fails.

### Canonical boundaries reminder

- UI docs: surface behavior and affordances.
- Core objects: lifecycle, state, and invariants.
- API docs: command, preconditions, responses/errors.
- Modules/policies: cross-cutting operational rules.

### Navigation/canonical references

- Parent/index surface: [UI surfaces index](../index.md)
- Shared visibility behavior: [Visibility rules](../visibility-rules.md)
