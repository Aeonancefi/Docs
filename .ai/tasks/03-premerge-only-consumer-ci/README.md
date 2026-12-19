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

- [x] Consumer CI push filters include only short-lived `feature/**` branches.
- [x] PR events still validate feature-to-dev and dev-to-main changes, including opened, synchronize, reopened and ready-for-review.
- [x] Non-draft PRs receive full validation before merge.
- [x] Merges into `main` and `dev` do not trigger redundant push validation.
- [x] The reusable Harness workflow and submodule remain pinned to the same stable 1.9.0 commit.

## Subtasks

- [x] Create task record | Define the consumer pre-merge CI lifecycle.
- [x] Restrict push triggers | Keep fast push validation on feature branches only.
- [x] Update workflow guidance | Record pre-merge validation and metadata-only post-merge verification.
- [x] Validate the PR lifecycle | Confirm feature push and non-draft PR checks pass.
- [x] Review exact PR head | Confirm no post-merge validation requirement remains.

## Pull-request allocation

- One focused feature PR into `dev` for consumer CI event filters and their workflow documentation.

## Verification

- [PR #12 full consumer CI](https://github.com/Aeonancefi/Docs/actions/runs/50509316511) — commit validation, workflow validation, Harness baseline, full repetition inventory, work-context packaging and target checks passed on the exact PR head.
- The feature-branch push validation also passed: [run 50509164002](https://github.com/Aeonancefi/Docs/actions/runs/50509164002).
