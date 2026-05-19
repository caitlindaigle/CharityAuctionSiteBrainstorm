## Integrations / systems

- Web stack (frontend/backend hosting)
- Hosted identity provider
- Extra Life / DonorDrive API
- File repository (evidence and media assets)
- Data store

## Integration ownership and purpose (v1)

| Integration / system        | Primary purpose                                             | Data classes touched                         | Notes                                                |
|-----------------------------|-------------------------------------------------------------|----------------------------------------------|------------------------------------------------------|
| Hosted identity provider    | Authentication and identity lifecycle                       | user identity, auth metadata                 | External source of truth for login credentials       |
| Extra Life / DonorDrive API | Donation lookup and correlation for authorization decisions | donation metadata used for matching          | Financial processing remains external                |
| File repository             | Store listing images and optional donation evidence files   | media files, evidence files                  | Signed URLs and malware scanning policies apply      |
| Data store                  | Persist core auction domain records and audit events        | listings, events, bids, users, audit records | Canonical state and policy enforcement happens here  |
| Web stack hosting           | Deliver user/admin UI and API                               | application telemetry and request metadata   | Deployment/tooling decision tracked in key decisions |

## External resources

- Canonical external links and implementation references live in [External resources](external-resources.md).
