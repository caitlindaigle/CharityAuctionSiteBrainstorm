## Role-permission matrix

Operation-level matrix for v1 capabilities.

| Operation                                    | SUPER_ADMIN | ADMIN | LISTING_MANAGER | EVENT_MANAGER | DONATION_MANAGER | FULFILLMENT_MANAGER |
|----------------------------------------------|-------------|-------|-----------------|---------------|------------------|---------------------|
| Create/update listing                        | YES         | YES   | YES             | NO            | NO               | NO                  |
| Publish/archive/delete/restore listing       | YES         | YES   | YES             | NO            | NO               | NO                  |
| Start/end/cancel/restart event               | YES         | YES   | NO              | YES           | NO               | NO                  |
| Time controls (extend/shorten/set exact end) | YES         | YES   | NO              | YES           | NO               | NO                  |
| View full bid history                        | YES         | YES   | NO              | YES           | NO               | NO                  |
| Invalidate/retract bids via admin action     | YES         | YES   | NO              | YES           | NO               | NO                  |
| Authorize/reject/revert donation decisions   | YES         | YES   | NO              | NO            | YES              | NO                  |
| View donation evidence                       | YES         | YES   | NO              | NO            | YES              | NO                  |
| View shipping address                        | YES         | YES   | NO              | NO            | NO               | YES                 |
| Manage user status (suspend/ban)             | YES         | YES   | NO              | NO            | NO               | NO                  |
| Manage admin users/roles                     | YES         | NO    | NO              | NO            | NO               | NO                  |

### Notes

- Multiple roles combine by union of privileges.
- Break-glass actions still require confirmation, reason, and audit records.
