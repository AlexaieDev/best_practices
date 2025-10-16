# Secure GitHub Repo Template

A production-ready starting point with security-by-default for teams.

## What’s included
- Standard repo layout (.github, workflows, CODEOWNERS, templates)
- CI: tests, lint, SAST (Semgrep), dependency audits, secret scanning (Gitleaks), optional container/IaC scan (Trivy)
- Code scanning (CodeQL) + SARIF upload
- Dependabot updates (npm, pip, GitHub Actions)
- Pre-commit hooks (detect-secrets, basic hygiene)
- Branch/merge conventions (documented in CONTRIBUTING.md)
- Security policy (SECURITY.md) and CODEOWNERS

> alexhen.work@gmail.com
>
Secure-by-Default Repo Template

A production-ready starter focused on sane defaults and guardrails: opinionated CI, secret/term detection, branch protection, and contributor experience (pre-commit). Copy/paste friendly and minimal ceremony.

What’s Included

CI (.github/workflows/ci.yml)

unit_and_lint: Node (if package.json) and Python (if requirements.txt) lint/tests.

sast_and_secrets: Semgrep (SAST), Gitleaks (secret scanning), Trivy FS (optional).

Forbidden terms gate (.github/workflows/forbidden-terms.yml)

Blocks PRs if forbidden terms appear in:

code diff (added lines only, with safe-path exclusions),

commit messages in the PR range,

PR title/body.

Terms live in .github/forbidden-terms.txt (regex, one per line).

Security hygiene

CODEOWNERS, SECURITY.md, CONTRIBUTING.md, README.md, docs/.

gitleaks configured via .gitleaks.toml (UTF-8, no BOM).

Dev ergonomics

pre-commit hooks: whitespace/EOF/YAML fixes + detect-secrets.

.editorconfig, .gitattributes, .gitignore.

Required GitHub Settings (per repo)

Settings → Branches → Branch protection rules → main

 Require a pull request before merging (minimum 1 approval)

 Require status checks to pass and select:

CI / unit_and_lint

CI / sast_and_secrets

Forbidden terms gate / scan

 Require linear history

 Block force pushes

 Do not allow bypassing the above settings

Optional (Org/Pro): Require review from Code Owners.

Security → Dependabot

 Enable Dependabot alerts (free).
.github/dependabot.yml is already present.

Local Developer Setup
# 1) Install pre-commit once (dev machine)
pip install pre-commit            # or use pipx
pre-commit install                # installs the git hook
pre-commit run --all-files        # run hooks on the entire tree

# 2) Typical contribution flow
git checkout -b feat/my-change
# edit files…
git add -A
git commit -m "feat: my change"   # hooks will auto-fix whitespace/EOF/YAML etc.
git push -u origin feat/my-change
# open PR → CI + gates run automatically

CI Jobs (What They Enforce)
CI / unit_and_lint

If Node detected (package.json):

npm ci, npm run lint (if present), npm test (if present).

If Python detected (requirements.txt):

pip install -r requirements.txt

pytest (if present)

pip-audit (advisory scan; non-blocking unless configured strict)

CI / sast_and_secrets

Semgrep ruleset p/ci (lightweight SAST).

Gitleaks with repo-specific config (.gitleaks.toml).

Trivy filesystem scan (optional; runs only if Dockerfile or *.tf found).

Forbidden terms gate / scan

Builds a regex from .github/forbidden-terms.txt.

Fails if matches found in:

Diff (added lines only), excluding “safe” paths:

.github/forbidden-terms.txt, .gitleaks.toml,

.github/PULL_REQUEST_TEMPLATE.md, .github/ISSUE_TEMPLATE/,

docs/

Commit messages in PR range.

PR title/body.

Tune terms by editing .github/forbidden-terms.txt (regex; one per line).
Example entries:

\bpassword\b
\bsecret\b
api[_-]?key
\bprivate[_-]?key\b
\bclient[_-]?secret\b

Common Failures & How to Fix
❌ Forbidden terms in diff

Remove/rename the term or relocate to a safe path (e.g., docs/) if it’s literal documentation.

Commit the change; CI re-runs.

❌ Forbidden terms in commit messages

Rewrite PR history to drop/clean messages:

git fetch origin
git checkout <your-branch>
git reset --mixed origin/main     # keep changes staged; drop local history
git add -A
git commit -m "docs: remove placeholder from README"
git push --force-with-lease

❌ Forbidden terms in PR title/body

Edit PR title/description to a safe message, e.g.,
docs: remove placeholder from README.

❌ Gitleaks false positive

Add precise allowlist to .gitleaks.toml (new PR), then re-run.

First-Time Validation (Happy Path)
# Create a benign PR to confirm green pipeline
git checkout -b chore/readme-touch
echo "" >> README.md
git add README.md
git commit -m "docs: minor README touch"
git push -u origin chore/readme-touch
# open PR → all checks should pass → Squash and merge

Using This as a Template

For new repositories:

Click Use this template in GitHub.

Recreate Branch protection (rules are per-repo).

Update .github/forbidden-terms.txt with your org’s terms.

Enable Dependabot alerts.

Runbook (Quick Reference)

Re-run a failed job: Actions → select run → Re-run jobs.

See why a gate failed: open the job → check the exact step (Diff scan, Commit messages, PR title/body).

Rotate a leaked credential immediately; clean history via rebase/reset as shown above.

License / Security Contact

See SECURITY.md for reporting guidelines and CONTRIBUTING.md for contribution rules.
