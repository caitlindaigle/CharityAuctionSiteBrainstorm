## Data retention

### Retention policy (v1)

| Data class                         | Minimum retention target                                                        | Access posture                            | Purge/anonymization posture                                                  |
|------------------------------------|---------------------------------------------------------------------------------|-------------------------------------------|------------------------------------------------------------------------------|
| Audit records                      | 7 years                                                                         | Admin-only, append-only                   | No hard delete in normal workflows                                           |
| Bid records and bid status history | 7 years                                                                         | User-limited + admin visibility rules     | No hard delete in normal workflows                                           |
| Donation evidence files            | 2 years after event fulfillment/cancellation                                    | Uploading user + authorized admins only   | Evidence files may be purged after retention period; audit metadata retained |
| Shipping addresses                 | 2 years after fulfillment unless legal/support need extends retention           | User + authorized fulfillment/admin roles | Address fields should be anonymized at retention expiry                      |
| Listing media assets               | Lifetime of listing unless listing is soft-deleted and retention window expires | Public for published listing media        | Purge permitted after archival policy window if no longer needed             |

### Governance

- If legal/compliance requirements are introduced later, the stricter retention requirement supersedes this table.
- Retention timers should be calculated in UTC using server-side time.
- All purge/anonymization operations must emit audit records.
