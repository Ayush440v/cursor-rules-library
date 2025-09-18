# Updating & Propagating Rules

## In this library
1. Create a branch: `feat/database-partitioning`.
2. Edit `.cursor/rules/*.mdc` and relevant docs.
3. Open PR → pass CI → merge to `main`.
4. Maintainer tags release: `git tag v1.2.0 && git push --tags`.

## In consuming projects

### If you used Subtree
```bash
git subtree pull --prefix .cursor/vendor/cursor-rules cursor-rules main --squash
rsync -a .cursor/vendor/cursor-rules/.cursor/rules/ .cursor/rules/
git commit -am "chore(rules): sync to cursor-rules v1.2.0"
```

### If you used Submodule
```bash
git submodule update --remote --merge .cursor/vendor/cursor-rules
rsync -a .cursor/vendor/cursor-rules/.cursor/rules/ .cursor/rules/
git commit -am "chore(rules): sync to cursor-rules v1.2.0"
```

Tip: add a `RULES_VERSION` file in your app repo to record which tag you synced to.
