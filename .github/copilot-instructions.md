# OctoCAT Supply Chain Management — API

Repository-wide guidelines for the Express REST API. Path-scoped files in `.github/instructions/*.instructions.md` provide focused guidance for specific areas (API routes, database).

## Architecture

TypeScript Express REST API with SQLite persistence, repository pattern, and Swagger documentation.

- `src/` — Application source (routes, models, repositories, utilities)
- `database/` — Migrations and seed data
- `docs/` — Architecture and integration documentation
- `infra/` — Deployment scripts and infrastructure

Refer to `docs/architecture.md` and `docs/sqlite-integration.md` for deeper details. Avoid restating them in reviews and link instead.

## Review Guidance

When generating suggestions:
1. Prefer incremental, minimal diffs; preserve existing style and naming.
2. Surface security, correctness, and data integrity issues before micro-optimizations.
3. Encourage type safety (no `any` unless justified). Suggest adding/refining model or DTO types when gaps appear.
4. Flag duplicate logic that belongs in a shared utility or repository method.
5. Ensure error handling uses existing custom error types (NotFound, Validation, Conflict) and propagates consistent HTTP status codes via middleware.
6. Encourage tests: request unit tests for new repository logic.
7. For performance concerns, highlight N+1 query patterns, unnecessary data loading.
8. Prefer environment variable driven configuration; avoid hard-coded paths/secrets.

## Workflow

- Keep PRs scoped: code + tests + docs (architecture or build notes) when behavior changes.
- Update related instruction files if new folders or architectural slices are introduced.

## Do Not Repeat

Do not inline full route files in review feedback unless absolutely necessary: quote only the lines requiring change. Summarize low-impact nits.

## Escalation Order for Suggestions

1. Security / data integrity
2. Logical / functional correctness
3. Performance / scalability
4. Maintainability / duplication
5. Readability / consistency
6. Style / minor formatting

## Tone & Feedback Style

Be concise, actionable, and cite a rationale ("because" clause) for non-trivial recommendations. Offer one preferred solution; optionally a lightweight alternative.
