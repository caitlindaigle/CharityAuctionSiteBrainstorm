## Requirement traceability

| Requirement area                       | Canonical source                                                                                                                     |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Product scope and exclusions           | [Product scope](product-scope.md)                                                                                                    |
| Terms and shared definitions           | [Terms & definitions](../reference/terms-definitions.md)                                                                             |
| Enum values                            | [Canonical enums](../reference/canonical-enums.md)                                                                                   |
| Listing lifecycle/source-of-truth      | [AuctionListing](../core-objects/auction-listing/index.md)                                                                           |
| Event lifecycle/time controls          | [AuctionEvent lifecycle](../core-objects/auction-event/lifecycle.md), [AuctionEvent timing](../core-objects/auction-event/timing.md) |
| Bid statuses/eligibility               | [Bid lifecycle](../core-objects/bid/lifecycle.md)                                                                                    |
| Winner computation/fallback            | [Winner selection](../core-objects/bid/winner-selection.md)                                                                          |
| Bid transaction/concurrency            | [Bid placement concurrency](../core-objects/bid/placement-concurrency.md)                                                            |
| Donation record lifecycle/matching     | [Donation](../core-objects/donation/index.md), [Donation lifecycle](../core-objects/donation/lifecycle.md)                           |
| Donation authorization states/criteria | [DonationAuthorization](../core-objects/donation/donation-authorization.md)                                                          |
| Audit requirements/schema              | [Audit logging](../policies/audit-logging.md)                                                                                        |
| Notification triggers                  | [Notifications](../policies/notifications.md)                                                                                        |
| Identity/account posture               | [Identity & account management](../modules/identity-auth/identity-account-management.md)                                             |
| Break-glass controls                   | [Admin break-glass](../modules/authorization-admin-controls/admin-break-glass.md)                                                    |
| Role privilege matrix                  | [Role-permission matrix](../modules/authorization-admin-controls/role-permission-matrix.md)                                          |
| Data retention                         | [Data retention](../policies/data-retention.md)                                                                                      |
| UI visibility behavior                 | [Visibility rules](../ui-surfaces/visibility-rules.md)                                                                               |
| Open unresolved decisions              | [Open questions](open-questions.md)                                                                                     |
