# Production Deployment Gate

## Before the first production-triggering action

- [ ] Immutable version or commit, target environment, and triggering action identified.
- [ ] Test, review, security, configuration, and smoke-test evidence ready. Any exceptions are recorded with owner acceptance.
- [ ] Deployment steps and rollback thresholds verified. A recovery operator is assigned.
- [ ] For data-affecting changes, backup and restoration evidence verified. Record migration reversibility and recovery impact.
- [ ] Release notes prepared.
- [ ] Explicit owner approval recorded for this exact release, target, and triggering action.

## After deployment

- [ ] Record the time, actual revision, target, and operation.
- [ ] Run health and smoke checks. If they fail, halt rollout, notify the owner, and follow the approved recovery plan.
- [ ] Record results, any recovery actions, and final state.
