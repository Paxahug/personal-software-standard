# Workflow: Debug an Issue

1. Capture exact error, reproduction steps, environment, and time.
2. Reproduce safely without production data where possible.
3. Inspect logs and trace the failing path.
4. Form a hypothesis and identify evidence that would confirm/refute it.
5. Find root cause; do not mask symptoms with broad exception handling.
6. Propose a minimal fix and regression test.
7. Implement only within approved scope.
8. Verify the fix and report any untested conditions.

Never expose secrets or personal data in logs or reports.
