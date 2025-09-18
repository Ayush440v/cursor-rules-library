# Security Rules – Overview

**Goals:** Least privilege, deterministic hardening, and auditability.

Covers:
- Secrets handling, OIDC/JWT, RBAC/ABAC patterns.
- CSP/HSTS headers and upload hygiene.
- SAST/SCA gates; dependency auto-PRs with expiry on ignores.
- Threat modeling notes per feature; incident runbooks.

Editing guidance:
- Avoid vendor lock-in; recommend classes of tools with 1–2 examples.
- Include short PR-ready checklists for reviewers.
