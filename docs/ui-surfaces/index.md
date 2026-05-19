## UI surfaces (pages & admin views)

This section is split into focused pages so `planning.md` can remain an index/cross-cutting policy document.

### Canonical boundaries

- UI surface docs define page/view contracts (what users/admins can see and do).
- Object lifecycle/state semantics remain canonical in `docs/core-objects/*`.
- Interface command semantics remain canonical in `docs/api/*`.
- Identity/authentication flow semantics remain canonical in `docs/modules/identity-auth/*`.

### Page contract template (minimum)

When adding or updating a UI page/admin view, include at least:

- Purpose
- Visible sections/data
- Role-specific differences
- Actions/navigation
- Empty/loading/error states
- Canonical references (core objects/API/modules as needed)

### Shared UI policy

- [Visibility rules (v1)](visibility-rules.md)
- [Page/view contract template](page-contract-template.md)

### Pages

- [Home](pages/home.md)
- [Auction Gallery](pages/auction-gallery.md)
- [Listings Gallery](pages/listings-gallery.md)
- [Auction listing](pages/auction-listing.md)
- [Bidding](pages/bidding.md)
- [Donation status](pages/donation-status.md)
- [Invalid listing page](pages/invalid-listing-page.md)
- [Not found](pages/not-found.md)
- [Forbidden](pages/forbidden.md)
- [User profile](pages/user-profile.md)
- [Login](pages/login.md)

### Admin views

- [Items management](admin/items-management.md)
  - [Listings view](admin/listings-view.md)
  - [Events view](admin/events-view.md)
  - [Donation authorizations view](admin/donation-authorizations-view.md)