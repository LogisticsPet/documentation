---
name: adr
description: Write, update or supersede an Architecture Decision Record in this documentation repository. Use when the user asks for an ADR, asks to record or write down a design decision, or changes a decision an existing ADR covers.
---

# Architecture Decision Records

ADRs live in `docs/infrastructure/adr/`. Its `index.md` holds the template, the category groups and the numbering rule. Read it first and follow it; do not restate or vary the template.

If `index.md` is missing, stop and tell the user. Never create a new index or restart numbering.

## Before writing

1. Collect the decision from the conversation: the problem, the forces in play, the choice made, and each alternative with the reason it was rejected. Ask for what is missing instead of inventing it.
2. Read the existing ADRs on the same subject. Decide whether this is a new decision or one that supersedes an older ADR.
3. Check claims about the implementation against the source. The code lives in other repositories, listed in `.claude/agents/documentation-writer.md`.

## Writing

1. Follow "Writing a new ADR" in `index.md`: next number, file, index row, `nav` entry in `mkdocs.yml`.
2. Use `Proposed` unless the user says the decision is accepted.
3. Record the drawbacks of the chosen option, not only the benefits.
4. This repository is public: no secrets, tokens or account IDs.

## Changing a decision

An accepted ADR's content is not edited. Write a new ADR, link the two under **Related**, and update only the old one's status line and index row to say it is superseded, fully or partly.

## Check

Run from the repository root and fix every warning:

```bash
uv run --no-project --python 3.12 --with-requirements requirements.txt mkdocs build --strict
```
