# Cursor Rules Library

A reusable, versioned set of **Cursor IDE rules** for consistent, high-quality development across projects.

## What’s inside
- Project-wide rules (quality, testing, observability, AI-assisted workflows)
- Stack rules (Express, NestJS, Django, FastAPI, React/Next, React Native, Flutter)
- Cross-cutting rules: **Database**, **Security**, **CI/CD**

## How to use this in your project

### Option A) Git Subtree (recommended for simplicity)
Vendored into your project’s `.cursor/rules` with easy updates.

```bash
# From your application repo
git remote add cursor-rules https://github.com/Ayush440v/cursor-rules-library.git

# Add subtree under .cursor/vendor/cursor-rules (no submodule headaches)
git subtree add --prefix .cursor/vendor/cursor-rules cursor-rules main --squash

# Sync updates later
git subtree pull --prefix .cursor/vendor/cursor-rules cursor-rules main --squash
```

Then copy/sync rules into your project’s active rules folder:
```bash
mkdir -p .cursor/rules
rsync -a .cursor/vendor/cursor-rules/.cursor/rules/ .cursor/rules/
```

Automate with a Makefile target:
```bash
make sync-cursor-rules
```

### Option B) Git Submodule (if you prefer pointers)
```bash
git submodule add https://github.com/Ayush440v/cursor-rules-library.git .cursor/vendor/cursor-rules
git submodule update --init --recursive
# Sync submodule
git submodule update --remote --merge
# Then rsync into .cursor/rules/ as above
```

> Cursor reads rules from `.cursor/rules/*.mdc`. Keeping the library vendored under `.cursor/vendor/` lets you sync upstream updates while controlling what’s **active** in your project.

## Developer workflow (using the rules)
1. Open your project in Cursor.
2. Ensure `.cursor/rules` contains the rules (copied from vendor).
3. Let Cursor auto-attach rules by `globs`, or call **@Cursor Rules** explicitly.
4. For new stacks or cross-cutting concerns, add/enable the matching `*.mdc`.

## Updating rules in this library
- See [`docs/usage/updating-rules.md`](docs/usage/updating-rules.md)

## Contributing
- Use feature branches and PRs.
- Follow **Conventional Commits**.
- Update docs under `docs/rules/...` as needed.
- CI must pass (lint/docs checks). See [`CONTRIBUTING.md`](CONTRIBUTING.md).
