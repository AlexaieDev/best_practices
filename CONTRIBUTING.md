# Contributing & Secure Development Guidelines

## Branching model (trunk-based recommended)
- Default branch: `main` (protected).
- Short-lived feature branches from `main`:
  - `feat/<ticket>-short-desc`
  - `fix/<ticket>-short-desc`
  - `chore/<desc>`, `docs/<desc>`, `sec/<desc>` for security hardening
- **No direct commits to `main`**. Always via PR with green CI and approvals.
- **Merge method**: prefer **squash merge** for clean history. Rebase locally if needed.

## Pull Requests
- Keep PRs small and focused. Include a clear description, risk assessment, and test evidence.
- **Required**: 1–2 approvals (incl. CODEOWNERS when touching owned paths).
- Resolve all comments and conversations before merge.
- CI must pass: tests, lint, SAST, secrets, deps. Keep branch up-to-date.

## Commit messages
- Follow **Conventional Commits**: e.g., `feat(ui): add dark mode toggle`, `fix(api): handle 401`.
- Reference tickets (e.g., JIRA) in the footer.

## Secrets & credentials
- **Never** commit secrets. Use environment secrets or OIDC (see `deploy-prod.yml` example).
- Run pre-commit hooks to detect leaks before pushing.

## Dependency hygiene
- Keep dependencies minimal and pinned. Let Dependabot open PRs; review carefully.
- Avoid abandoned packages; prefer vendors with security track records.

## Secure coding checklist (quick)
- Validate all inputs; fail closed.
- Principle of least privilege (tokens, cloud roles, DB users).
- Store secrets in env or KMS; rotate regularly.
- Log security-relevant events (authz failures, admin actions). Avoid logging secrets.
- Review dangerous patterns (command exec, deserialization, SQL queries).

