# Workflow: Code Review

Review the diff, not just the summary.

Check:
- Correctness against acceptance criteria.
- Regressions and backward compatibility.
- Security, privacy, and authorization.
- Error handling and boundary cases.
- Data integrity and concurrency.
- Performance and dependency impact.
- Tests and test quality.
- Documentation and maintainability.
- Accidental secrets, personal data, generated files, or unrelated changes.

Classify findings as Critical / High / Medium / Low. Cite file and line where possible. Do not silently modify code during a review-only task.
