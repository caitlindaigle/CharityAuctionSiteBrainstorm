## Overview

### Product goals & non-goals

I am creating a web application that will be used to help a popular live streamer manage the logistics associated with an annual charity fundraising event stream.

### Product scope

#### What this application will do

- Allow users to browse a gallery of charity auction listings
- Allow users to view individual charity auction listing pages
- Allow users to create and modify their accounts and log in to the auction system
- Allow admin users to create/modify auction listings and view user information
- Implement lightweight lifecycle management via:
    - Auction listing state: `DRAFT`, `PUBLISHED`, `ARCHIVED`, `DELETED`
    - Auction event state: `SCHEDULED`, `OPEN`, `CLOSED`, `DONATION_CONFIRMED`, `FULFILLED`, `CANCELLED`

#### What this application will not do

- Manage money (all donations will be handled by the Extra Life system directly)
- Integrate with the YouTube livestream directly (out of scope)

### Terms & definitions

- **Fundraising event**: The top-level annual 24-hour charity livestream instance, such as “Extra Life 2026.” It acts as the parent container for auction listings and auction events.
- **Auction listing**: The persistent page/record describing the thing being auctioned (title, description, images, shipping notes, etc.). A listing can be reused across multiple auction events over time.
- **Auction event**: A single run of an auction for one auction listing (`SCHEDULED` → `OPEN` → `CLOSED` → `DONATION_CONFIRMED` → `FULFILLED`, or `CANCELLED`). `CANCELLED` and `FULFILLED` are terminal event states.
- **Current auction event**: The auction event, if any, that the auction listing page displays for bidding/status. `current_event_id` is cleared only by specific event-management actions, not automatically for every terminal state transition.
- **Current-event states**: Event states that may be referenced by `current_event_id`: `SCHEDULED`, `OPEN`, `CLOSED`, `DONATION_CONFIRMED`, and `FULFILLED`.
- **Bidding-allowed state**: Bidding is only allowed while an auction event is in `OPEN`.
- **Terminal states**
    - **Event-terminal**: `CANCELLED` ends the auction event without fulfillment. `FULFILLED` ends the auction event after shipment/fulfillment.
    - **Listing lock (derived)**: A listing is considered **locked** and cannot create new auction events while it has an associated event currently in `DONATION_CONFIRMED` or `FULFILLED`. This lock is derived from event state.
- **Bid**: A record representing an offer amount by a user on a specific auction event. Bid economic fields are immutable after creation. Eligibility/status metadata may change and all status changes must be audited.
- **Winning bid / provisional winner**: The current highest eligible bid at the end of `OPEN`. This winner is provisional until donation is confirmed.
- **Runner-up**: The next-highest eligible bid during the auction event’s bidding window, used if the winning bid is retracted, invalidated, or fails donation authorization.
- **Donation**: A contribution made via Extra Life (outside this system). Used to “match” a winning bid for authorization.
- **Donation authorization window**: The time window, starting when an event enters `CLOSED` and resetting if the winning bid changes due to retraction/invalidation, during which the winner must make a qualifying donation. Default target is 1 hour unless changed in the `FundraisingEvent` configuration.
- **Donation authorization**: The admin decision that the donation matched the pledge criteria and the auction can proceed toward fulfillment.
- **Admin**: A privileged user who can perform one or more elevated actions based on assigned roles.
- **Extra Life / DonorDrive API**: The external system and API used to validate donations and retrieve donation information. All payments/donations occur outside this application.
- **Source of truth for “current state”**: The `AuctionEvent` lifecycle state is the source of truth. Any `current_event_id` fields on the listing are denormalized convenience pointers and must follow the source-of-truth rules below.

## Source-of-truth rules

### AuctionListing

- `listing_status` is the source of truth for listing lifecycle and public listing visibility.
- `current_event_id` is a denormalized convenience pointer used to render the current auction event on the listing page.
- `current_event_id` must point to the current event selected by event-management commands.
- `current_event_id` is cleared only by `CANCEL_EVENT` when no replacement event is scheduled.
- `current_event_id` is replaced by `RESTART_EVENT` when a new event is scheduled immediately.
- `finalized_event_id`, if retained, is a convenience pointer only. The source of truth for fulfilled events is the set of associated `AuctionEvent` records in `FULFILLED`.

### AuctionEvent

- `event_status` is the source of truth for the auction event lifecycle.
- `winner_bid_id` and `runner_up_bid_id`, if stored on the event, are denormalized convenience fields.
- The canonical winner and runner-up are determined by the winner selection algorithm.
- Winner and runner-up fields must be recomputed when any winner recomputation trigger occurs.

### DonationAuthorization

- `DonationAuthorization` is a child process record of `AuctionEvent`.
- `DonationAuthorization.authorization_status` is the source of truth for the donation authorization process.
- `AuctionEvent.event_status = DONATION_CONFIRMED` reflects the event lifecycle result of an authorized donation, but the authorization record remains the source of truth for authorization details.
- `current_authorization_id`, if stored on `AuctionEvent`, is a denormalized convenience pointer to the active/current authorization record.

### Bid

- Bid economic fields are immutable after creation.
- Bid status and eligibility metadata may change.
- All bid status changes must emit audit records.

## Domain model

## Canonical enums

### FundraisingEventStatus

- DRAFT
- SCHEDULED
- LIVE
- ENDED
- ARCHIVED
- CANCELLED

### AuctionListingStatus

- DRAFT
- PUBLISHED
- ARCHIVED
- DELETED

### AuctionEventStatus

- SCHEDULED
- OPEN
- CLOSED
- DONATION_CONFIRMED
- FULFILLED
- CANCELLED

### BidStatus

- ACTIVE
- SUPERSEDED
- RETRACTED
- INVALIDATED

### DonationAuthorizationStatus

- PENDING
- AUTHORIZED
- REJECTED
- EXPIRED
- REVERTED

### UserStatus

- ACTIVE
- DISABLED
- SUSPENDED
- BANNED
- DELETED

### AdminRole

- SUPER_ADMIN
- ADMIN
- LISTING_MANAGER
- EVENT_MANAGER
- DONATION_MANAGER
- FULFILLMENT_MANAGER

### AdminCommandType

- CREATE_LISTING
- UPDATE_LISTING
- PUBLISH_LISTING
- ARCHIVE_LISTING
- DELETE_LISTING
- RESTORE_LISTING
- CREATE_EVENT
- START_BIDDING
- END_BIDDING
- CANCEL_EVENT
- REOPEN_BIDDING
- RESTART_EVENT
- AUTHORIZE_DONATION
- REVERT_DONATION_AUTHORIZATION
- FALL_BACK_TO_RUNNER_UP
- EXTEND_AUTHORIZATION_WINDOW
- PLACE_BID
- RETRACT_BID
- INVALIDATE_BID
- SUPERSEDE_BID
- SUSPEND_USER
- UNSUSPEND_USER
- BAN_USER
- UNBAN_USER
- EXTEND_BIDDING_TIME
- SHORTEN_BIDDING_TIME
- SET_BIDDING_END_TIME

### AuditActionType

- CREATE_LISTING
- UPDATE_LISTING
- PUBLISH_LISTING
- ARCHIVE_LISTING
- DELETE_LISTING
- RESTORE_LISTING
- CREATE_EVENT
- START_BIDDING
- END_BIDDING
- CANCEL_EVENT
- REOPEN_BIDDING
- RESTART_EVENT
- AUTHORIZE_DONATION
- REVERT_DONATION_AUTHORIZATION
- FALL_BACK_TO_RUNNER_UP
- EXTEND_AUTHORIZATION_WINDOW
- PLACE_BID
- RETRACT_BID
- INVALIDATE_BID
- SUPERSEDE_BID
- SUSPEND_USER
- UNSUSPEND_USER
- BAN_USER
- UNBAN_USER
- EXTEND_BIDDING_TIME
- SHORTEN_BIDDING_TIME
- SET_BIDDING_END_TIME
- TIMER_EXPIRED
- WINNER_RECOMPUTED
- DONATION_EVIDENCE_UPLOADED
- DONATION_EVIDENCE_CLEARED
- ADDRESS_VIEWED

### ActorType

- SYSTEM
- ADMIN
- USER

### ActionRiskLevel

- STANDARD
- SENSITIVE
- BREAK_GLASS
- SYSTEM

## FundraisingEvent

### What this is

A top-level entity representing a single annual 24-hour charity livestream instance, such as “Extra Life 2026.” It defines global configuration for all listings/events that run under it.

### Core responsibilities

- Global defaults (bidding increment rules, donation authorization window duration, visibility posture)
- Scoping container for listings and events, so completed auctions are browsable under a clear parent
- A place to hang operational metadata (start/end times, admin roster provenance, etc.)

### Data model (fields)

- fundraising_event_id
- name
- fundraising_event_status
- startTime (optional)
- endTime (optional)
- defaultAuthorizationWindowDuration (default: 1 hour)
- defaultBidIncrement (default: $1)
- highVolumeBidRetractionThreshold (default: 10)

## AuctionListing

### What this is

A persistent record representing the auctioned item/listing content. A listing can be auctioned multiple times via multiple auction events over time.

### Core invariants / rules

- Listing states are separate from event states.
- A listing in `DRAFT` is:
    - Only visible to admins with sufficient privileges
    - Not eligible to have auction events created (no events allowed)
- A listing in `PUBLISHED` is:
    - Publicly visible
    - Eligible for event creation if not locked by event state
- A listing in `ARCHIVED` is:
    - Intentional historical retention
    - Not public or searchable
    - Visible in normal admin views
    - Not eligible for new event creation
    - Restorable only by explicit admin action
- A listing in `DELETED` is:
    - A soft delete state (record retained)
    - Only visible to admins with sufficient privileges
    - Hidden from normal admin workflows unless “show deleted” is enabled
    - Not eligible to have auction events created
    - Used for records that should not participate in normal workflows
- A listing can have **at most one current auction event** at a time.
- A listing is **locked** and cannot create new auction events while it has an associated event currently in `DONATION_CONFIRMED` or `FULFILLED`. This lock is derived from event state.
- Enforcing current-event uniqueness:
    - Creating a new event for a listing requires either no current event or a command such as `RESTART_EVENT` that explicitly replaces the current event.
    - Transitions and commands that create or replace a current event must ensure the listing does not end up with more than one current event.

### Data model (fields)

- listing_id
- title
- description
- picture_ids
- shipping notes / country of origin (shipping)
- listing_status
- current_event_id (optional convenience)
- finalized_event_id (optional convenience)

### Interfaces / surfaces

- Appears as:
    - Gallery cards/search results
    - Auction listing page (renders the current auction event, if any)
    - Admin “Listings view” (Items management)

## AuctionEvent

### What this is

A single run of an auction tied to exactly one auction listing. It contains the bidding window, the provisional winner selection, donation authorization process, and terminal outcomes.

### Core invariants / rules

- Each auction event belongs to exactly one auction listing.
- `CANCELLED` is terminal for an event.
- `FULFILLED` is terminal for an event.
- Moving forward from `CANCELLED` requires creating a new auction event associated with the same auction listing. Bids do not carry over.
- Prefer safe, intent-based admin actions over arbitrary state changes. Backwards movement is only supported via explicit, audited “break-glass” actions (see Admin controls & break-glass actions).
- Cancelled event visibility:
    - Direct public access to a cancelled event is invalid.
    - Admins with sufficient privileges may view cancelled events in event history.
    - A published listing remains publicly visible after its current event is cancelled, but the cancelled event is not rendered as the current public event unless viewed by an authorized admin.

### Lifecycle (state machine)

#### Event state transitions (single source of truth)

All state transitions are executed via intent-based admin commands rather than arbitrary state edits. Only transitions listed below are supported; all others are disallowed.

| From state           | To state             | Trigger                                              | Allowed?          | Preserved                                       | Reset / cleared                                                                                  | Actions / side effects                                                                                                                                 |
|----------------------|----------------------|------------------------------------------------------|-------------------|-------------------------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SCHEDULED`          | `OPEN`               | Admin: Start Auction                                 | Yes               | Event, listing association, current bids if any | None                                                                                             | Start timer, enable bid placement                                                                                                                      |
| `OPEN`               | `CLOSED`             | 1. Auction timer reaches 0<br>2. Admin: End Auction  | Yes               | Bids, listing association                       | Bidding ability                                                                                  | Stop timer, select winner+runner-up, create/start donation authorization window                                                                        |
| `OPEN`               | `CANCELLED`          | Admin: Cancel Auction                                | Yes               | Event history, bids, audit trail                | Bidding ability; listing `current_event_id` if no replacement event is scheduled                 | Stop timer, disable bidding, clear listing `current_event_id` if no replacement event is scheduled, listing page shows “Not currently being auctioned” |
| `SCHEDULED`          | `CANCELLED`          | 1. Admin: Cancel Auction<br>2. Admin: Delete Listing | Yes               | Event history, audit trail                      | Listing `current_event_id` if no replacement event is scheduled                                  | Clear listing `current_event_id` if no replacement event is scheduled; listing remains viewable based on listing visibility rules                      |
| `CLOSED`             | `OPEN`               | Admin: Restart Auction                               | Yes               | Listing association, event history, audit trail | Existing bids are reset/invalidated according to restart policy; prior current event is replaced | Audit, notify admins, create/schedule replacement event or reopen per command semantics                                                                |
| `CLOSED`             | `OPEN`               | Admin: Reopen Auction                                | Yes               | Bids                                            | Timer end                                                                                        | Reopen bidding, set new timer end, audit action                                                                                                        |
| `CLOSED`             | `CLOSED`             | Admin: Fall back to runner-up / next eligible bid    | Yes (break-glass) | Event, bids, audit trail                        | Authorization window reset if winner changes                                                     | Select next eligible bid, notify admins, audit action                                                                                                  |
| `CLOSED`             | `DONATION_CONFIRMED` | Admin: Authorize Donation                            | Yes               | Event, bids, authorization record               | None                                                                                             | Mark `DonationAuthorization` as `AUTHORIZED`, lock listing from new events via derived event state, audit decision                                     |
| `DONATION_CONFIRMED` | `CLOSED`             | Admin: Revert Authorization                          | Yes (break-glass) | Event, bids, audit trail                        | Authorization state becomes `REVERTED`; listing lock is removed because event state changes      | Require warning + reason; audit; show banner; ensure listing lock semantics are handled safely                                                         |
| `DONATION_CONFIRMED` | `FULFILLED`          | Admin: Mark Shipped/Complete                         | Yes               | Event, bids, authorization record               | None                                                                                             | Mark shipped/fulfilled, audit action                                                                                                                   |

### Timing model

- Source of truth for time: server time only.
- Store timestamps in UTC.
- Display timestamps in the viewer/admin’s configured timezone or a fixed event timezone.
- Timer calculations must be based on server time, not client time.
- Prefer action-based time controls (safer than freeform edits):
    - Extend bidding by X minutes (standard action)
    - Shorten bidding by X minutes (break-glass)
    - Set exact end time (break-glass)
- For any time change:
    - Append to the audit trail
    - Show an admin-visible banner on the event with old and new times
    - Require confirmation for changes that shorten time windows (with a clear warning)

### Donation authorization window behavior

- The default donation authorization time window is defined by `FundraisingEvent.defaultAuthorizationWindowDuration` (default: 1 hour).
- The donation authorization window automatically begins when the event enters `CLOSED`.
- When an event enters `CLOSED`, create a `DonationAuthorization` child record for the current provisional winner.
- Authorization window reset rule (canonical): while in `CLOSED`, if `winner_bid_id` changes for any reason (bid retraction, bid invalidation, user ban/suspension, or admin-triggered fallback), reset:
    - authorizationWindowStart = now (server time)
    - authorizationWindowEnd = now + duration
    - audit log entry with cause metadata
- Supported admin decisions for authorization/fallback are defined canonically in **DonationAuthorization → Decision options (admin actions)** and **Admin: Items management → Standard admin actions**.
- Admin selections are logged in the audit trail.
- Notify admin when the window completes with no authorization

### Data model (fields)

- event_id
- listing_id
- event_status
- startTime
- endTime
- authorizationWindowStart
- authorizationWindowEnd
- bid_ids (TODO: should this be child → parent pointers instead?)
- winner_bid_id (denormalized convenience; recomputed by winner selection algorithm)
- runner_up_bid_id (denormalized convenience; recomputed by winner selection algorithm)
- current_authorization_id (optional denormalized convenience pointer to current `DonationAuthorization`)

### Interfaces / surfaces

- Rendered on the Auction listing page as the “current auction event”
- Appears in Admin “Events view” (Items management)

## Bid

### What this is

An immutable record of a user’s offer amount on a specific auction event.

### Core invariants / rules

- New bid rule: a new bid must be at least (current_highest + increment).
- Bid increment is $1 unless otherwise configured in the FundraisingEvent configuration.
- For now, only manual increments are implemented (proxy/max bids are a possible future improvement).
- Ordering:
    - Highest bid wins.
    - Use a server-assigned monotonic sequence per event (bid_sequence) as the tie-breaker (lowest bid_sequence wins ties).
- Visibility:
    - Bid history is only visible to admins.
  - Users can see their “my active bid” if any on an auction listing while the current event is `OPEN` or `CLOSED`.

### Eligibility rules (who can place bids)

- Bidding is only allowed after email verification for users who have added a shipping address to their profile and have not been disabled by admins.

### State classifications

- Canonical visibility and event-state behavior is defined in **UI surfaces → Visibility rules (v1)**.
- This section keeps bid-specific rules only to avoid repeating event/listing visibility matrices.

#### Current-event pointer & listing-lock references

- `current_event_id` pointer semantics are defined canonically in **Source-of-truth rules → AuctionListing**.
- Listing lock semantics are defined canonically in **Terms & definitions** and **AuctionListing → Core invariants / rules**.
- This section intentionally does not restate those rules to avoid divergence.

### Status model & transitions

- Bids are immutable, but can be marked with statuses and are preserved for audit.
- A newly placed bid starts as `ACTIVE`.
- New bids by a user automatically mark all previous bids by that user for that auction event as `SUPERSEDED`.
- A bid intentionally cancelled by a user or admin is marked `RETRACTED`.
- A bid removed from eligibility by an admin/system action due to fraud, policy violation, correction, or user suspension/ban is marked `INVALIDATED`.

### Cancellation / retraction rules

- A user may retract their bid at any time before the donation is confirmed.
- During `OPEN`, if a user retracts their bid and they are the current highest bidder, recompute winner and runner-up.
- If the winning bidder retracts their bid during `CLOSED`, fall back to the runner-up and notify the admins.
- If the provisional winner retracts after donation is confirmed, notify the admin that the provisional winner retracted.
- Bid retractions are kept in an audit log.
- Notify admins when a user has a high volume of retracted bids. Use 10 or more retractions for a single user as the default threshold unless changed in `FundraisingEvent` configuration.


### Winner selection algorithm (canonical)

This is the single procedure used to determine “winner” and “runner-up” at any point in time, including after retractions/invalidations.

1. Define eligible bids as bids that are:
    - `ACTIVE`
    - Not `SUPERSEDED`
    - Not `RETRACTED`
    - Not `INVALIDATED`
    - Not placed by a banned/disabled user at time of evaluation
2. Sort eligible bids by:
    - amount descending
    - bid_sequence ascending (server-assigned monotonic sequence per event)
3. Winner = first bid in sorted list, or null if none.
4. Runner-up = second bid in sorted list, or null if none.
5. If the winner changes while the event is in `CLOSED`, reset the donation authorization window.

### Bid placement concurrency rules

Bid placement must be transactional:

1. Lock/read the current highest eligible bid for the event.
2. Validate that the event is `OPEN`.
3. Validate user eligibility.
4. Validate bid amount is at least current highest eligible bid + configured increment.
5. Supersede previous `ACTIVE` bid(s) by the same user for the same event.
6. Insert the new bid with the next event-scoped `bid_sequence`.
7. Recompute winner and runner-up.
8. Commit atomically.

If any step fails, the bid placement must fail without partially updating bid status, winner fields, or audit state.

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

### Data model (fields)

- bid_id
- event_id
- user_id
- amount
- status

### Interfaces / surfaces

- Place bid (listing page)
- Cancel bid (listing page)
- Admin tools: invalidate bid; ban/suspend user (which invalidates bids)

## DonationAuthorization

### What this is

A child process record of `AuctionEvent` representing the manual verification that a winning bid has been matched by a qualifying donation via Extra Life, allowing the event to proceed toward fulfillment.

### Core rules

- A `DonationAuthorization` belongs to exactly one `AuctionEvent`.
- A `DonationAuthorization` is created when an event enters `CLOSED`.
- If the winner changes while the event is in `CLOSED`, the authorization window resets and the current authorization record must reflect the new winner or a new authorization record must be created.
- `DonationAuthorization.authorization_status` is the source of truth for authorization details.
- `AuctionEvent.event_status = DONATION_CONFIRMED` reflects the event lifecycle result of a successful authorization.

### Status model

- `PENDING`: Waiting for admin review / qualifying donation.
- `AUTHORIZED`: Admin confirmed the donation.
- `REJECTED`: Admin determined the donation does not qualify.
- `EXPIRED`: Authorization window ended without successful authorization.
- `REVERTED`: A prior authorization was reversed via break-glass action.

### Decision options (admin actions)

- “Mark donation authorized”
- “Fall back to runner-up”
- “Restart auction (resets bids)”
- “Extend authorization window (one-time / limited)”

### “Matched pledge” criteria

- donation ≥ winning bid
- donation made within a window of auction end through end of authorization window
- identity correlation (v1)
    - Optional fast-path: receipt uploaded (evidence attachment), used to speed admin review. Evidence is not required to authorize.
    - Canonical matching: match the winning bidder’s email to the donation’s email in the Extra Life / DonorDrive API results.
    - An admin may authorize without evidence attached; this must be recorded in the audit trail (reason optional unless break-glass policy requires it).

### Data handling stance (explicit)

- We do not store payment details. We do not need to store a normalized donation reference (e.g., donation ID) as structured data; evidence links and manual notes are sufficient for v1.

### Data model (fields)

- event_id
- winningBidID
- authorization_status
- authorizationWindowStart
- authorizationWindowEnd
- decision
- admin notes
- evidence_ids

### Interfaces / surfaces

- Admin action on events in `CLOSED` (Items management: Events view)
- Evidence upload surface for winning bidder (listing page)

## User & Admin

### What this is

- User: an account in the system.
- Admin: a privileged user with one or more assigned admin roles.

### User status model

- `ACTIVE`: Normal account.
- `DISABLED`: Account disabled, possibly reversible.
- `SUSPENDED`: Temporarily restricted from bidding.
- `BANNED`: Permanently restricted from bidding.
- `DELETED`: Soft-deleted/deactivated account record.

### Admin roles

A user can have multiple roles and receives the union of privileges from all assigned roles.

- `SUPER_ADMIN`
    - Has all abilities.
    - Can manage admins and super admins.
- `ADMIN`
    - Has most operational abilities.
    - Cannot manage `ADMIN` or `SUPER_ADMIN` users.
- `LISTING_MANAGER`
    - Can manage listings.
    - Can see non-public listings.
- `EVENT_MANAGER`
    - Can manage events.
    - Can see non-public events.
- `DONATION_MANAGER`
    - Can manage donation authorizations.
    - Can see user donation evidence.
- `FULFILLMENT_MANAGER`
    - Can manage shipping fulfillment.
    - Can see user shipping addresses.

### Permissions / capabilities (high level)

- Users:
    - Browse gallery and listings
    - Place/retract bids if eligible
    - Upload receipt evidence if they are the provisional winner / winner
- Admins, depending on assigned roles:
    - Create/modify auction listings
    - Create/manage auction events (start, stop, cancel, pause, time edits)
    - View bid history
    - Invalidate bids (fraudulent or mistaken)
    - Ban/suspend users (disable ability to bid & invalidate previous bids)
    - Manage donation authorization decisions
    - View shipping addresses
    - Leave internal notes per listing/event
    - View audit trail

### User profile requirements

- Email verification required before bidding
- Shipping address required before bidding

### Interfaces / surfaces

- User profile page
    - View-only: email, user id
    - Editable: username, shipping address, Extra Life identity connection (optional)
    - My active bids: table/modal with (auction listing link, bid amount)

## Cross-cutting policies

### Audit trail

- Audit records are append-only and must not be edited or deleted through normal application workflows.
- Admin decisions and sensitive actions must be logged, including:
    - Donation authorization decisions
    - Bid retractions and invalidations
    - Time edits and pauses
    - User bans/suspensions
    - Address access
    - Evidence uploads/clears
    - Winner recomputation caused by eligibility changes
- Minimum audit record schema (v1)
    - audit_id
    - timestamp (server time)
    - actor_type (`ActorType`)
    - actor_user_id, actor_admin_id, or system identifier as applicable
    - action_type (`AuditActionType`)
    - action_risk_level (`ActionRiskLevel`)
    - target identifiers (fundraising_event_id, listing_id, event_id, bid_id, user_id, authorization_id as applicable)
    - old_state → new_state (where applicable)
    - reason (required for break-glass actions; optional for standard actions)
    - metadata (e.g., old_end_time/new_end_time; preserved_bids flag; winner_bid_id changes; authorization window reset cause)
- Audit log retention: (see Open Questions)

### Notifications

- Notification failure must not block canonical state transitions.
- Notification failures must be logged and surfaced to admins.
- Key notifications:
    - Winner/provisional winner selected
    - Runner-up promoted
    - Authorization window expiring soon
    - Authorization window expired
    - Donation confirmed
    - Event cancelled
    - Bid retracted while winning
    - No runner-up is set
    - All bids are invalidated
    - Provisional winner retracted after donation was confirmed
    - Donation was less than the winning bid amount
    - High-volume bid retractions alert to admins

### Winner fallback and edge-case handling

- Winner/runner-up recomputation behavior is defined canonically in **Bid → Winner selection algorithm (canonical)** and **Bid → Winner recomputation triggers (canonical)**.
- If there is no runner-up or all bids become ineligible, notify admins.
- If the runner-up is banned/suspended, selection must skip that user and choose the next highest eligible bid.
- If an admin invalidates the winning bid after donation is confirmed, audit the invalidation, recompute winner/runner-up, and notify admins.
- This system does not currently use validity thresholds beyond eligibility/status rules. If thresholds are added later, winner selection must include them.
- If the winner uploads evidence and later retracts evidence:
    - Do not change event status.
    - Reset/clear the evidence field(s).
    - Audit the evidence change.
- If the winner uploads evidence and later retracts their bid:
    - Notify the admin that the bid was retracted.
    - Recompute winner and runner-up.
- If the winner donates less than the winning bid amount:
    - Notify the admin that the donation was less than the bid amount.
    - Under-donations do not count for donation approval by themselves.
    - The admin may work with the donor to make an additional donation that fills the gap.
- If the donation arrives after the authorization window expires:
    - The donor will notify the admin.
    - The admin determines next steps.
    - Any resulting decision must be audited.

### Privacy & data handling

- Only these roles can view user shipping addresses:
    - `SUPER_ADMIN`
    - `ADMIN`
    - `FULFILLMENT_MANAGER`
- Address access is audited.
- Users can edit their own address.
- Address retention after fulfillment is TBD.
- Evidence uploads are private.
- Evidence is visible only to authorized admins and the uploading user.
- Evidence files require malware scanning if feasible.
- Evidence file URLs must be signed/temporary, not public.
- Evidence retention period must be defined.
- Data retention rules: (see Open Questions)

### Abuse posture

- For now, we do not need rate limiting/bot protection for account creation and bidding. In the future (out of scope today) I may add some hardening functionality.
- Admins can ban/suspend users and invalidate bids.

## UI surfaces (pages & admin views)

### Pages

- Home: base landing page that explains what this website is and how to navigate it
- Auction Gallery: shows `PUBLISHED` listings with a current event in a public auction state:
    - `OPEN`
    - `CLOSED`
    - `DONATION_CONFIRMED`
    - `FULFILLED`
    - Viewable by anyone (no login needed)
    - Orderable by status
    - `SCHEDULED` and `CANCELLED` events hidden
    - Search box for finding auction listings
- Listings Gallery: shows publicly browsable `PUBLISHED` listings, whether or not they currently have an active/current event.
    - `DRAFT`, `ARCHIVED`, and `DELETED` listings hidden
    - Viewable by anyone (no login needed)
    - Orderable by listing status
    - Search box for finding auction listings
- Auction listing: shows an individual auction listing’s page
    - Viewable by anyone (no login needed)
    - Shows the current auction event for this listing (if one exists)
    - Visible to all:
        - Image carousel of pictures that have been uploaded for this item
        - Name
        - Auction Status (current event status, if any)
        - Description
        - Country of origin (shipping)
        - Current high bid (when active)
        - Auction countdown timer (when active)
    - Also visible to logged-in users:
        - Make a bid (text box + button)
        - Retract my bid (if a bid is set by the user)
        - My active bid (if any bid has been made on this item and the current event is in `OPEN` or `CLOSED` status)
    - Also visible to admins:
        - Modify images/name/status/description/country of origin/timer/listing status
        - Bid history
    - Visible to the winning bidder:
        - Congratulations message
        - Instructions to upload Extra Life receipt for faster validation
        - File upload box
    - Cancelled auction events redirect to Invalid listing page (unless admin).
- Invalid listing page
    - Generic page for listings/events that are not valid / no longer valid; user sees a message and a button to return to the gallery
    - If an event is cancelled and there is no logged in user (or the user is not an admin), redirect to the Invalid listing page. If the logged in user is an admin, they can still view the auction listing page and its event history.
- User profile
    - Only viewable by the logged-in active user and admins
    - Login requirements and editable profile fields as described above
- Login
    - Login with username/email and password
    - Login with SSO
    - Reset password
    - Log out

### Admin: Items management

- Listings view
    - See all auction listings in a table with listing details and current event status (if any), subject to admin role permissions
    - Search and sort
- Events view
    - See all auction events in a table with their status, winning bidder (if `CLOSED`), and associated listing, subject to admin role permissions
    - Prefer “Admin actions” buttons/menus over a raw “status dropdown” (to reduce accidental invalid transitions)
    - State transitions policy (v1)
        - Standard actions and break-glass actions are the only write surfaces that can transition event state.
        - There is no general-purpose “set event_status” API or UI control (no dropdown / freeform edit).
        - Any backend write path that changes event state must be attributable to a named command and must emit an audit record.
    - Standard admin actions (safe controls)
        - Start auction (`SCHEDULED` → `OPEN`)
        - End auction (`OPEN` → `CLOSED`)
        - Cancel auction (`SCHEDULED`/`OPEN` → `CANCELLED`)
        - Restart auction (`CLOSED` → `OPEN`; resets bids/replaces current event according to restart policy)
        - Fall back to runner-up / next eligible bid (`CLOSED` → `CLOSED`; winner may change; resets authorization window if winner changes)
        - Mark donation authorized (`CLOSED` → `DONATION_CONFIRMED`)
        - Mark shipped/complete (`DONATION_CONFIRMED` → `FULFILLED`)
        - Extend authorization window (`CLOSED`; one-time/limited)
    - Break-glass actions (manual corrections; audited; require confirmation + reason; show banner)
        - Revert donation authorization (`DONATION_CONFIRMED` → `CLOSED`)
        - Shorten bidding by X minutes (`OPEN`)
        - Set exact bidding end time (`OPEN`)
    - Search and sort

### Visibility rules (v1) (canonical until matrix is fully filled)

- `PUBLISHED` listings are publicly viewable even when they have **no current event** (browsable gallery + listing page).
- `SCHEDULED` events are not publicly viewable; however, the listing page remains publicly viewable and should show “Not currently being auctioned.”
- Direct public access to a `CANCELLED` event is invalid.
- Admins with sufficient privileges may view `CANCELLED` events in event history.
- A `PUBLISHED` listing remains publicly visible after its current event is cancelled, but the cancelled event is not rendered as the current public event.
- `FULFILLED` events are publicly viewable for browsing past auctions (archive-style browsing), scoped under the `FundraisingEvent` concept.
- `DELETED` listings redirect to the Invalid listing page for non-admin viewers.
- `ARCHIVED` listings are not public and not searchable; they redirect to the Invalid listing page for non-admin viewers. Admins with sufficient privileges can still view and interact with them.

| Viewer                     | Listing: DRAFT | Listing: PUBLISHED | Listing: DELETED | Listing: ARCHIVED | Event: none                    | Event: SCHEDULED | Event: OPEN | Event: CLOSED | Event: DONATION_CONFIRMED | Event: FULFILLED | Event: CANCELLED |
|----------------------------|----------------|--------------------|------------------|-------------------|--------------------------------|------------------|-------------|---------------|---------------------------|------------------|------------------|
| Anon                       | NO             | YES                | NO               | NO                | Listing visible if `PUBLISHED` | Event hidden     | YES         | YES           | YES                       | YES/archive      | Invalid event    |
| Logged-in user             | NO             | YES                | NO               | NO                | Listing visible if `PUBLISHED` | Event hidden     | YES         | YES           | YES                       | YES/archive      | Invalid event    |
| Admin with sufficient role | YES            | YES                | YES              | YES               | YES                            | YES              | YES         | YES           | YES                       | YES              | YES              |
| Winning bidder             | NO             | YES                | NO               | NO                | Listing visible if `PUBLISHED` | Event hidden     | YES         | YES           | YES                       | YES/archive      | Invalid event    |


## Admin controls & break-glass actions (policy)

### Design goal

Minimize “manual corrections” by favoring a small set of intent-based admin actions that are hard to misuse under livestream pressure.

### Standard vs break-glass

- Standard actions: the primary UI controls; safe and commonly used during the event.
- Break-glass actions: rare overrides that can change historical outcomes or invalidate expectations; these must:
    - Require explicit confirmation with consequence-focused copy
    - Require a “reason” text field
    - Be appended to the audit trail
    - Show an admin-visible banner on the event indicating the override occurred

## Integrations / systems

- Web stack (hosting)
- Hosted Identity Provider
- Extra Life / DonorDrive API
- File repository
- Data store

## Key decisions

- OPEN: What should the tech stack be for the frontend and backend?
- CLOSED: Do not touch money directly; all financial details are handled by Extra Life
- CLOSED: Do not reimplement authentication/authorization
    - Use a hosted identity provider (e.g., Cognito / Auth0 / AWS)
    - Use an existing IDP with OAuth-based scope management, if possible


## Open Questions (consolidated)

Replace scattered TBDs with this list;

- Donation authorization window duration. 
  - Decision: Use the default of 1 hour unless changed in the `FundraisingEvent` configuration.
- Audit log retention period. 
- Notifications v1 delivery mechanisms and copy. 
- Data retention rules (addresses, bid history, evidence links/notes). 
- High-volume bid retraction alert threshold. 
  - Decision: Use the default of 10 unless changed in the `FundraisingEvent` configuration.
- Currency for bid amounts and donation comparison. 
- Event display timezone. 


## Helpful information / resources

This guy made a node module to integrate with the extra-life api: https://github.com/ammuench/extra-life-api

- Extra Life API
    - https://github.com/DonorDrive/PublicAPI (Found referenced in this help page: https://support.extra-life.org/support/solutions/articles/44001940803-is-there-documentation-on-using-json-to-help-me-create-applications-to-track-my-donations-)
    - https://www.extra-life.org/participants/ianrunkle
    - Runkle’s 2026 eventID: 562
    - Runkle’s 2026 participantID: 565094
- Example donation receipt