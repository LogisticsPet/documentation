# CDKTF stacks

!!! warning "Being retired"
    This is part of the old CDKTF setup, which [ADR-0001](../adr/0001-replace-cdktf-with-crossplane.md) replaces with Crossplane. It is kept
    until the [new architecture](../platform/index.md) has been proven by live runs. Do not extend or deploy it.

CDKTF stacks provision the bootstrap layer of a platform by calling the [Terraform modules](../terraform/index.md).

{%
  include-markdown "https://raw.githubusercontent.com/LogisticsPet/cdk-tf-infra-stacks/refs/heads/main/README.md"
%}
