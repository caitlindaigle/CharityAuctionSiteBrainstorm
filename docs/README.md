## Documentation governance

### Purpose

This documentation set is organized so each rule has one canonical home and all other pages link to it.

### Canonical-source rules

- Keep `planning.md` as a navigation/index document, not a policy dump.
- Put object invariants and field-level source-of-truth rules in `docs/core-objects/*`.
- Put cross-cutting operational policy in `docs/policies/*`.
- Put implementation-domain module docs (auth/authz modules and similar runtime capability domains) in `docs/modules/*`.
- Put shared references (terms, enums, open questions, integration inventory) in `docs/reference/*`.
- Put UI behavior and surface-level requirements in `docs/ui-surfaces/*`.
- Put interface contracts in `docs/api/*`.
- Data contract conventions (naming, time/currency/nullability, enum usage) are canonical in [Data contract conventions](reference/data-contract-conventions.md).

### Anti-duplication rules

- If a rule already exists canonically, add a link instead of restating it.
- Avoid maintaining parallel state/action matrices in both object docs and UI docs.
- Use "canonical in ..." pointers when a page needs to depend on another page's rule.
- Do not keep inline unresolved TODO markers in canonical docs; move unresolved items to `docs/reference/open-questions.md`.

### Versioning and change policy

- Mark planned or provisional behavior explicitly with `v1`/`vNext` labels.
- When a decision moves from unresolved to final, update `docs/reference/key-decisions.md` and remove ambiguity language from dependent docs.
- If behavior changes after v1, update canonical docs first and then update dependent pointers/contracts.

### Update workflow

1. Add/modify canonical rule in its ownership file.
2. Update dependent pages with links only.
3. Add unresolved policy decisions to `docs/reference/open-questions.md`.
4. If a decision becomes final, move it to `docs/reference/key-decisions.md` and remove ambiguity language elsewhere.
