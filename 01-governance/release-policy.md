# Release and Deployment Policy

## Environments
Where practical, separate:
- Development: local work and synthetic data.
- Staging/test: production-like verification without live customer impact.
- Production: real users and data.

Small projects may not have all three environments. Document the actual arrangement and its risks.

## Release requirements
Before production:
- Acceptance criteria met.
- Relevant tests passed.
- Security-sensitive changes reviewed.
- Configuration and secrets verified without exposing values.
- Backup or recovery path confirmed for data-affecting changes.
- Deployment steps and rollback steps documented.
- Human owner explicitly approves the exact immutable commit or version, target environment, and production-triggering operation. Record the decision and evidence. Obtain fresh approval if any of these change.

## Deployment controls
- Check which commands, merges, pushes, tags, scheduled jobs, or trigger changes can activate production. Apply the [deployment gate](../05-quality-gates/deployment-checklist.md) before the first action that can do so.
- Do not mix unrelated changes in one release.
- Record version, date, changes, and known limitations.
- Verify health and critical workflows after deployment. On a failed smoke test, halt further rollout, notify the owner, and follow the approved rollback or recovery plan.

## Rollback
A rollback plan must state:
- What can be reverted.
- Whether data changes are reversible.
- Which backup can be restored, when restoration was verified, and what data loss or downtime recovery could cause.
- Who can execute recovery.
- What to verify after recovery.

A code rollback does not automatically reverse database or spreadsheet changes.
