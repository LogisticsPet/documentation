# Infrastructure

The infrastructure is defined as code and built in two layers:

| Layer | Tooling | Documentation |
|---|---|---|
| Bootstrap: network, cluster, DNS, Flux | CDKTF, calling Terraform modules | [CDKTF stacks](cdktf/index.md), [Terraform modules](terraform/index.md) |
| Everything in the cluster | Flux, Kustomize, Crossplane | — |
