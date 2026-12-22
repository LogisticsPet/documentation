# ADR-0004: `core` is the control plane; platforms are one `Platform` resource

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** Platform/Infra team
- **Scope:** `crossplane-abstractions`, `platform-gitops`
- **Related:** ADR-0001, ADR-0002, ADR-0003

**Context.** Platforms are required on different clouds, from one API.

**Decision.** `core` runs our own Crossplane 2.5 and Flux. All other platforms are managed by it as GitOps resources.

| Topic | Decision |
|---|---|
| Project | `crossplane-abstractions`: XRDs, Compositions |
| API | Namespaced `Platform`, `platform.logisticsonline.nl/v1alpha1`, no claims |
| Fields | `provider` (`aws`/`azure`), `region`, `cidr` (private /16), `size` (small/medium/large); the first three immutable |
| Providers | `crossplane-contrib`; Cloudflare from a community build (`wildbitca`) |
| Child platforms | Run Flux, not Crossplane; reconcile `children/base/` by default |
| Source of truth | `Platform` manifests in platform-gitops `fleet/`, by hand or later from Backstage; name `core` is reserved |
| DNS | `logisticsonline.nl` on Cloudflare, one delegated subdomain per platform |

A `Platform` composes `Network`, `Cluster` (EKS Auto Mode or AKS with node auto-provisioning), `FluxBootstrap`, `DNSZone` (the cloud's DNS service), `ExternalDNS`, `CertManager`, `NodeScaling` and `SecretsAccess`.

**Current state.** Verified only offline (rendering and CRD schemas). Never run against a cloud; no Azure subscription yet.

**Consequences.**
- Positive: one resource creates a platform on any supported cloud; children need no Crossplane or admin role.
- Negative: `core` holds all cloud identities and child kubeconfigs, and a bad Composition reaches every platform (no staged rollout); losing `core` loses the record of platform resources; every cloud resource is maintained once per cloud.
- Open: both repositories declare the AWS family and IAM providers; the destroy guard ignores a standalone `Network` or `Cluster`; rebuilding `core` changes its OIDC issuer, so federated credentials on other clouds must be updated.

**Revisit if** the first live run fails on any cloud, or platforms are too rare to justify a control plane.

| Alternative | Why rejected |
|---|---|
| `core` outside the control plane (earlier proposal) | Two ways of provisioning |
| Crossplane 1.x claims (earlier proposal) | Replaced by namespaced resources in 2.x |
| Crossplane on every child platform | More installations and admin roles |
| Own Kubernetes controller | Rebuilds what providers already do |
