# CI/CD Rules – Overview

**Goals:** reproducibility, speed, and safe deploys.

Includes:
- Validate → Test → Build → Scan → Deploy → Post-deploy stages.
- Quality gates (tests, coverage, SAST/SCA, schema diffs).
- Canary and rollback guidance; artifact retention policy.
- Semver releases with conventional commits → auto-changelog.

Editing guidance:
- Provide a minimal pipeline plus optional gold standards.
- Keep provider-agnostic (GitHub Actions/GitLab/Jenkins) with adapters.
