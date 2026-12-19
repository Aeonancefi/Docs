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
- The reusable workflow is pinned to the exact commit behind stable Harness `1.5.0`; the submodule uses that same peeled commit to avoid annotated-tag SHA ambiguity.
- The commit-validation integration boundary is the first commit containing the Harness gitlink: `2026-12-19T13:17:17Z`; earlier setup commits use warning-only legacy validation.

## Acceptance criteria

- [x] Harness is recorded as a direct `.harness/` Git submodule pinned to a released version.
- [x] Root agent instructions and index establish a complete, non-duplicative reading order.
- [x] The existing Aeonancefi specifications remain authoritative and are not paraphrased into new policy files.
- [x] A small CI caller uses the Harness reusable workflow; the consumer does not copy its implementation.
- [x] Target Markdown links are checked by the consumer overlay.
- [ ] Submodule metadata, workflow references, JSON configuration, Markdown links, and CI results are verified.
- [ ] A reviewable PR is opened; merging remains user-owned.

## Subtasks

- [x] Create integration task
- [x] Inventory target repository structure, instructions, specifications, branches, and open PRs.
- [x] Read Harness consumer integration procedure and mandatory shared standards/workflows.
- [x] Register Harness source
- [x] Pin Harness release
- [x] Add agent entry point
- [x] Add target reading index
- [x] Add task navigation
- [x] Wire reusable CI
- [x] Check target Markdown links
- [x] Pin workflow commit
- [x] Record workflow pin correction
- [x] Set integration timestamp
- [x] Track integration task
- [ ] Validate and open PR

## PR allocation

One PR: Harness consumer integration for `Aeonancefi/Docs`.
