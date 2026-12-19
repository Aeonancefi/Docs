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
- The reusable workflow must use a stable Harness release revision; the exact commit behind the release tag is acceptable.

## Acceptance criteria

- [ ] Harness is recorded as a direct `.harness/` Git submodule pinned to a released version.
- [ ] Root agent instructions and index establish a complete, non-duplicative reading order.
- [ ] The existing Aeonancefi specifications remain authoritative and are not paraphrased into new policy files.
- [ ] A small CI caller uses the Harness reusable workflow; the consumer does not copy its implementation.
- [ ] Target Markdown links are checked by the consumer overlay.
- [ ] Submodule metadata, workflow references, JSON configuration, Markdown links, and CI results are verified.
- [ ] A reviewable PR is opened; merging remains user-owned.

## Subtasks

- [x] Create integration task
- [x] Inventory target repository structure, instructions, specifications, branches, and open PRs.
- [x] Read Harness consumer integration procedure and mandatory shared standards/workflows.
- [ ] Register Harness source
- [ ] Pin Harness release
- [ ] Add agent entry point
- [ ] Add target reading index
- [ ] Add task navigation
- [ ] Wire reusable CI
- [ ] Check target Markdown links
- [ ] Pin workflow commit
- [ ] Record workflow pin correction
- [ ] Set integration timestamp
- [ ] Track integration task
- [ ] Validate and open PR

## PR allocation

One PR: Harness consumer integration for `Aeonancefi/Docs`.
