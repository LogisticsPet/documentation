# Terraform Modules

!!! warning "Being retired"
    This is part of the old CDKTF setup, which [ADR-0001](../adr/0001-replace-cdktf-with-crossplane.md) replaces with Crossplane. It is kept
    until the [new architecture](../platform/index.md) has been proven by live runs. Do not extend or deploy it.

## Purpose

This document provides an overview of the Terraform modules used to build the infrastructure for the project. Terraform modules encapsulate reusable infrastructure components, making it easier to manage, maintain, and scale infrastructure in a consistent and efficient manner. The purpose of this document is to provide a high-level understanding of the infrastructure components and their interactions, as well as to serve as a reference for the detailed configurations provided in separate documentation for each module.

## Modules Overview

- **[terraform-aws-vpc](./vpc/index.md)**  
  Description: Terraform configuration script to set up AWS VPC  
  Link to source code: [GitHub](https://github.com/LogisticsPet/terraform-aws-vpc)

- **[terraform-aws-route53](./route53/index.md)**   
  Description: Terraform configuration script to set up Public Route 53 zone for specified domain.  
  Link to source code: [GitHub](https://github.com/LogisticsPet/terraform-aws-route53)

- **[terraform-cloudflare-dns-records](./cloudflare/index.md)**   
  Description: Terraform configuration script to set up Cloudflare DNS delegation.  
  Link to source code: [GitHub](https://github.com/LogisticsPet/terraform-cloudflare-dns-records)

- **[terraform-aws-eks](./eks/index.md)**   
  Description: Terraform configuration script to set up Elastic Kubernetes Service Cluster (EKS) on AWS.   
  Link to source code: [GitHub](https://github.com/LogisticsPet/terraform-aws-eks)


## Interaction Overview

The [CDKTF stacks](../cdktf/index.md) call these modules and pass outputs between them.
