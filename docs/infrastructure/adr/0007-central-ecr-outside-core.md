# ADR-0007: Central ECR outside `core`

- **Status:** Accepted
- **Date:** 2026-12-25
- **Deciders:** Platform/Infra team
- **Scope:** `cloud-bootstrap`, `platform-gitops`, `platform-apis`, `platform-portal`
- **Related:** partly supersedes [ADR-0001](0001-replace-cdktf-with-crossplane.md) and [ADR-0002](0002-seed-core-from-cloud-bootstrap.md)

## Context

The only ECR repository was created by Flux and Crossplane on `core`, so no image could be pushed while
`core` did not exist, or in a new AWS account. `core` is destroyed to stop its cost, and Backstage is hosted
outside it and needs its image first.

## Decision

CloudFormation also holds what must exist without `core`. ECR moves to `cloud-bootstrap`:
`aws/templates/ecr.yaml`, deployed by Git sync as stack `ecr` in `eu-central-1`.

| Topic | Decision |
|---|---|
| Layout | The account's private registry, one repository per image, named `logistics/<name>` |
| Push | One GitHub Actions role per source repository, trusted from its `main` only, limited to its own ECR repository |
| Lifetime | Every repository is retained when the stack or the resource is removed |
| Retention | Set per repository |
| Old `logistics` repository | Retired, not imported |

The first repository is `logistics/idp`, pushed from `platform-portal`. Crossplane no longer manages ECR.

## Consequences

**Positive:** images can be built and pushed without `core`; each pipeline can write to one repository only;
`platform-apis` needs one provider fewer.

**Negative:** a new image needs a change in `cloud-bootstrap`; a retained repository must be imported before a
recreated stack can own it; stored images cost money while `core` is down; another AWS account cannot pull
without a repository policy.

**Neutral:** `core` nodes and the Flux image reflector already had read access to ECR.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Flux and Crossplane on `core` | No repository without `core` |
| A repository in each system's stack | The first image could not be pushed before that stack exists |
| One repository with tag prefixes | Push access and retention could not be set per image |
