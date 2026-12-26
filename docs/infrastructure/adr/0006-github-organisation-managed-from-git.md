# ADR-0006: The GitHub organisation is managed from Git

- **Status:** Accepted
- **Date:** 2026-12-23
- **Updated:** 2026-12-26: **Core destroy** stays allowed, keeps everything in GitHub, and the next **Core create** adopts it
- **Deciders:** Platform/Infra team
- **Scope:** `platform-gitops`, `platform-apis`, `cloud-bootstrap`, `idp`, `documentation`
- **Related:** [ADR-0001](0001-replace-cdktf-with-crossplane.md), [ADR-0002](0002-seed-core-from-cloud-bootstrap.md), [ADR-0003](0003-secrets-from-aws-secrets-manager-through-eso.md), [ADR-0004](0004-core-control-plane-and-platform-api.md)

## Context

The GitHub organisation holds the code that `core` and every platform run from, so its settings are part of the infrastructure. They are changed by hand, with no review or record, and access to the platform has no model yet. Backstage will have permission control built on it.

Repositories, their rules, teams and members should be declared in Git and applied by Crossplane. This is also what Backstage needs to later create repositories and teams and add members.

The forces:

- The organisation is on GitHub Free and no paid upgrade is planned. It has no organisation-wide rulesets, and private repositories get no rulesets, branch protection or CODEOWNERS enforcement.
- The organisation has a single owner, who cannot approve their own pull requests.
- As much as possible is done in code.
- `core` is destroyed to stop its cost and created again. Neither may delete or duplicate anything in GitHub.

Nothing described here is built.

## Decision

### Public repositories

`platform-gitops`, `platform-apis` and `idp` become public, so that rulesets apply to them. Before a repository is made public, its full history is checked for secrets and personal data, and cleaned if needed. An AWS account ID is not a secret and does not block publishing.

Other private repositories, such as the service repositories, stay private and get no ruleset. They are covered by teams and grants only.

### Source of truth

A `github/` folder in `platform-gitops`, next to `fleet/`:

| What | Declared as |
|---|---|
| Repository and its two rulesets | `GitHubRepository`, a new API in `platform-apis` |
| Team, its members and repository grants | `Team`, `TeamMembership` and `TeamRepository` of `provider-upjet-github`, one file per team |
| Organisation membership | `Membership` of `provider-upjet-github` |
| Actions permissions | resources of `provider-upjet-github` |
| Other organisation settings | a `provider-terraform` `Workspace` with `github_organization_settings` |

Repositories get an own API so that a new one cannot be declared without the baseline. Teams are plain resources, without an API on top, and flat: no parent teams.

`provider-upjet-github` has no resource for organisation settings, which is why `provider-terraform` is used for them. The billing email that resource requires is read from a Secret, not written to Git.

### Baseline

| Level | Rule |
|---|---|
| Public repository | Ruleset `review` on the default branch: pull request with 1 approval and code owner review. The organisation owner bypasses it, on pull requests only |
| Public repository | Ruleset `integrity` on the default branch: status checks where the repository has CI, no force push, no deletion. No bypass actors |
| Public repository | Secret scanning with push protection, Dependabot alerts |
| Organisation | No default repository permission: access comes from teams |
| Organisation | Members cannot create repositories |
| Organisation | GitHub Actions limited to what the repositories use, read-only token by default |

The owner is code owner of every public repository (`CODEOWNERS`, committed through a pull request). A bypass skips every rule of its ruleset, so there are two: the owner can merge their own pull request, but not push directly or merge with failing checks. No app is a bypass actor, so no app can merge without the owner's approval.

Both rulesets cover the default branch only, which changes through pull requests alone. Other branches allow force pushes, so commits can be squashed locally and pushed again.

The existing rulesets of `cloud-bootstrap` and `documentation` are imported, not created again. Classic branch protection is removed once a ruleset covers it.

### Adopting what exists

Existing repositories, rulesets and memberships are imported with the management policy `Observe` only. Once what is declared matches GitHub, the policies are widened. Organisation settings cannot be observed this way: the first apply of the `Workspace` overwrites them, so its plan is checked first.

Team grants are in place before the default repository permission is removed.

### Deletion

| Resource | Removed from Git |
|---|---|
| Repository | Stays in GitHub. Crossplane never deletes one; retiring it means archiving |
| Owner's membership | Never deleted: it stays `Observe` only |
| Organisation settings | Stay as they are. The `Workspace` is never destroyed, because that resets settings |
| Team, team member, grant, other member | Deleted in GitHub |

The Flux `Kustomization` for `github/` sets `prune: true`, so removing a file is enough, and `deletionPolicy: Orphan`, so deleting the `Kustomization` itself does not delete anything.

### Destroying `core`

**Core destroy** is allowed while GitHub resources exist, and deletes nothing in GitHub. It deletes all managed resources, so after suspending Flux and before deleting anything it sets every GitHub managed resource to the management policy `Observe` only. It stops if it cannot, or if any of them can still delete.

While `core` runs, the table above applies: removing a team, member or grant from Git removes it in GitHub.

### Creating `core` again

**Core create** adopts what exists in GitHub:

| Resource | Adopted how |
|---|---|
| Repository and its settings, organisation membership | By name |
| Team membership and grant, Actions permissions | Creating one that exists sets the same value |
| Organisation settings | The `Workspace` imports them |
| Team, ruleset | By numeric ID: from Git where it is declared, otherwise looked up by name |

The lookup is a step of **Core create**. It sets `crossplane.io/external-name` on each team and ruleset that has none and already exists in GitHub, using a read-only token of the management App. New ones are left for the provider to create.

This relies on GitHub refusing a second team or ruleset with the same name, because the providers try to create before the lookup has run. That is not checked. If GitHub accepts a duplicate, the lookup has to run before the providers reconcile.

### Credentials and other apps

Crossplane uses a GitHub App of its own, separate from the Flux, CI and Backstage apps, with organisation permission for administration and members and repository permission for administration. Its values are stored in AWS Secrets Manager and delivered by External Secrets Operator (ADR-0003). Backstage gets none of these permissions: it opens pull requests.

Every other installed app is limited to the repositories and permissions it needs.

### Backstage

| Action in Backstage | Pull request | On merge |
|---|---|---|
| New repository or team | adds the file | Crossplane creates it |
| Change a team or its members | edits the file | Crossplane applies the difference |
| Delete team | removes the file | Crossplane deletes the team in GitHub |

- Groups and users are imported from the GitHub organisation. The hand-written group is removed.
- Sign-in uses `userIdMatchingUserEntityAnnotation`.
- The allow-all policy is replaced: everyone can read, only the owner can change a catalog entity, and only `platform-engineering` can run the repository, team and platform templates.
- **Delete team** refuses `platform-engineering` and any team that still owns a catalog entity. Unregistering a group in the catalog does not delete a team.

Cluster access for teams (IAM roles and EKS access entries) is a separate, later decision.

### Done by hand

| Step | Why |
|---|---|
| Creating and installing the GitHub App, storing its key | GitHub requires a person |
| Requiring two-factor authentication | No API |
| Accepting an organisation invitation | Done by the invited person |
| Limiting the repositories of other installed apps | Expected to need the GitHub web interface; to be confirmed |

### Order

1. `core` is created and proven.
2. The GitHub App, providers, `GitHubRepository` API, and the GitHub steps of **Core destroy** and **Core create**.
3. Import with `Observe` only.
4. Teams and grants.
5. Baseline: one repository first, then the rest, then organisation settings.
6. Backstage is deployed on `core`, then gets the access model.

## Consequences

**Positive:** changes to repositories, rules and access are reviewed and recorded; manual changes to what is declared are corrected; a new repository starts with the baseline; no custom code applies any of it; no paid plan is needed.

**Negative:**

- The infrastructure code is visible to everyone, and workflows must be safe against pull requests from forks.
- With one owner, their own pull requests are merged through the bypass, so nobody else reviews them.
- Anyone who becomes an organisation owner gets the bypass too.
- Whoever controls `core` or `platform-gitops` controls the organisation, including its own rulesets.
- Removing or renaming a team file deletes a real team and the access it gives. A rename is a delete and a create.
- Changes wait while `core` is down, and nothing corrects manual changes then.
- A team, member or grant removed from Git while `core` is down stays in GitHub, with its access, until removed by hand.
- Both Core workflows carry their own GitHub steps.
- `provider-terraform` brings Terraform and its state back for one resource, which ADR-0001 set out to replace.
- Adding a member who is not in the organisation invites them to it, so the review of that change matters.
- Private repositories stay unprotected.

**Neutral:** `core` does not have to run all the time.

## Revisit triggers

- A second person joins: add them as a reviewer and remove the bypass.
- The organisation moves to a paid plan: organisation-wide rulesets replace the per-repository ones.
- `provider-upjet-github` gains organisation settings: drop `provider-terraform`.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Keep the repositories private | GitHub Free then enforces no rules on them |
| GitHub Team plan | Paid |
| Require 0 approvals, with no bypass actors | An app that can write contents and pull requests could merge its own pull request |
| One ruleset with the owner bypass | The bypass would also skip status checks and the force push and deletion rules |
| Manage GitHub by hand | No record and no control through Git |
| A GitHub Actions workflow that applies the files | Works without `core`, but is custom code and does not follow ADR-0001 |
| Organisation settings set by a script against the API | Runs once, so manual changes are not corrected |
| Plain resources per repository | Each new repository could miss its ruleset |
| An own `Team` API with a composition | More to build and test for a shorter file that Backstage writes anyway |
| Never give team resources `Delete` | Removing a member or grant in Git would leave the access in GitHub |
| Backstage creates a team first and writes its ID to Git | The lookup already adopts teams after a rebuild; leaves an empty team when the pull request is rejected |
| Refuse **Core destroy** while GitHub resources exist | `core` could not be destroyed to stop its cost |
| Role teams mapped to Backstage RBAC | Does not say who owns which repository |
