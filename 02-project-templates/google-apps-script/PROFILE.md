# PSES Profile — Google Apps Script

## Required considerations
- Document script projects, deployments, libraries, triggers, scopes, and external services.
- Document every spreadsheet tab used as a table: name, primary key, columns, data types, ownership, and retention.
- Treat spreadsheet headers and column positions as schema; validate them before writes.
- Use `LockService` where concurrent execution could cause duplicate or conflicting writes.
- Handle Apps Script quotas, execution timeouts, retries, and partial failures.
- Separate test and production spreadsheets/projects where feasible.
- Never log tokens, customer personal data, or payment details.
- Record deployment IDs and versions in protected operational documentation, but do not expose credentials.
- Test API handlers with synthetic fixtures and a test spreadsheet.
- Document triggers and their owner account; triggers can fail when account permissions change.

## Release checklist

Complete the [shared production gate](../../05-quality-gates/deployment-checklist.md) before triggering production. Apply the following technology-specific checks as well.
- Confirm target Apps Script project and deployment.
- Confirm target spreadsheet and environment.
- Back up affected sheets before schema/data migration.
- Verify OAuth scopes and external service permissions.
- Deploy a versioned release.
- Run a smoke test for critical workflows.
- Verify recovery for both the prior script version and affected Sheets data.
