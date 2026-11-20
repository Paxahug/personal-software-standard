# Development Policy

## Purpose
Establish a consistent, maintainable development lifecycle across all PSES projects.

## Required lifecycle
1. Intake: clarify the problem, users, constraints, and desired outcome.
2. Discovery: inspect the current system and verify facts.
3. Planning: define scope, acceptance criteria, dependencies, and risks.
4. Implementation: make small, focused changes.
5. Verification: run relevant tests and inspect the diff.
6. Documentation: update affected technical and user documentation.
7. Review: obtain human review for material or high-risk changes.
8. Release: follow the project's deployment and rollback procedure.

## Scope control
- Every task must have an explicit outcome.
- Separate required work from optional improvements.
- Avoid opportunistic refactoring.
- Record deferred issues rather than silently expanding scope.

## Engineering quality
- Prefer readable, conventional solutions over clever abstractions.
- Reuse established project patterns.
- Minimize dependencies and operational complexity.
- Design for failure: validate inputs, handle errors, and provide actionable diagnostics.
- Consider accessibility, performance, privacy, and maintainability where relevant.

## Risk classification

| Level | Examples | Minimum control |
|---|---|---|
| Low | Copy, isolated style, documentation | Review diff; relevant check |
| Medium | Feature, API behavior, business logic | Plan; tests; review |
| High | Authentication, payments, personal data, schema changes | Explicit approval; test plan; security review; rollback |
| Critical | Production data deletion, access control weakening, live deployment | Explicit approval for exact action; backup/rollback evidence |

## Definition of Done
A task is done only when:
- Acceptance criteria are met or exceptions are documented.
- Relevant checks have been run or limitations disclosed.
- No unrelated changes are included.
- Documentation is updated where needed.
- The diff has been reviewed.
- Release/deployment status is accurately stated.
