# ADR-0001: Replace CDKTF with Crossplane

- **Status:** Accepted, partly superseded by [ADR-0007](0007-central-ecr-outside-core.md) (ECR)
- **Date:** 2026-12-22
- **Deciders:** Platform/Infra team
- **Scope:** `cdk-tf-infra-stacks`, `terraform-aws-vpc`, `terraform-aws-eks`, `terraform-aws-route53`, `terraform-cloudflare-dns-records`

**Context.** HashiCorp sunset and archived CDKTF ([repo](https://github.com/hashicorp/terraform-cdk), announced for 2025-12-10), so the provisioning layer needs a new tool. Platforms are required on different clouds. Requirements: less tooling, easy deprovisioning, stable tools unlikely to be archived, cloud agnostic where feasible, otherwise native to each cloud. The CDKTF-built `core` is already destroyed (checked 2026-12-22), so nothing live needs migrating.

**Options.**

| Criterion | CloudFormation | Crossplane |
|---|---|---|
| Clouds | AWS only; other clouds need another tool | Multi-cloud through one API |
| Tooling | Separate from the Flux delivery flow | Same Git and Flux flow as the tools and apps |
| State and drift | Managed by AWS; drift detection is opt-in | Held in the cluster; drift corrected continuously |
| Needs a running cluster | No | Yes |
| Deprovisioning | Delete the stack | Delete the resources while the cluster still runs |
| Cloudflare | No native resource type | Community provider |
| Maturity | AWS native | CNCF graduated, open source |
| Errors | Stack events | Harder to trace through compositions |

**Decision: Crossplane.** It is the only one of the two that is multi-cloud, and it already runs on the platform for IAM. It creates every cloud resource it can; Flux delivers what runs in the clusters. CDKTF, Terraform and the four modules are removed. CloudFormation is kept only for what Crossplane cannot create: the cluster it runs on and its prerequisites (ADR-0002).

**Migration.** Delete code only after 0002 is proven by two create/destroy cycles. Then archive `cdk-tf-infra-stacks` and the four `terraform-*` repositories, delete the Terraform state stacks and buckets (permanent), and update documentation and agent instructions.

**Consequences.**
- Positive: one way to declare cloud resources across clouds; no Terraform, CDKTF, Node, state files or modules.
- Negative: cloud resources depend on a running cluster; composition errors are harder to debug; no unit tests like the CDKTF stacks had.

**Revisit if** the first live run cannot create or cleanly delete resources, or multi-cloud stops being a requirement.
