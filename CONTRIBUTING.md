# Contributing

## Branching
- Create a branch from `main`: `feat/<area>`, `fix/<area>`, or `docs/<area>`.
- Keep PRs small and focused (<400 LOC diff suggested).

## Commits — Conventional Commits
- `feat(database): add partitioning guidance`
- `fix(security): correct csp example`
- `docs(ci-cd): add canary rollout steps`

## PR requirements
- Describe **intent & scope**.
- If changing rules, include a brief **Why** and examples.
- Update related docs in `docs/rules/...`.
- CI must pass (lint, link-check).

## Releases
- Maintainers tag releases with **semver**: `vX.Y.Z`.
- Auto-generate `CHANGELOG.md` on release.
