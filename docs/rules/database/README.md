# Database Rules – Overview

**Goals:** predictable migrations, safe rollouts, and measurable performance.

Key highlights:
- Expand/Contract migration strategy with rollback steps.
- Index purpose documented in each migration.
- Query performance SLOs; slow query logs with correlation IDs.
- Idempotent writes for external-triggered flows.
- Backup + restore **tested monthly**, with RTO/RPO per datastore.

Editing guidance:
- Keep language vendor-neutral where possible.
- Provide examples for Postgres first; add NoSQL variants in separate sections if needed.
- Add links to migration examples in your org’s templates.
