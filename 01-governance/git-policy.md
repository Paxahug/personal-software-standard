# Git and Repository Policy

## Repository model
- GitHub is the canonical remote source of truth.
- The remote preserves pushed Git history. Maintain separate recovery for unpushed work, application data, and configuration stored outside Git.
- Use one repository per independently versioned product unless there is a clear monorepo reason.
- Keep secrets, customer exports, local databases, build output, and caches out of Git.

## Branching
For solo/small projects, use a lightweight model:
- `main`: stable, releasable state.
- `feat/<short-name>`: feature work.
- `fix/<short-name>`: bug fixes.
- `docs/<short-name>`: documentation-only work.

For small documentation changes, direct commits to `main` may be acceptable if branch protection is unavailable and the diff is reviewed.

## Commit messages
Use concise conventional prefixes:
- `feat:`
- `fix:`
- `docs:`
- `test:`
- `refactor:`
- `build:`
- `chore:`
- `security:`

Example: `fix: prevent duplicate booking assignment`

## Before commit
- Inspect `git status`.
- Review `git diff`.
- Run relevant checks.
- Before any push, inspect the content to be transferred, including outgoing commits, for secrets, personal data, local databases, and exports. Use a local scanner or equivalent manual review and record what was covered. Stop when exposure or the review scope is uncertain.
- Confirm no unrelated files are staged.

## Remote operations
- Do not commit, push, merge, tag, or release unless explicitly requested. Confirm the repository and target branch. Follow the release policy before any operation that triggers production.
- Never force-push shared branches without explicit approval.
- Protect `main` where GitHub plan/features permit.
- Use pull requests for material changes when practical.

## Recovery
Prefer revert commits over rewriting shared history. For uncommitted work, make a safe copy before attempting recovery. Never run destructive cleanup commands without understanding their effect.
