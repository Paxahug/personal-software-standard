# Recommended Tooling — Zero-Cost First

PSES does not mandate a specific tool. Select tools based on the project's stack and actual need.

| Need | Candidate | Notes |
|---|---|---|
| Source control | Git + GitHub | Canonical remote; private repo recommended for proprietary code |
| AI instructions | `AGENTS.md` | Portable plain-text baseline; tool support varies |
| Codebase understanding | Floorplan, code search, language server | Optional; verify compatibility with actual stack |
| Browser E2E | Playwright | Install only in web projects that need it |
| JS/TS unit tests | Vitest | Only for compatible JS/TS projects |
| Secret scanning | Gitleaks | Run locally or in CI; does not replace secret rotation |
| Static analysis | Semgrep / native linters | Choose rules for the actual language |
| CI | GitHub Actions | Optional; review usage limits and avoid exposing secrets |
| API docs | OpenAPI + Redoc | Use when APIs justify a formal contract |

Avoid installing multiple overlapping tools. Do not run Docker or local AI models unless a project has a demonstrated need.
