# ADR-0003: Secrets from AWS Secrets Manager through External Secrets Operator

- **Status:** Accepted, partly superseded by [ADR-0005](0005-github-app-for-core-git-access.md) (Git access from `core`)
- **Date:** 2026-12-22
- **Deciders:** Platform/Infra team
- **Scope:** `core-bootstrap`, `platform-gitops`, `platform-apis`, `idp`
- **Related:** ADR-0002, ADR-0004

**Context.** `core`, child platforms and Backstage need Git deploy keys, a Cloudflare token and other credentials. Passing them by hand or through CI variables leaves copies.

**Decision.** AWS Secrets Manager is the only secret source, on every cloud. External Secrets Operator (ESO) turns entries into Kubernetes Secrets. The Cloudflare token is not a GitHub secret.

| Secret name | Used for |
|---|---|
| `logistics/{flux,abstractions,children}/ssh-private-key`, `ssh-known-hosts` | Git access for Flux, `platform-apis`, child platforms |
| `logistics/cloudflare/api-token` | DNS delegation, read in-cluster by Crossplane |
| `logistics/idp/github-oauth`, `session-secret` | Backstage |
| `logistics/platforms/<name>/*` | Child platform `<name>` |

- **Entries:** the `secrets` stack in `core-bootstrap` creates them, so destroying `core` never touches them. `Retain` on every entry, no values in the template. The `flux` entries already exist outside it.
- **On `core`:** EKS Pod Identity; `aws-secrets-manager` store for `flux-system` and `platforms`, `aws-secrets-manager-idp` (second role) for `idp`; namespaced `SecretStore`s off.
- **On children:** a `ClusterSecretStore` limited to `logistics/platforms/<name>/*`; AWS uses Pod Identity, Azure federates the AKS issuer to an IAM role, with no stored keys.
- **First boot:** see ADR-0002; the script creates the Git Secret and ESO later takes it over.

**Consequences.**
- Positive: one place to rotate; nothing secret in Git; no AWS key on any cluster.
- Negative: anyone who can create an `ExternalSecret` on a child can read all its secrets; no customer-managed KMS keys; platforms on other clouds depend on AWS; never run; ESO pinned to 3.0.0 (released 2026-12-18, tested on Kubernetes 1.37 only, not re-verified).
- Exception: local Backstage development passes values to Helm by hand.

**Revisit if** a child platform gets tenants that must not see each other's secrets.

| Alternative | Why rejected |
|---|---|
| Sealed Secrets or SOPS | Secrets stay in Git, though encrypted |
| Each cloud's own secret store | A second source to fill and rotate |
| IAM access keys on other clouds | Long-lived credential to rotate |
