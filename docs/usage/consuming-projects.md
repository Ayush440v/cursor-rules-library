# Using This Library in Your Project

## Recommended: Git Subtree
```bash
git remote add cursor-rules https://github.com/Ayush440v/cursor-rules-library.git
git subtree add --prefix .cursor/vendor/cursor-rules cursor-rules main --squash
```
Sync updates later:
```bash
git subtree pull --prefix .cursor/vendor/cursor-rules cursor-rules main --squash
rsync -a .cursor/vendor/cursor-rules/.cursor/rules/ .cursor/rules/
```

## Alternative: Git Submodule
```bash
git submodule add https://github.com/Ayush440v/cursor-rules-library.git .cursor/vendor/cursor-rules
git submodule update --init --recursive
git submodule update --remote --merge
rsync -a .cursor/vendor/cursor-rules/.cursor/rules/ .cursor/rules/
```

> Cursor reads rules from `.cursor/rules/*.mdc`. Keep vendor and active rules separate to control what’s applied.
