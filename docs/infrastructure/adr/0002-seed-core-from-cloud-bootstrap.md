# ADR-0002: Seed `core` from a `cloud-bootstrap` repository

- **Status:** Accepted, partly superseded by [ADR-0005](0005-github-app-for-git-access.md) (Git access) and [ADR-0007](0007-central-ecr-outside-core.md) (ECR)
- **Date:** 2026-12-22
- **Deciders:** Platform/Infra team
- **Scope:** `aws-account-bootstrap` (renamed `cloud-bootstrap`), `platform-gitops`
- **Related:** ADR-0001

**Context.** Something must create `core` before Crossplane exists. Create and destroy are GitHub Actions buttons; nothing runs on a laptop.

**Decision.** `cloud-bootstrap` does the minimum: create the cluster, install Flux, and register `platform-gitops` with a deploy key from AWS Secrets Manager. Everything else is declared in `platform-gitops`.

| Repository | Holds | Deployed by |
|---|---|---|
| `cloud-bootstrap` | GitHub OIDC provider and role, secret entries | CloudFormation git sync on merge |
| `cloud-bootstrap` | `core.yaml` (network, EKS Auto Mode, identities needed to start), create and destroy scripts | **Core create** / **Core destroy** |
| `platform-gitops` | Everything in the cluster and every other cloud resource, including ECR repositories, the Route53 zone and the Cloudflare delegation | Flux and Crossplane |

**Create:** deploy the stack; install Flux; read `logistics/flux/ssh-private-key` and `ssh-known-hosts` into a Kubernetes Secret; publish the stack outputs as `platform-vars`; point Flux at `platform-gitops`. No checkout of `platform-gitops` is needed. External Secrets Operator, delivered by Flux, then takes over that Secret.

**Destroy:** refuse while child platforms exist; suspend Flux; remove workloads, load balancers and volumes; delete Crossplane resources (including the zone and delegation, not ECR); delete the stack.

- Crossplane never manages a resource that is in the stack.
- ECR repositories are Crossplane resources without the `Delete` management policy, so destroying `core` keeps them and their images; the next create adopts them by name. The existing empty repository's CloudFormation stack is deleted first.
- The deploy role is trusted only from `cloud-bootstrap` `main` and keeps scoped policies, including `SeedPolicy`; CDKTF-only policies are dropped once `core` is proven. ECR image pushes get their own role when needed, kept on destroy like the repositories.
- The Terraform state stacks are removed after CDKTF is deleted.

**Current state** (nothing run): a seed, scripts and buttons exist on platform-gitops `feature/eso`, not merged. To match this decision they move to `cloud-bootstrap`, the Cloudflare script and the zone move to Crossplane, and the script stops applying files from `platform-gitops`. Also missing: EKS version pin and support policy, console access entry, status report and leftover check, `cfn-lint`. Monitoring has no `StorageClass`.

**Consequences.**
- Positive: a small bootstrap; DNS is declared like everything else; `platform-gitops` needs no AWS credentials in GitHub; one button removes the idle cost.
- Negative: create succeeding no longer means the platform is ready, so it must wait for Flux; DNS cleanup depends on Crossplane still working during destroy; AWS only; destroy is imperative shell; anyone who can push to `platform-gitops` `main` still steers Crossplane's near-admin role; two zones instead of three, one NAT gateway, no VPC flow or control plane logs.

**Revisit if** `core` has to move off AWS or run permanently.

| Alternative | Why rejected |
|---|---|
| Seed template and scripts inside `platform-gitops` | Mixes AWS-credential workflows with cluster manifests |
| Whole bootstrap inside `platform-gitops` | A merge there could widen the deploy role |
| DNS delegation by script | Imperative code outside GitOps |
| Upbound hosted control plane | From $1,000 a month (not re-verified) |
| EKS Capabilities (managed ACK and kro) | AWS only, still needs a cluster |
