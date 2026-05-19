## Key decisions

- OPEN: What should the tech stack be for the frontend and backend?
- CLOSED: Do not touch money directly; all financial details are handled by Extra Life
- CLOSED: Do not reimplement authentication/authorization
    - Use a hosted identity provider (e.g., Cognito / Auth0 / AWS)
    - Use an existing IDP with OAuth-based scope management, if possible
- CLOSED (2026-05-02): Donation authorization window default is 1 hour unless overridden in `FundraisingEvent.default_authorization_window_duration`.
- CLOSED (2026-05-02): High-volume bid retraction alert threshold default is 10 unless overridden in `FundraisingEvent.high_volume_bid_retraction_threshold`.
