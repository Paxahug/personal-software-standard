# PSES Profile — API Backend

## Required considerations
- Document routes, methods, authentication, authorization, request/response schemas, and error codes.
- Validate all input and enforce authorization server-side.
- Define pagination, rate limiting, idempotency, and timeout behavior where relevant.
- Maintain backward compatibility or version breaking changes.
- Avoid leaking stack traces, secrets, or internal identifiers to clients.
- Add contract and integration tests for critical endpoints.
- Document migrations and rollback constraints.

## Release checklist

Complete the [shared production gate](../../05-quality-gates/deployment-checklist.md) before triggering production. Apply the following technology-specific checks as well.
- API contract updated.
- Authorization across roles and resource owners, and input validation, tested.
- Contract/integration tests pass.
- Rate limits and observability reviewed.
- Migration and rollback plan verified.
