# Archive

Repositories that are archived on GitHub. They are read-only, no longer used and kept for reference.

## Container images

| Repository | What it did | Archived |
|---|---|---|
| [vault-init-image](vault-init-image.md) | Packer template for the Vault initialization image | 2025-01-02 |
| [consul-kv-operator](consul-kv-operator.md) | Packer template for the Consul KV Kubernetes operator | 2025-01-02 |

## Vault and Consul modules

| Repository | What it did | Archived |
|---|---|---|
| [terraform-aws-vault](https://github.com/LogisticsPet/terraform-aws-vault) | Vault cluster on EKS | 2025-01-02 |
| [terraform-aws-consul](https://github.com/LogisticsPet/terraform-aws-consul) | Consul cluster on EKS | 2025-01-02 |
| [terraform-vault-k8s-auth](https://github.com/LogisticsPet/terraform-vault-k8s-auth) | Kubernetes auth in Vault | 2025-01-02 |

## Cluster add-on modules

Cluster add-ons are now manifests in platform-gitops, or built into EKS Auto Mode.

| Repository | What it did | Archived |
|---|---|---|
| [terraform-aws-eks-ingress](https://github.com/LogisticsPet/terraform-aws-eks-ingress) | NGINX Ingress Controller on EKS | 2024-12-19 |
| [terraform-aws-eks-autoscaler](https://github.com/LogisticsPet/terraform-aws-eks-autoscaler) | EKS cluster autoscaler | 2024-12-19 |
| [terraform-kubernetes-cert-manager](https://github.com/LogisticsPet/terraform-kubernetes-cert-manager) | cert-manager | 2024-12-19 |
| [terraform-kubernetes-cert-manager-issuer](https://github.com/LogisticsPet/terraform-kubernetes-cert-manager-issuer) | cert-manager `ClusterIssuer` with ACME | 2024-12-19 |
| [terraform-kubernetes-external-dns](https://github.com/LogisticsPet/terraform-kubernetes-external-dns) | external-dns on EKS | 2024-12-19 |

## Argo CD and GitOps modules

Flux replaced Argo CD.

| Repository | What it did | Archived |
|---|---|---|
| [terraform-aws-argo-cd](https://github.com/LogisticsPet/terraform-aws-argo-cd) | Argo CD on EKS | 2026-03-27 |
| [terraform-helm-argo-provisioner](https://github.com/LogisticsPet/terraform-helm-argo-provisioner) | Argo CD resources | 2026-03-27 |
| [terraform-gitops-repo](https://github.com/LogisticsPet/terraform-gitops-repo) | GitOps repository creation | 2026-03-27 |

## Infrastructure stacks

| Repository | What it did | Archived |
|---|---|---|
| [terragrunt-stack](https://github.com/LogisticsPet/terragrunt-stack) | Terragrunt code for provisioning resources. Replaced by the [CDKTF stacks](cdk-tf-infra-stacks.md) | 2024-12-14 |
| [cdk-tf-infra-stacks](cdk-tf-infra-stacks.md) | CDKTF stacks that provisioned the bootstrap layer of a platform by calling the modules below | 2026-12-23 |

## CDKTF modules

The [CDKTF stacks](cdk-tf-infra-stacks.md) called these modules and passed outputs between them. CloudFormation
(cloud-bootstrap), Flux (platform-gitops) and Crossplane (platform-apis) replace the stacks and the modules
([ADR-0001](../infrastructure/adr/0001-replace-cdktf-with-crossplane.md)). The Terraform state stack and the
state buckets they used still exist in AWS.

| Repository | What it did | Archived |
|---|---|---|
| [terraform-aws-vpc](terraform-aws-vpc.md) | AWS VPC | 2026-12-23 |
| [terraform-aws-eks](terraform-aws-eks.md) | EKS cluster | 2026-12-23 |
| [terraform-aws-route53](terraform-aws-route53.md) | Public Route 53 zone for a domain | 2026-12-23 |
| [terraform-cloudflare-dns-records](terraform-cloudflare-dns-records.md) | Cloudflare DNS delegation | 2026-12-23 |
