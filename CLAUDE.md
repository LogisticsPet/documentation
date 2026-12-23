# LogisticsPet documentation — Claude Context

## Project type
Markdown documentation built with MkDocs. It has its own git repository, `LogisticsPet/documentation`, which is **public**: never commit secrets, tokens or account IDs.

## Publishing

`.github/workflows/docs.yml` builds the site and publishes it to `https://docs.logisticsonline.nl/` on push to `main` and daily. The repository's GitHub Pages source must be **GitHub Actions**.

## Layout

```
mkdocs.yml            ← theme, navigation, plugins, Markdown extensions
requirements.txt      ← Python packages for the build
docs/                 ← all published content; CNAME holds the custom domain
  infrastructure/     ← platform architecture, ADRs, CDKTF and Terraform modules (being retired)
  ci-cd/
  archive/            ← archived repositories
.claude/agents/       ← documentation-writer: page and style rules
.claude/skills/adr/   ← how to write or supersede an ADR
```

## Commands

Preview the site:
```bash
uv run --no-project --python 3.12 --with-requirements requirements.txt mkdocs serve
```

Check the build before committing:
```bash
uv run --no-project --python 3.12 --with-requirements requirements.txt mkdocs build --strict
```

## Rules
- Every page goes in `nav` in `mkdocs.yml`. Pages for archived repositories go in `docs/archive/`
- Diagrams are ` ```mermaid ` blocks
- READMEs from other repositories are embedded with `include-markdown`. Fix their content in the source repository
- Accepted ADRs are not edited; write a new one that supersedes the old one

## Toolchain
Material for MkDocs reaches end of life on 2027-05-05. Zensical is its successor.
