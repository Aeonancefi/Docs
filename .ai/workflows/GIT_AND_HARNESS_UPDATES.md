# Git and Harness update workflow

This file owns the consumer's selected Git branch model and the recurring Harness refresh procedure. The Harness integration guide owns the reusable integration contract; this file records the decisions selected for Aeonancefi Docs.

## Selected Git workflow

The repository had no established development branch or release workflow when Harness was integrated. The user selected `main <- dev <- feature/*`.

| Branch | Responsibility | Allowed change path |
|---|---|---|
| `main` | Stable documentation baseline | Pull requests from `dev` |
| `dev` | Integration branch for accepted work | Pull requests from `feature/*`; periodic promotion to `main` |
| `feature/*` | One focused task or Harness update | Branch from `dev`; pull request into `dev` |

Rules:

1. Create each feature branch from the current `dev` head.
2. Keep one focused task per feature branch and PR.
3. Open a PR from the feature branch into `dev`; run CI and complete review before the user merges it.
4. Promote `dev` to `main` through a separate PR when the integrated state is ready for the stable baseline.
5. After a promotion, synchronize `main` back into `dev` before starting the next feature branch.
6. Do not push directly to `main` or `dev`, merge PRs, or change PR readiness on the user's behalf.

The repository currently allows merge commits, squash merges, and rebases; no branch protection or required-check policy was found during integration. The merge method is intentionally not selected here. Ask the user before the first merge if no repository-level policy has since been established; merge commits are the recommended option for preserving promotion history.

## CI branch selection

The CI caller validates pushes to `main`, `dev`, and `feature/**`, plus the configured pull-request lifecycle. These explicit patterns match the selected branch model; do not broaden them to every branch by default. The Harness reusable workflow owns duplicate-run routing when a branch already has an open PR.

If the branch model changes, update this workflow and the caller's push filters together. Do not change branch protections, required checks, or merge settings without explicit authorization.

## Harness refresh after integration

**Current proposed Harness pin:** stable `1.5.0`, recorded by the pending integration PR #3. After that PR is merged, treat `1.5.0` as the consumer's last applied release.

For every later refresh:

1. Read the consumer's current pin from the `.harness/` submodule gitlink and reusable workflow reference. Do not infer it from a task note alone.
2. Inspect Harness GitHub Releases newer than that pin. Use stable releases by default; do not move to a prerelease unless the user explicitly requests it.
3. Read every intervening release note. If a note is only a version label or otherwise incomplete, compare the release commits and inspect the changed documentation/scripts to establish the actual changes. Keep source claims separate from verified behavior.
4. Prepare concise consumer-facing update notes covering:
   - New abilities and workflow capabilities.
   - New or changed scripts and their invocation/requirements.
   - New, changed, or stricter restrictions and safety requirements.
   - Relevant compatibility, CI lifecycle, and migration changes.
5. Create `feature/harness-update-<version>` from the latest `dev`.
6. Update the `.harness/` gitlink and the reusable workflow reference to the same exact Harness release commit. Do not use a mutable branch reference for one while pinning the other.
7. Update the proposed/applied Harness pin in this file and include the release summary and source links in the PR description.
8. Open a PR into `dev`. Run the configured CI and complete review; the user owns merge and any later `dev` → `main` promotion.

Do not create a no-op bump PR when the consumer already pins the latest stable release. Report that no update is available and wait for a newer stable release. Do not silently adopt a development prerelease to make the pin appear newer.

## Integration decision gate for other repositories

When this procedure is reused elsewhere, first inspect the target's existing branch history, PR bases, tags/releases, branch protection, merge settings, CI triggers, and agent instructions/workflows.

- If a coherent Git and agentic workflow already exists, summarize the observed evidence and propose an integration plan that fits it. Preserve its branch names, PR flow, review/merge authority, release process, and CI lifecycle unless the user asks to change them.
- If the workflow is unclear or absent, explain that finding and present a concrete choice before creating branches or changing CI. Recommend `main <- dev <- feature/*` only when it suits the repository's release cadence and collaboration needs; explain branch responsibilities, PR directions, promotion/synchronization, CI triggers, and merge-method implications.
- Ask the user to select or approve the workflow before implementing it. Never silently choose a branch base, merge method, release process, protection rule, or CI push filter.
- Inspect the existing agentic workflow as well: preserve task ownership, instruction hierarchy, required reading, review gates, validation, and who is authorized to merge. Propose only the minimum changes needed to connect Harness to it.
