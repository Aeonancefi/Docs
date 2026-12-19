# Integrate Harness into Aeonancefi Docs

## Original task

"Next integration target is Aeonancefi"

**Severity:** Substantial

## Context and constraints

- The target is the organization-owned `Aeonancefi/Docs` repository, the canonical documentation and architecture source.
- Runtime components remain in their own repositories; this task does not integrate Harness into those repositories.
- Preserve the existing README and specifications as canonical content owners.
- Keep the Harness dependency pinned as a Git submodule; do not copy shared Harness files.
- Keep real financial data, credentials, receipts, Telegram sessions, and recovery keys out of source control.
- Initial integration pinned both the submodule and reusable workflow to stable Harness `1.5.0`; the later refresh task owns subsequent release updates.
- The commit-validation integration boundary is the first commit containing the Harness gitlink: `2026-12-19T13:18:54Z`; earlier setup commits use warning-only legacy validation.
- The selected consumer branch model is `main <- dev <- feature/*`; the merge method remains an explicit owner decision.

## Acceptance criteria

- [x] Harness is recorded as a direct `.harness/` Git submodule pinned to a released version.
- [x] Root agent instructions and index establish a complete, non-duplicative reading order.
- [x] The existing Aeonancefi specifications remain authoritative and are not paraphrased into new policy files.
- [x] A small CI caller uses the Harness reusable workflow; the consumer does not copy its implementation.
- [x] Target Markdown links are checked by the consumer overlay.
- [x] Submodule metadata, workflow references, JSON configuration, Markdown links, and CI results are verified.
- [x] A reviewable PR is opened; merging remains user-owned.
- [x] The selected consumer Git workflow and post-integration Harness refresh procedure are documented.

## Subtasks

- [x] Create integration task | Establish the canonical task owner before integration changes.
- [x] Inventory target repository | Inspect structure, instructions, specifications, branches, and open PRs.
- [x] Read Harness integration guidance | Load the consumer procedure and all mandatory shared standards/workflows.
- [x] Register Harness source | Add the canonical shared submodule URL.
- [x] Pin Harness release | Initial integration pinned the stable 1.5.0 commit; subsequent refreshes use separate tasks.
- [x] Add agent entry point | Require the target index and preserve local authority.
- [x] Add target reading index | Keep the existing specifications as canonical owners.
- [x] Add task navigation | Link the active integration task.
- [x] Wire reusable CI | Call the pinned Harness consumer workflow.
- [x] Check target Markdown links | Run fast and full documentation validation.
- [x] Set integration timestamp | Record the first commit containing the Harness gitlink.
- [x] Track integration task | Keep progress and verification state current.
- [x] Validate and open PR | PR #3 merged successfully; the initial consumer pin was stable 1.5.0.
- [x] Record consumer Git workflow | Document feature, dev, and main responsibilities without assuming a merge method.
- [x] Document Harness refresh process | Compare release notes since the current consumer pin and update through a feature PR into dev.

## Verification

- [PR #3](https://github.com/Aeonancefi/Docs/pull/3) — merged into `dev`; the initial Harness consumer integration was promoted to `main` and synchronized back to `dev`.

## PR allocation

One PR: Harness consumer integration and its post-integration operating procedure for `Aeonancefi/Docs`.
