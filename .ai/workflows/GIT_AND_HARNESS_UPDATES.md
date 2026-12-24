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

The CI caller validates pushes to `feature/**` for fast feedback and exact-head snapshots, plus the configured pull-request lifecycle for feature-to-dev and dev-to-main changes. It does not validate pushes to `main` or `dev` after a successful PR merge; the final non-draft PR validation is the merge gate. After merge, verify PR state, destination ref advancement and expected tree/content without rerunning the validation suite. The Harness reusable workflow owns duplicate-run routing when a branch already has an open PR.

If the branch model changes, update this workflow and the caller's push filters together. Do not change branch protections, required checks, or merge settings without explicit authorization.

## Repository protection and merged-branch cleanup

After the owner approves this branch model and CI has produced successful runs with stable check names, configure GitHub protection for **both `main` and `dev`**. Use **Settings → Branches → Add branch protection rule** or **Settings → Rules → Rulesets** and target both long-lived branches.

For each branch:

- Require pull requests for routine changes; do not allow direct pushes.
- Require the exact successful CI status checks observed on this repository's PR runs; do not guess check names.
- Block force pushes and branch deletion.
- Set review/approval requirements according to the repository's actual collaboration policy.
- Preserve merge commits if they remain the selected promotion/synchronization method; do not impose linear history.

Enable **Settings → General → Pull Requests → Automatically delete head branches**. This deletes merged PR source branches unless a protection rule/ruleset prevents deletion. Keep deletion blocked on `main` and `dev`: both are source branches in the promotion and synchronization PRs. Feature branches can then be cleaned up automatically without deleting either long-lived branch.

These are repository-owner settings. The agent must report their current state, recommend the configuration, and ask for explicit authorization before changing administrative settings. Verify the applied rules and toggle afterward; never claim they are enabled without checking.

## Harness refresh after integration

**Current applied Harness pin:** stable [Harness 1.9.0](https://github.com/Aeomanate/Harness-for-free-ChatGPT/releases/tag/1.9.0), exact commit `43565ea308847361ca5b7f959d1dfb1b4e5676ef`. The original integration PR #3 was merged with stable 1.5.0; refresh PR #6 updated both the `.harness/` gitlink and reusable workflow reference to 1.9.0, and promotion PR #7 carried that pin to `main`.

### Intervening stable releases

- **[1.6.0](https://github.com/Aeomanate/Harness-for-free-ChatGPT/releases/tag/1.6.0)** — fixes `check_pr_commits.sh` for merge-only PR ranges. A non-empty range containing only merge commits now passes; a genuinely empty range remains invalid.
- **[1.7.0](https://github.com/Aeomanate/Harness-for-free-ChatGPT/releases/tag/1.7.0)** — adds consumer integration guidance for selecting or preserving an existing Git/agentic workflow and refreshing Harness after integration.
- **[1.8.0](https://github.com/Aeomanate/Harness-for-free-ChatGPT/releases/tag/1.8.0)** — fixes `publish_version.sh` source eligibility to use full dev ancestry instead of first-parent ancestry, while keeping first-parent version counters. It still rejects main-only sources not integrated into dev.
- **[1.9.0](https://github.com/Aeomanate/Harness-for-free-ChatGPT/releases/tag/1.9.0)** — documents branch protection for long-lived `main` and `dev` and automatic deletion of merged feature branches, while preserving the two long-lived branches.

No external dependencies, runtime scripts, or consumer compatibility changes are introduced by these releases. The 1.8.0 publisher changes are Harness-maintenance tooling; consumer repositories do not need to invoke the publisher.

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

## Manual onboarding of future Aeonancefi repositories

Harness onboarding is deliberately manual. Do not install an organization-wide GitHub App, run scheduled repository discovery, or write to repositories automatically.

### Consumer registry

| Repository | Project role | Harness state | Applied pin | Integration evidence |
|---|---|---|---|---|
| [Aeonancefi/Docs](https://github.com/Aeonancefi/Docs) | Canonical documentation and architecture root | Integrated | 1.9.0 (`43565ea308847361ca5b7f959d1dfb1b4e5676ef`) | Integration PR #3; stable refresh PR #6 |
| No child repositories | Planned boundaries are not repositories | Not applicable | — | Recheck the organization inventory when onboarding is requested |

Update this table only after a repository exists and its relationship to Aeonancefi is verified. Do not reserve names or create placeholder entries for planned components.

### Manual onboarding checklist

1. Confirm the child repository exists, is accessible, and has an established project relationship; record its purpose in the registry.
2. Read its root instructions, applicable nested agent/tool-specific instructions, and complete target standards/workflows. Read the selected Harness revision's complete mandatory reading set and canonical integration guide before deciding instruction ownership or changing CI. Inspect branch history, PR bases, protections, merge settings, CI triggers, release process, and existing Harness state.
3. Propose the smallest integration plan that preserves its established workflow. Ask the owner to choose a branch model if none exists; do not silently impose Docs' branch model.
4. Create one focused feature branch from the repository's approved integration base. Do not push to protected/default branches.
5. Add the Harness submodule and reusable CI reference at the same exact stable release commit. Preserve target-owned instructions and workflows; add only the target-specific adapter/configuration required.
6. Run the target's fast checks and the full non-draft PR validation. Record the exact pin, changed files, and CI evidence in the PR description.
7. Leave readiness, review, merge, and administrative settings to the repository owner. After merge, verify the destination tree and update this registry; do not run redundant post-merge validation.
8. If access, permissions, CI, or branch policy blocks onboarding, record the blocker and stop rather than attempting organization-wide permissions or direct writes.

Repeat this checklist only when a real child repository exists and the owner requests integration. There is no automatic propagation or background discovery.
