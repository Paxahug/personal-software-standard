# Example Adoption Notes — Lam House POS

This file is an example only. Verify every detail against the current repository and deployed system before treating it as authoritative.

## Suggested project profile
- Core: PSES universal.
- Additional profile: Google Apps Script.
- Additional profile: Web application if the POS frontend is a separate web app.
- Copy the selected profiles to `docs/profiles/google-apps-script.md` and, if applicable, `docs/profiles/web-app.md`. Register both in `docs/PROJECT-FACTS.md`.

## Initial discovery priorities
- Identify frontend repository and exact deployed version.
- Identify Apps Script project(s), deployments, libraries, and triggers.
- Inventory spreadsheet tabs and headers as a data dictionary.
- Map booking, check-in, service execution, billing, payment, commission, and reporting workflows.
- Identify production vs test spreadsheets and deployments.
- Record secret/configuration names without values.
- Document backup and rollback procedures.

## High-risk areas
- Booking and appointment state transitions.
- Billing, payment, discounts, and refunds.
- Employee commission calculations.
- Customer and employee personal data.
- Spreadsheet schema changes and concurrent writes.
- Apps Script deployments, triggers, and OAuth scopes.

## First milestone
Perform a read-only architecture and risk assessment. Do not modify or deploy production code during discovery.
