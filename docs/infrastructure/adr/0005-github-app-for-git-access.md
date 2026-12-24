# ADR-0005: One GitHub App for Git access from all platforms

- **Status:** Accepted
- **Date:** 2026-12-23
- **Deciders:** Platform/Infra team
- **Scope:** `cloud-bootstrap`, `platform-gitops`, `platform-apis`
- **Related:** [ADR-0002](0002-seed-core-from-cloud-bootstrap.md), [ADR-0003](0003-secrets-from-aws-secrets-manager-through-eso.md) (replaces the deploy keys in both), [ADR-0004](0004-core-control-plane-and-platform-api.md)

## Context

Flux pulls two private repositories, `platform-gitops` and `platform-apis`. ADR-0002 and ADR-0003 give each a deploy key: an SSH key that never expires, created and rotated per repository, with `known_hosts` to maintain. SSH must not be used for Git access from any platform. `core` has not been created yet, so nothing runs on those keys.

## Decision

Flux on every platform, `core` and child platforms, authenticates as one GitHub App made for this purpose.

- **App:** read access to contents, plus checks, and no webhook. Installed only on `platform-gitops` and `platform-apis`. It is separate from the app that CI uses to push commits.
- **Secrets:** `logistics/flux/github-app-client-id` and `github-app-private-key` in AWS Secrets Manager. They replace the `ssh-private-key` and `ssh-known-hosts` entries under `logistics/flux/` and `logistics/abstractions/`, and the `logistics/children/*` entries. The `secrets` stack creates them.
- **First boot of `core`:** the create script copies them into the Kubernetes Secret Flux reads; External Secrets Operator then takes it over, as in ADR-0002.
- **Child platforms:** External Secrets Operator on `core` writes `platforms/gitops-github-app`; the `FluxBootstrap` composition copies it to each child as `flux-system/flux-git-auth`.
- **Flux:** every `GitRepository` uses an HTTPS URL, `provider: github` and a Secret with the keys `githubAppClientID`, `githubAppPrivateKey` and `githubAppInstallationOwner` (`LogisticsPet`, not a secret). The app is identified by its client ID, and Flux looks up the installation and creates the installation tokens itself, so neither is stored. The `FluxBootstrap` API rejects other URLs.

## Consequences

**Positive:** one app and one pair of secrets for all platforms and both repositories; no SSH keys or `known_hosts`; the tokens Flux uses are short-lived.

**Negative:** every child administrator can read the app's private key, which does not expire. It gives the app's permissions on every repository the app is installed on, including `platform-apis` and any added later. With write access to checks, the holder could also report a passing check. Rotating the key after a leak affects `core` too. All platforms depend on the GitHub API to get tokens, and the app is configured by hand on GitHub.

**Neutral:** `core` and child platforms authenticate the same way.

## Revisit triggers

- Someone who must not have this access administers a child platform.
- The app gets more permissions or is installed on more repositories.
- A required status check starts to protect these repositories.
- `platform-apis` is delivered as an OCI artifact, leaving one repository.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Deploy key per repository (ADR-0002, ADR-0003) | Keys that never expire, one more per repository, and SSH must not be used |
| A second app for child platforms, installed only on `platform-gitops` | Another app and secrets to maintain; the access gained is read-only |
| Reuse the CI app | It can write; its private key on a cluster would give write access to the repositories |
| Personal access token | Tied to a person and expires |
