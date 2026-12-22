# ADR-0005: GitHub App for Git access from `core`

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** Platform/Infra team
- **Scope:** `core-bootstrap`, `platform-gitops`, `platform-apis`
- **Related:** [ADR-0002](0002-seed-core-from-core-bootstrap.md), [ADR-0003](0003-secrets-from-aws-secrets-manager-through-eso.md) (replaces the `core` deploy keys in both)

## Context

Flux on `core` pulls two private repositories, `platform-gitops` and `platform-apis`. ADR-0002 and ADR-0003 give each a deploy key: an SSH key that never expires, created and rotated per repository. `core` has not been created yet, so nothing runs on those keys.

## Decision

Flux on `core` authenticates as a GitHub App made for this purpose.

- **App:** `Contents: Read-only` and no other permission, no webhook, installed only on `platform-gitops` and `platform-apis`. It is separate from the app that CI uses to push commits.
- **Secrets:** `logistics/flux/github-app-client-id` and `github-app-private-key` in AWS Secrets Manager. They replace the `ssh-private-key` and `ssh-known-hosts` entries under `logistics/flux/` and `logistics/abstractions/`. The `secrets` stack creates them.
- **First boot:** the create script copies them into the Kubernetes Secret Flux reads; External Secrets Operator then takes it over, as in ADR-0002.
- **Flux:** each `GitRepository` uses an HTTPS URL, `provider: github` and a Secret with the keys `githubAppClientID`, `githubAppPrivateKey` and `githubAppInstallationOwner` (`LogisticsPet`, not a secret). The app is identified by its client ID, and Flux looks up the installation and creates the installation tokens itself, so neither is stored.

Child platforms keep their deploy key (`logistics/children/*`) and never receive this app's private key.

## Consequences

**Positive:** one credential for both repositories; the tokens Flux uses are short-lived; no `known_hosts` to maintain.

**Negative:** the private key does not expire and reads every repository the app is installed on; `core` now depends on the GitHub API to get tokens; the app is configured by hand on GitHub.

**Neutral:** children and `core` authenticate differently.

## Revisit triggers

- `platform-apis` is delivered as an OCI artifact, leaving one repository.
- Child platforms need more than one repository or their own access rules.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Deploy key per repository (ADR-0002, ADR-0003) | Keys that never expire, one more per repository |
| Reuse the CI app | It can write; its private key on the cluster would give write access to the repositories |
| Personal access token | Tied to a person and expires |
