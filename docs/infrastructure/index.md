# Infrastructure

The infrastructure is defined as code. It is moving from CDKTF to CloudFormation and Crossplane
([ADR-0001](adr/0001-replace-cdktf-with-crossplane.md)).

## New setup

Implemented, not yet run live. See [Platform architecture](platform/index.md).

| Layer | Tooling |
|---|---|
| Seed of `core`: network, cluster, bootstrap IAM, Flux | CloudFormation and GitHub Actions |
| Cloud resources | Crossplane |
| Everything in the clusters | Flux and Kustomize |

## Being retired

The old bootstrap layer: [CDKTF stacks](cdktf/index.md) calling [Terraform modules](terraform/index.md).
