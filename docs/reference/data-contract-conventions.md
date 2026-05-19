## Data contract conventions

### Naming conventions

- Canonical storage/domain field names use `snake_case`.
- API request/response examples may use `camelCase` only if an API layer requires it; when used, include the canonical `snake_case` field reference.
- Enum values use `UPPER_SNAKE_CASE` and must match [Canonical enums](canonical-enums.md).

### Identifiers and references

- Primary and foreign identifiers use `_id` suffixes (for example: `event_id`, `winner_bid_id`, `current_authorization_id`).
- Denormalized convenience pointers must be marked as denormalized and must link to their source-of-truth field/object.

### Time and timezone conventions

- Persist timestamps in UTC using server-side time only.
- Timer calculations and expiry checks are server-time based, not client-time based.
- UI display timezone behavior must be explicit per surface (viewer timezone or fixed event timezone).

### Currency and numeric conventions

- Bid and donation comparisons must use a single configured currency per `FundraisingEvent`.
- Amount comparisons must use exact decimal-safe representation (no floating-point ambiguity in canonical rules).

### Nullability and state coupling

- Nullable references must define when null is expected (for example: no eligible winner => `winner_bid_id = null`).
- Lifecycle-coupled fields (such as authorization window fields) must define reset triggers and required audit side effects.
