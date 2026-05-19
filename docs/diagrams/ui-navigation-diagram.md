## UI navigation diagrams

Canonical sources for UI navigation and route-level behavior:
- `docs/ui-surfaces/index.md`
- `docs/ui-surfaces/visibility-rules.md`
- `docs/ui-surfaces/pages/home.md`
- `docs/ui-surfaces/pages/auction-gallery.md`
- `docs/ui-surfaces/pages/listings-gallery.md`
- `docs/ui-surfaces/pages/auction-listing.md`
- `docs/ui-surfaces/pages/bidding.md`
- `docs/ui-surfaces/pages/donation-status.md`
- `docs/ui-surfaces/pages/user-profile.md`
- `docs/ui-surfaces/pages/login.md`
- `docs/ui-surfaces/pages/invalid-listing-page.md`
- `docs/ui-surfaces/pages/not-found.md`
- `docs/ui-surfaces/pages/forbidden.md`
- `docs/ui-surfaces/admin/items-management.md`
- `docs/ui-surfaces/admin/listings-view.md`
- `docs/ui-surfaces/admin/events-view.md`
- `docs/ui-surfaces/admin/donation-authorizations-view.md`

### Global route map

```mermaid
flowchart LR
    Home[Home]
    AuctionGallery[Auction Gallery]
    ListingsGallery[Listings Gallery]
    AuctionListing[Auction Listing]
    Bidding[Bidding Panel]
    DonationStatus[Donation Status]
    UserProfile[User Profile]
    Login[Login]

    ItemsMgmt[Admin Items Management]
    ListingsView[Admin Listings View]
    EventsView[Admin Events View]
    AuthzView[Admin Donation Authorizations View]

    InvalidListing[Invalid Listing]
    NotFound[Not Found]
    Forbidden[Forbidden]

    Home --> AuctionGallery
    Home --> ListingsGallery
    Home --> Login

    AuctionGallery --> AuctionListing
    ListingsGallery --> AuctionListing
    AuctionListing --> Bidding
    AuctionListing --> DonationStatus
    AuctionListing --> UserProfile

    Login --> AuctionListing
    Login --> UserProfile

    UserProfile --> DonationStatus
    DonationStatus --> AuctionListing

    ItemsMgmt --> ListingsView
    ItemsMgmt --> EventsView
    ItemsMgmt --> AuthzView

    AuctionListing --> InvalidListing
    AuctionGallery --> NotFound
    ListingsGallery --> NotFound
    AuctionListing --> NotFound
    Bidding --> Forbidden
    DonationStatus --> Forbidden
    ListingsView --> Forbidden
    EventsView --> Forbidden
    AuthzView --> Forbidden
```

### Visitor and authenticated-user navigation

```mermaid
flowchart TD
    Start([App entry]) --> Home[Home]
    Home --> AuctionGallery[Auction Gallery]
    Home --> ListingsGallery[Listings Gallery]

    AuctionGallery --> AuctionListing[Auction Listing]
    ListingsGallery --> AuctionListing

    AuctionListing -->|Not signed in and protected action| Login[Login]
    Login -->|Successful hosted IdP flow| ReturnToListing[Return to intended listing]
    ReturnToListing --> AuctionListing

    AuctionListing -->|Signed in and eligible| Bidding[Bidding]
    AuctionListing -->|Winner context| DonationStatus[Donation Status]
    AuctionListing -->|Profile access| UserProfile[User Profile]

    AuctionListing -->|Listing unavailable or not eligible for surface| InvalidListing[Invalid Listing]
    Home -->|Unknown route| NotFound[Not Found]
    AuctionListing -->|No permission for action| Forbidden[Forbidden]
```

### Bidding flow navigation

```mermaid
flowchart TD
    Listing[Auction Listing] --> BidPanel[Bidding]
    BidPanel -->|Place bid success| ListingUpdated[Listing with refreshed ranking state]
    BidPanel -->|Retract bid success| ListingUpdated

    BidPanel -->|Validation denial conflict ineligible event closed| BidPanel
    BidPanel -->|Session missing or expired| Login[Login]
    BidPanel -->|Action not permitted by role or state| Forbidden[Forbidden]

    ListingUpdated -->|Event closes and user is winner| DonationStatus[Donation Status]
    ListingUpdated -->|User continues browsing| Listing
```

### Winner donation and authorization navigation

```mermaid
flowchart TD
    WinnerStart[Winner in Auction Listing or Profile] --> DonationStatus[Donation Status]

    DonationStatus -->|Fast path upload evidence| DonationStatus
    DonationStatus -->|Manual email path out of band| DonationStatus
    DonationStatus -->|Authorization pending| DonationStatus
    DonationStatus -->|Authorized| ListingReturn[Return to Auction Listing]
    DonationStatus -->|Expired and no reopen yet| DonationStatus

    DonationStatus -->|Open associated listing| AuctionListing[Auction Listing]
    DonationStatus -->|View account context| UserProfile[User Profile]

    DonationStatus -->|No winner no authorization object route mismatch| InvalidListing[Invalid Listing]
    DonationStatus -->|User cannot access this authorization| Forbidden[Forbidden]
```

### Admin operations navigation

```mermaid
flowchart TD
    AdminEntry([Admin authenticated entry]) --> ItemsMgmt[Items Management]
    ItemsMgmt --> ListingsView[Listings View]
    ItemsMgmt --> EventsView[Events View]
    ItemsMgmt --> AuthzView[Donation Authorizations View]

    ListingsView -->|Select listing| EventsView
    EventsView -->|Open winner authorization queue context| AuthzView
    AuthzView -->|Open related event| EventsView
    AuthzView -->|Open related listing| ListingsView

    EventsView -->|Permission denied| Forbidden[Forbidden]
    ListingsView -->|Permission denied| Forbidden
    AuthzView -->|Permission denied| Forbidden

    ItemsMgmt -->|Unknown admin route| NotFound[Not Found]
```

### Error and recovery navigation

```mermaid
flowchart LR
    InvalidListing[Invalid Listing]
    NotFound[Not Found]
    Forbidden[Forbidden]

    Home[Home]
    AuctionGallery[Auction Gallery]
    ListingsGallery[Listings Gallery]
    Login[Login]
    UserProfile[User Profile]

    InvalidListing --> AuctionGallery
    InvalidListing --> ListingsGallery
    InvalidListing --> Home

    NotFound --> Home
    NotFound --> AuctionGallery
    NotFound --> ListingsGallery

    Forbidden --> Home
    Forbidden --> Login
    Forbidden --> UserProfile
```

### Diagram notes
- These diagrams are navigation-oriented and intentionally do not redefine object lifecycle semantics or API command contracts.
- Role visibility and state gating are canonical in `docs/ui-surfaces/visibility-rules.md` and page/view contracts under `docs/ui-surfaces/pages/*` and `docs/ui-surfaces/admin/*`.
- Login flow is shown as hosted identity-provider based; callback/IdP-specific error details remain intentionally abstract.