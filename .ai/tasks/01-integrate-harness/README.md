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
- Pin both the submodule and reusable workflow to the exact commit behind stable Harness `1.5.0`.

## Acceptance criteria

- [ ] Harness is recorded as a direct `.harness/` Git submodule pinned to a released version.
- [ ] Root agent instructions and index establish a complete, non-duplicative reading order.
- [ ] The existing Aeonancefi specifications remain authoritative and are not paraphrased into new policy files.
- [ ] A small CI caller uses the Harness reusable workflow; the consumer does not copy its implementation.
- [ ] Target Markdown links are checked by the consumer overlay.
- [ ] Submodule metadata, workflow references, JSON configuration, Markdown links, and CI results are verified.
- [ ] A reviewable PR is opened; merging remains user-owned.

## Subtasks

- [x] Create integration task | Establish the canonical task owner before integration changes.
- [x] Inventory target repository | Inspect structure, instructions, specifications, branches, and open PRs.
- [x] Read Harness integration guidance | Load the consumer procedure and all mandatory shared standards/workflows.
- [ ] Register Harness source | Add the canonical shared submodule URL.
- [ ] Pin Harness release | Add the gitlink for the stable 1.5.0 commit.
- [ ] Add agent entry point | Require the target index and preserve local authority.
- [ ] Add target reading index | Keep the existing specifications as canonical owners.
- [ ] Add task navigation | Link the active integration task.
- [ ] Wire reusable CI | Call the pinned Harness consumer workflow.
- [ ] Check target Markdown links | Run fast and full documentation validation.
- [ ] Set integration timestamp | Record the first commit containing the Harness gitlink.
- [ ] Track integration task | Keep progress and verification state current.
- [ ] Validate and open PR | Verify the integration and create a reviewable PR.

## PR allocation

One PR: Harness consumer integration for `Aeonancefi/Docs`.
