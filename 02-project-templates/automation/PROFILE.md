# PSES Profile — Automation and Workflow

## Required considerations
- Document trigger, input, output, schedule, owner, permissions, and external services.
- Define idempotency and duplicate-event handling.
- Define retry, timeout, dead-letter/manual recovery, and alert behavior.
- Keep credentials in platform secret storage.
- Apply least privilege to connected accounts.
- Define how humans approve consequential actions such as external messages, payments, deletion, and irreversible actions. Document the authorized scope and verify the workflow stops outside it.
- Log execution IDs and outcomes without unnecessary personal data.
- Document rate limits, quotas, and expected operating cost.

## Release checklist

Complete the [shared production gate](../../05-quality-gates/deployment-checklist.md) before triggering production. Apply the following technology-specific checks as well.
- Test with synthetic input.
- Test duplicate events and failure/retry paths.
- Verify permissions and secret references.
- Confirm schedule and timezone.
- Confirm pause/disable procedure.
- Obtain approval before enabling production triggers.
