# PSES Profile — Web Application

## Required considerations
- Identify framework, build system, routes, entry points, state management, API clients, and hosting.
- Define supported browsers and responsive breakpoints.
- Validate accessibility basics: labels, keyboard access, focus states, contrast, and semantic structure.
- Define loading, empty, success, and error states.
- Test critical user journeys with browser automation where practical.
- Check bundle size and performance before adding large dependencies.
- Keep client-side secrets out of the bundle.

## Release checklist

Complete the [shared production gate](../../05-quality-gates/deployment-checklist.md) before triggering production. Apply the following technology-specific checks as well.
- Build succeeds.
- Unit and relevant E2E tests pass.
- Responsive smoke test completed.
- Environment variables verified by name, not exposed by value.
- Preview or staging reviewed. If unavailable, record the manual checks and owner approval of residual release risk.
- Production release approved.
