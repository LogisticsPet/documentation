# Infrastructure

The infrastructure is defined as code with CloudFormation, Flux and Crossplane
([ADR-0001](adr/0001-replace-cdktf-with-crossplane.md)). See [Platform architecture](platform/index.md).

| Layer | Tooling |
|---|---|
| Seed of `core`: network, cluster, bootstrap IAM, Flux | CloudFormation and GitHub Actions |
| Cloud resources | Crossplane |
| Everything in the clusters | Flux and Kustomize |

`core` has been through one live create and destroy cycle; see [Status](platform/index.md#status).

The CDKTF stacks and Terraform modules used before are [archived](../archive/index.md#cdktf-modules).
