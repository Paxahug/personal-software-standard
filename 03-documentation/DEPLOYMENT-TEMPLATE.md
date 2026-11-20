# Deployment and Recovery

- Last verified against commit/version:
- Release owner and recovery operator:

## Environments
Document development, staging, and production targets. Record any merge, push, tag, trigger, or other action that starts a production release.

## Prerequisites
Access, permissions, tools, configuration names, backups.

## Release procedure
1. Confirm the immutable revision, target, and production-triggering action.
2. Review changes, test evidence, and any approved exceptions. For data-affecting changes, verify backup and restoration evidence.
3. Record the owner's approval and its scope before the first production-triggering action.
4. Deploy using verified project-specific steps.
5. Run health and smoke checks. Halt rollout and follow the approved recovery plan if checks fail.
6. Record the actual revision, target, time, check results, and final state.

## Rollback/recovery
- Trigger:
- Responsible person:
- Code rollback:
- Data recovery, including migration reversibility and expected loss or downtime:
- Backup and restoration evidence, if applicable:
- Verification:

## Operational contacts
Use role/team names, not personal secrets or private credentials.
