---
name: build-docs
description: Builds the MkDocs site in strict mode to catch broken links and nav errors. Use after editing docs/ or mkdocs.yml.
---

From the repository root, as CI does:

```bash
uv run --no-project --python 3.12 --with-requirements requirements.txt mkdocs build --strict
```

`site/` is gitignored.
