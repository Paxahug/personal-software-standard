# Workflow: Prepare and Verify a Release

1. Identify release scope, immutable revision, target environment, and the first action that can trigger production.
2. Verify changes, test evidence, security and configuration checks, and any accepted exceptions. Keep secret values out of evidence.
3. Confirm recovery steps, backup evidence where relevant, the operator, and the conditions to stop or roll back.
4. Complete the pre-release section of the [deployment gate](../05-quality-gates/deployment-checklist.md). Present the evidence and request explicit owner approval of the exact release, target, and operation before taking that action.
5. Execute only the approved steps. Stop if the revision, target, or operation changes.
6. Run health and smoke checks. If they fail, stop the rollout, notify the owner, and follow the approved recovery plan.
7. Record the actual deployment, checks, recovery actions if any, and final outcome.

Preparation and approval for a previous release do not authorize the current release.
