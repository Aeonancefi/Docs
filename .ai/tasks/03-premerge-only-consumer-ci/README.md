# Pre-merge-only consumer CI

## Original request

“Post-merge ci is a nonsense. Try to keep main clean.”

**Severity:** Substantial

## Context and constraints

- Preserve the selected branch model `main <- dev <- feature/*`.
- Full non-draft PR validation is the merge gate.
- Keep push-triggered fast checks and exact-head snapshots on short-lived `feature/**` branches.
- Do not run redundant validation CI after merges into protected `main` or `dev`.
- Preserve the existing Harness 1.9.0 submodule and reusable workflow pins.
- Do not change repository protection settings or merge strategy.

## Acceptance criteria

- [ ] Consumer CI push filters include only short-lived `feature/**` branches.
- [ ] PR events still validate feature-to-dev and dev-to-main changes, including opened, synchronize, reopened and ready-for-review.
- [ ] Non-draft PRs receive full validation before merge.
- [ ] Merges into `main` and `dev` do not trigger redundant push validation.
- [ ] The reusable Harness workflow and submodule remain pinned to the same stable 1.9.0 commit.

## Subtasks

- [x] Create task record | Define the consumer pre-merge CI lifecycle.
- [x] Add task index entry | Link the active task from the canonical task index.
- [x] Restrict push triggers | Keep fast push validation on feature branches only.
- [x] Update workflow guidance | Record pre-merge validation and metadata-only post-merge verification.
- [x] Document CI lifecycle | Record the pre-merge gate and post-merge metadata-only checks.
- [ ] Validate the PR lifecycle | Confirm feature push and non-draft PR checks pass.
- [ ] Review exact PR head | Confirm no post-merge validation requirement remains.

## Pull-request allocation

- One focused feature PR into `dev` for consumer CI event filters and their workflow documentation.

## Verification

Pending exact-head PR validation.
