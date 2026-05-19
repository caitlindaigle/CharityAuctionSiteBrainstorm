## Overview

Documentation governance and canonical ownership rules live in:

- [Docs README](docs/README.md)

Canonical product goals/non-goals and scope live in:

- [Product scope](docs/project/product-scope.md)

### Terms & definitions

Canonical terms and definitions live in:

- [Terms & definitions](docs/reference/terms-definitions.md)

## Source-of-truth rules

Canonical source-of-truth rules live on core object pages:

- [AuctionListing source-of-truth rules](docs/core-objects/auction-listing/index.md)
- [AuctionEvent source-of-truth rules](docs/core-objects/auction-event/index.md)
- [Donation source-of-truth rules](docs/core-objects/donation/index.md)
- [DonationAuthorization source-of-truth rules](docs/core-objects/donation/donation-authorization.md)
- [Bid source-of-truth rules](docs/core-objects/bid/index.md)

## Domain model

Canonical domain model overview lives in:

- [Domain model](docs/architecture/domain-model.md)

## Canonical enums

Canonical enum definitions live in:

- [Canonical enums](docs/reference/canonical-enums.md)

## Core objects (focused pages)

Core object documentation has been split into focused pages to improve navigation and keep this document as the canonical index.

- [FundraisingEvent](docs/core-objects/fundraising-event/fundraising-event.md)
- [AuctionListing](docs/core-objects/auction-listing/index.md)
- [AuctionEvent](docs/core-objects/auction-event/index.md)
- [Bid](docs/core-objects/bid/index.md)
- [Donation](docs/core-objects/donation/index.md)
- [DonationAuthorization](docs/core-objects/donation/donation-authorization.md)
- [User](docs/core-objects/user/index.md)

Use these pages as the canonical source for object-specific definitions, invariants, and data models.

## Cross-cutting policies

### Audit trail

Canonical audit logging policy lives in:

- [Audit logging](docs/policies/audit-logging.md)

### Notifications

Canonical notifications policy lives in:

- [Notifications](docs/policies/notifications.md)

### Identity & account management

Canonical identity/account management policy lives in:

- [Identity & account management](docs/modules/identity-auth/identity-account-management.md)

### Winner fallback and edge-case handling

- Winner/runner-up recomputation behavior is defined canonically in **Bid → Winner selection algorithm (canonical)** and **Bid → Winner recomputation triggers (canonical)**.
- Bid-specific winner fallback details are canonical in **Bid → Winner selection algorithm (canonical)** and **Bid → Cancellation / retraction rules**.
- Donation-authorization-specific fallback and under/late donation handling is canonical in **DonationAuthorization → Matched pledge criteria** and **DonationAuthorization → Edge cases**.

### Privacy & data handling

- User/address access policy is canonical in **User & Admin → Address privacy & access**.
- Evidence privacy/handling policy is canonical in **DonationAuthorization → Evidence privacy & handling**.
- Data retention rules: (see Open Questions)

### Abuse posture

Canonical abuse posture and identity/account controls live in:

- [Identity & account management](docs/modules/identity-auth/identity-account-management.md)

## UI surfaces (pages & admin views)

Canonical UI surface documentation has been split into focused files:

- [UI surfaces index](docs/ui-surfaces/index.md)


## Admin controls & break-glass actions (policy)

Canonical admin controls and break-glass policy lives in:

- [Admin controls & break-glass actions](docs/modules/authorization-admin-controls/admin-break-glass.md)

## Integrations / systems

Canonical integrations and systems inventory lives in:

- [Integrations & systems](docs/integrations/integrations-systems.md)
- [External resources](docs/integrations/external-resources.md)

## Key decisions

Canonical key decisions live in:

- [Key decisions](docs/project/key-decisions.md)


## Open Questions (consolidated)

Canonical open questions and unresolved TBDs live in:

- [Open questions](docs/project/open-questions.md)


## Requirements & contracts

Additional implementation references live in:

- [Requirement traceability](docs/project/requirement-traceability.md)
- [Domain lifecycle/state model](docs/architecture/domain-state-model.md)
- [Data contract conventions](docs/reference/data-contract-conventions.md)
- [API contracts](docs/api/README.md)
- [Edge-case playbook](docs/policies/edge-case-playbook.md)
- [Data retention](docs/policies/data-retention.md)
- [Role-permission matrix](docs/modules/authorization-admin-controls/role-permission-matrix.md)