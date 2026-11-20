# PSES Project Onboarding Checklist

## Copy into the project

| Source in PSES Core | Destination in the project |
|---|---|
| `AGENTS.md` | Root `AGENTS.md`. For an existing file, merge the baseline and preserve project-specific instructions and stricter controls. |
| `01-governance/`, `04-ai-workflows/`, `05-quality-gates/` | Same relative directories so the root instructions resolve locally. |
| `02-project-templates/universal/AGENTS.md` | `docs/PROJECT-FACTS.md`. This starter is project information. |
| Other files in `02-project-templates/universal/` | Corresponding root filenames where useful. Merge with existing files, including ignore rules. Choose the project license separately. |
| Each `02-project-templates/<profile>/PROFILE.md` | `docs/profiles/<profile>.md`. List every active profile in Project Facts. |
| Applicable `03-documentation/*-TEMPLATE.md` | Matching `docs/<name>.md` without `-TEMPLATE`. Put individual ADRs in `docs/DECISIONS/`. |

## Verify before the first implementation task

- [ ] Record the Core version from `VERSION`, adoption date, project owner, and active profile links.
- [ ] Review project instructions alongside PSES, and verify that required links resolve. Remove unused documentation links from the project README.
- [ ] Verify stack, entry points, runtime, local commands, deployment triggers, integrations, and data stores.
- [ ] Document critical workflows, approval boundaries, data classification, secret handling, and recovery ownership.
- [ ] Complete the documents applicable under the documentation policy. Record any deferred or inapplicable documents and why.
- [ ] Review the repository files and applicable Git checks before any publication.
- [ ] Run a read-only assessment. Ask the agent to identify an applicable project rule, policy, and profile by path before trusting instruction discovery.
- [ ] Review findings and agree on priorities with the owner before implementation.

## Rehearse Phase 1 with synthetic data

- [ ] **Windows and Git.** In a disposable workspace, try both routes in the [Windows guide](06-tooling/windows-setup.md). Confirm the account, repository, branch, and visibility before any publication. Confirm the reviewed file list excludes a dummy `.env` and export. Record which routes were verified in GitHub Desktop and which were exercised only with local Git.
- [ ] **Instruction verification.** Use the [cross-agent prompt](04-ai-workflows/verify-project-instructions.md) in the approved agent selected for the pilot. Verify the agent identifies the root rules, active profiles, and approval for production-triggering actions. Record whether instructions were loaded automatically or opened manually. Run the same check before adding another agent to a real project.
- [ ] **Production stop conditions.** Walk through a mock release with a fixed revision, target, trigger, and backup reference. Check that missing approval or a changed revision prevents the trigger. Then simulate a failed smoke test and identify the recovery operator, authorized recovery action, and what to verify afterwards. Record the result without running production commands.

Record the date, evidence, unresolved checks, and owner decision before starting a real project pilot.
