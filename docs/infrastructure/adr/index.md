# Architecture Decision Records

ADRs capture significant, hard-to-reverse infrastructure decisions for
LogisticsPet: what was decided, why, and what was traded away. Each ADR is
immutable once accepted — if a decision changes, write a new ADR that
supersedes the old one rather than editing it in place.

## Index

| ID | Title | Status | Category | Date |
|---|---|---|---|---|

## Writing a new ADR

1. Pick the next number: one above the highest existing file in this
   directory.
2. Create `NNNN-kebab-case-title.md` using the template below.
3. Add a row to the table above.
4. Add it under the correct category group in the `nav` section of `mkdocs.yml`.

### Template

```markdown
# ADR-NNNN: Short title

- **Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXXX
- **Date:** YYYY-MM-DD
- **Deciders:** Team or role
- **Scope:** Affected directories or components
- **Related:** Links to related ADRs

## Context

What problem were we solving? What forces were in play?

## Decision

What was decided, and what does the implementation look like?

## Consequences

**Positive:** ...
**Negative:** ...
**Neutral:** ...

## Revisit triggers (optional)

When should this decision be reconsidered?

## Alternatives considered

| Alternative | Why rejected |
|---|---|
```

### Category groups

- **Foundation** — core tooling choices (CDKTF/Terraform, Flux, Crossplane, EKS)
- **Networking & Security** — Istio, cert-manager, network policies
- **Multi-Platform** — account topology, CIDR, state backend
- **Observability** — monitoring, logging, tracing
