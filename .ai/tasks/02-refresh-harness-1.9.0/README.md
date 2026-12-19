# Refresh Harness consumer pin to stable 1.9.0

## Original request

Refresh the Aeonancefi Docs Harness integration after the stable releases accumulated beyond the original 1.5.0 pin.

**Severity:** Substantial

## Context and constraints

- Initial consumer pin: stable Harness 1.5.0.
- Target pin: stable Harness 1.9.0.
- Exact stable release commit: `43565ea308847361ca5b7f959d1dfb1b4e5676ef`.
- Update the direct `.harness/` submodule gitlink and the reusable workflow reference to the same exact commit.
- Preserve the selected consumer branch model `main <- dev <- feature/*`.
- Do not merge PRs or change readiness without explicit user authorization.
- Keep consumer-specific product specifications canonical; Harness owns shared operating guidance and tools.

## Release-by-release notes

- **1.6.0** — fixes merge-only PR-range validation in `tools/harness/utilities/check_pr_commits.sh`. A PR containing merge commits but no authored commits is accepted; a genuinely empty range is still rejected.
- **1.7.0** — adds consumer workflow-selection and post-integration refresh guidance in `tools/harness/integration/README.md`. Consumers preserve an established Git/agentic workflow; when none exists, the agent explains options and asks the owner before selecting one.
- **1.8.0** — corrects release publisher source eligibility in `tools/harness/utilities/publish_version.sh`: use full dev ancestry rather than dev first-parent ancestry, while retaining first-parent version counters. Unintegrated main-only sources remain rejected; lifecycle regression coverage was added.
- **1.9.0** — adds owner-facing branch protection and cleanup guidance in `tools/harness/integration/README.md`: protect both long-lived `main` and `dev`, require PRs and verified CI checks, block force pushes/deletion, and enable automatic deletion of merged head branches while keeping deletion blocked on the two long-lived branches.

No external dependencies, runtime scripts, or consumer compatibility changes are introduced by these releases. The administrative settings are owner actions; this refresh documents them but does not change repository settings.

## Acceptance criteria

- [x] The `.harness/` gitlink points to the exact stable 1.9.0 commit.
- [x] The reusable workflow reference points to the same exact stable 1.9.0 commit.
- [x] The consumer refresh guide records the applied pin and release-by-release changes.
- [x] The initial integration task accurately records PR #3 as merged.
- [x] CI validates the updated submodule, workflow pin, Markdown links, and Harness consumer checks.
- [ ] The existing main-to-dev synchronization PR #5 is revalidated using the refreshed Harness checker before merge.

## Subtasks

- [x] Create refresh task | Define the release refresh scope and exact stable target.
- [x] Add task index entry | Link this active refresh task from the task index.
- [x] Pin reusable workflow to 1.9.0 | Update the caller to the exact stable release commit.
- [x] Pin submodule to 1.9.0 | Update the direct gitlink to the same exact stable release commit.
- [x] Document release notes | Record every intervening stable release and its consumer impact.
- [x] Correct initial integration status | Record PR #3 as merged and preserve its initial 1.5.0 pin history.
- [x] Validate consumer refresh | Run the updated consumer CI and inspect all results.
- [ ] Revalidate main-to-dev sync | Recheck PR #5 with the refreshed Harness version.

## Pull-request allocation

- One focused feature PR into `dev`: Harness 1.9.0 pin refresh, release notes, and corrected integration status.
- PR #5 remains the separate `main` → `dev` synchronization.

## Verification

- [PR #6 consumer CI](https://github.com/Aeonancefi/Docs/actions/runs/50506245725) — passed commit validation, workflow validation, Harness baseline checks, full repetition inventory, work-context packaging, and target Markdown-link validation.
