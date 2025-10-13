# Security Architecture Notes

- **Branch protection**: main protected; required status checks (CI, SAST, secrets), required reviews (2), CODEOWNERS.
- **Environments**: staging/prod with required reviewers; prod requires manual approval and OIDC deploy.
- **Secrets**: use org/repo/environment secrets; prefer OIDC for cloud providers (short-lived creds).
- **CI hardening**:
  - Minimal `permissions` per workflow/job.
  - Pin third-party actions to commit SHA.
  - Avoid writing secrets to logs; mask environment variables.
  - Don't expose secrets to PRs from forks.
- **Dependencies**: Dependabot enabled; review PRs and changelogs.
- **Scanning**: CodeQL + Semgrep + Gitleaks + Trivy where applicable.
