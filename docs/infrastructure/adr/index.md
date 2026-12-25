# Architecture Decision Records

ADRs capture significant, hard-to-reverse infrastructure decisions for
LogisticsPet: what was decided, why, and what was traded away. Each ADR is
immutable once accepted — if a decision changes, write a new ADR that
supersedes the old one rather than editing it in place.

## Index

| ID | Title | Status | Category | Date |
|---|---|---|---|---|
| [0001](0001-replace-cdktf-with-crossplane.md) | Replace CDKTF with Crossplane | Accepted, partly superseded by 0007 | Foundation | 2026-12-22 |
| [0002](0002-seed-core-from-cloud-bootstrap.md) | Seed `core` from a `cloud-bootstrap` repository | Accepted, partly superseded by 0005 and 0007 | Foundation | 2026-12-22 |
| [0003](0003-secrets-from-aws-secrets-manager-through-eso.md) | Secrets from AWS Secrets Manager through External Secrets Operator | Accepted, partly superseded by 0005 | Networking & Security | 2026-12-22 |
| [0004](0004-core-control-plane-and-platform-api.md) | `core` is the control plane; platforms are one `Platform` resource | Accepted | Multi-Platform | 2026-12-22 |
| [0005](0005-github-app-for-git-access.md) | One GitHub App for Git access from all platforms | Accepted | Networking & Security | 2026-12-23 |
| [0006](0006-github-organisation-managed-from-git.md) | The GitHub organisation is managed from Git | Accepted | Networking & Security | 2026-12-23 |
| [0007](0007-central-ecr-outside-core.md) | Central ECR outside `core` | Accepted | Foundation | 2026-12-25 |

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
- **Scope:** Affected GitHub repositories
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
