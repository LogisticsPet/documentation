# Platform architecture

!!! note "Implemented, not yet run live"
    This design is implemented and checked offline only. It has never run against AWS or a cluster,
    so treat the behaviour described here as intended, not proven.

A **platform** is a Kubernetes cluster. `core` is the control plane: it runs Crossplane and Flux and
creates every other platform. The decisions behind this are in the [ADRs](../adr/index.md).

```mermaid
flowchart TD
    BUTTONS["core-bootstrap<br/>Core create / Core destroy"] --> SEED["CloudFormation stack<br/>network, EKS Auto Mode, bootstrap IAM"]
    BUTTONS --> FLUX["Flux on core"]
    SEED --> FLUX
    FLUX -->|GitHub App| GITOPS["platform-gitops"]
    FLUX -->|GitHub App| APIS["platform-apis"]
    FLUX --> TOOLS["Crossplane, External Secrets,<br/>platform tools"]
    TOOLS --> CLOUD["ECR, DNS zone, tool IAM, S3"]
    TOOLS --> CHILD["Child platforms"]
    SM["AWS Secrets Manager"] --> TOOLS
```

## Repositories

| Repository | Holds |
|---|---|
| [core-bootstrap](https://github.com/LogisticsPet/core-bootstrap) | GitHub OIDC role, secret entries, the `core` seed stack, and the create and destroy workflows. See [CloudFormation bootstrap](../../ci-cd/cloud-formation/index.md) |
| `platform-gitops` (private) | What Flux keeps applying on `core`: tools and their IAM roles, ECR, DNS, the child platforms and what they reconcile |
| `platform-apis` (private) | Crossplane definitions and Compositions of the `Platform` API |

CloudFormation creates only what Flux and Crossplane cannot create for themselves. Crossplane never
manages a resource of that stack.

## Creating and destroying `core`

Both are GitHub Actions workflows in `core-bootstrap`. `core` runs in `eu-central-1`.

**Core create** deploys the stack, installs Flux, publishes the stack outputs to the cluster, creates
the Git credentials and points Flux at `platform-gitops`. Flux does the rest, in order.

| Flux Kustomization | Applies |
|---|---|
| `platform-bootstrap` | Crossplane and External Secrets Operator |
| `platform-providers` | Crossplane providers, secret stores, settings of child platforms |
| `platform` | Platform tools and their IAM roles |
| `platform-apis-*` | The `Platform` API from `platform-apis` |
| `core-ecr`, `core-dns` | The image repository and the DNS zone of `core` |
| `platform-post` | What needs the zone ID: DNS policies and the certificate issuer |
| `apps`, `fleet` | Workloads and child platforms |

**Core destroy** refuses while a child platform exists. Otherwise it suspends Flux, removes
workloads, load balancers and volumes, deletes what Crossplane created and then the stack, and checks
for leftovers. The image repository and the secret entries are kept.

## Secrets and Git access

[AWS Secrets Manager](../adr/0003-secrets-from-aws-secrets-manager-through-eso.md) is the only source
of secrets. External Secrets Operator turns entries into Kubernetes Secrets, using EKS Pod Identity.
Values are entered in the AWS console and are never in Git.

| Who | Reads Git with |
|---|---|
| `core` | A [GitHub App](../adr/0005-github-app-for-git-access.md) with read-only access to `platform-gitops` and `platform-apis` |
| Child platforms | The [same app](../adr/0005-github-app-for-git-access.md) |

## DNS

The root domain `logisticsonline.nl` is on Cloudflare. Each platform gets a delegated Route53 zone,
created by Crossplane: `platform.logisticsonline.nl` for `core` and `<name>.logisticsonline.nl` for a
child platform. The names `core` and `platform` are reserved.

## Child platforms

A child platform is one [`Platform` resource](../adr/0004-core-control-plane-and-platform-api.md)
in `fleet/` of `platform-gitops`. It creates the network, an EKS Auto Mode cluster, Flux, a DNS zone
and add-ons. Children run Flux but not Crossplane. Only AWS is supported for now.

## Platform tools

cert-manager, external-dns, Istio, External Secrets Operator and monitoring (kube-prometheus-stack
and the community Loki chart).

## Known gaps

- No log shipper or Loki datasource yet, and Prometheus has no persistent storage.
- No egress network policies.
- A change in `platform-apis` reaches every child platform at once.
