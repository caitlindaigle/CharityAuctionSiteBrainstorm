## Identity & account management

### Authentication / identity provider stance

- Do not reimplement authentication/authorization.
- Use a hosted identity provider (e.g., Cognito / Auth0 / AWS).
- Use an existing IDP with OAuth-based scope management where possible.
- Canonical provider-selection requirements and tradeoff comparison are tracked in [Identity provider evaluation](../../../../../.config/JetBrains/IntelliJIdea2026.1/scratches/FundraisingLivestreamListingApp/identity-provider-evaluation.md).

### Account eligibility and lifecycle pointers

- Canonical account status, role, and permission definitions are in [User](../../core-objects/user/index.md).
- Bidding eligibility requirements are canonical in:
    - [User](../../core-objects/user/index.md)
    - [Bid](../../core-objects/bid/index.md)

### Abuse posture (v1)

- For now, we do not need rate limiting/bot protection for account creation and bidding.
- Future hardening may be added later (out of scope for v1).
- Admins can ban/suspend users and invalidate bids (see canonical behavior in core object pages).