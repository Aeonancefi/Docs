# Git and Harness update workflow

This file owns the consumer's selected Git branch model and the recurring Harness refresh procedure. The Harness integration guide owns the reusable integration contract; this file records the decisions selected for Aeonancefi Docs.

## Selected Git workflow

The repository uses `main <- dev <- feature/*`.

| Branch | Responsibility | Allowed change path |
|---|---|---|
| `main` | Stable documentation baseline | Pull requests from `dev` |
| `dev` | Integration branch for accepted work | Pull requests from `feature/*`; periodic promotion to `main` |
| `feature/*` | One focused task or Harness update | Branch from current `dev`; pull request into `dev` |

Rules:

1. Create each feature branch from the current `dev` head.
2. Keep one focused task per feature branch and PR.
3. Validate feature PRs fully before merge; the owner normally controls readiness and merge.
4. Promote the integrated `dev` state to `main` through a separate PR using a merge commit.
5. Synchronize `main` back into `dev` after promotion and before the next feature integration.
6. Do not push directly to protected `main` or `dev`.

The repository's active `MainProtect` ruleset covers the default branch and `dev`, blocks deletion and non-fast-forward updates, requires PRs, and permits merge commits only. The observed ruleset currently has no required status checks; this is an administrative gap because the Harness freshness check must be required to prevent a stale PR from being merged. Do not claim the freshness check is merge-blocking until the ruleset includes it.

The consumer caller configures the narrow synchronization exemption for exactly `main` → `dev`. Harness skips only commit-subject validation when both refs belong to this repository and their PR SHAs equal the current remote source and target refs; all other checks remain enforced.

## CI lifecycle

The single caller at `.github/workflows/ci.yml` uses the Harness `@stable` channel.

- Feature-branch pushes run fast validation when no open PR owns the branch.
- PR `opened`, `synchronize`, `reopened` and `ready_for_review` events run the Harness PR validation; non-draft PRs receive full validation before merge.
- A push to `dev` invokes only the Harness stable-pin maintenance and stale-PR scan path. It does not rerun adapter checks, full repetition review or target validation after merge.
- The daily schedule performs the same lightweight stable-pin maintenance and stale-PR scan.
- `workflow_dispatch` allows Harness to validate a generated pin-update PR branch.
- No validation push trigger is configured for `main`.

The distinction is intentional: the `dev` push is a scan/notification trigger, not post-merge CI. After a merge, verify the PR state, destination ref and expected tree without repeating the pre-merge validation suite.

## Harness refresh and stale-PR handling

**Current stable release:** [Harness 1.16.0](https://github.com/Aeomanate/Harness-for-free-ChatGPT/releases/tag/1.16.0).

**Current stable channel commit:** `99437a13ec6046c48aa43e0e3ce3cb8d016bca62`. The `.harness` submodule gitlink records this exact commit; reusable workflow callers use the mutable `@stable` channel.

### Automatic per-consumer refresh

1. Every integrated consumer performs a one-time migration from a fixed SHA/version caller to `@stable`, grants the permissions required by Harness, and enables `schedule`, `workflow_dispatch`, PR synchronization and a `dev` push scan.
2. During the initial migration PR, set `auto-update-pin: false`. The updater validates the selected target base branch, which still contains the old caller until the migration merges; it correctly rejects a base that does not yet meet the new trigger/permission contract.
3. After the migration PR merges to `dev`, open a small follow-up feature PR setting `auto-update-pin: true`. This follow-up is mandatory; do not leave automatic updates disabled.
4. Set `pin-update-base: dev`. When a new stable release advances the channel, Harness creates or updates one draft pin PR targeting `dev`.
3. The generated PR updates the exact `.harness` gitlink and every discovered shared reusable-workflow caller reference together. It contains no application changes and is never merged automatically.
4. Harness dispatches validation for the generated PR branch. The consumer owner reviews and merges it.
5. A merge to `dev` immediately triggers the lightweight stale-PR scan. The scan checks older open PRs against Harness-owned changes and reports affected branches.

This is per-consumer automation. It does not discover, create, or onboard other organization repositories. Onboarding a new child repository remains manual and owner-requested.

### Harness-scoped freshness

A PR is stale only when relevant Harness-owned content changed after the PR's tested context. Unrelated application-only changes on `dev` do not block it.

Relevant changes include the Harness gitlink, CI caller/configuration, overlay, root or nested agent instructions, shared standards/workflows, portable scripts, reusable workflow definitions and integration configuration. Task records and generated evidence are not shared instructions.

An affected PR receives a failing `Harness freshness` check and an actionable notification; it must be refreshed before work resumes. The agent must:

1. Stop implementation on the stale PR.
2. Update the branch from the current integration base and current stable Harness pin.
3. Rebuild the exact work-context package and verify its revision manifest.
4. Reread both repositories' changed instructions and scripts.
5. Reconcile the active task plan and rerun the required checks.

The `Harness freshness` status check must be configured as a required check in the `MainProtect` ruleset for PRs targeting `dev`. The current ruleset read shows no required checks, so this enforcement remains an owner-side configuration item until verified.

## Closed-PR branch cleanup

The separate `.github/workflows/merge-deleter.yml` caller invokes the Harness cleanup workflow at `@stable` when a PR closes. It is not CI and does not merge PRs or rerun validation. It protects `main` and `dev`; eligible feature branches are removed only when the cleanup workflow confirms they are no longer used and their heads have not moved.

## Integration of other repositories

Harness installation and organization onboarding remain manual and owner-requested. For each real child repository, inspect its existing branch model, protections, CI, instructions and workflows before preparing a focused integration PR. Do not create placeholder repositories or run organization-wide discovery. Once a repository is integrated, its own stable pin refresh is automatic under the per-consumer contract above.
