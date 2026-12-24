# Reconcile documentation and task state

## Original request
Record the documentation and repository-process gaps found during the design review as actionable work.

**Severity:** Fixes

## Problem
Some documents may state the same behavior differently or retain recommendations that are not settled decisions. The previous review also found malformed/duplicated security prose and completed Harness tasks left in the active task index.

## Task
Review and correct the identified documentation inconsistencies, preserve canonical ownership, and align task lifecycle state with the Harness task workflow.

## Suggested solution
Update each canonical specification first, then adjust the README only where navigation or user-facing meaning changes. Remove duplicate paraphrases rather than adding another copy. Move fully completed task records to the archive only after their PR lifecycle is complete; do not archive the currently open promotion task prematurely.

## Context and constraints
- README is the product overview and navigation surface.
- specs/ owns durable requirements.
- .ai/tasks/ owns progress and next actions.
- README currently describes dedicated reference chats as a normal recommendation, while the review questioned whether they should be optional.
- README interaction graph must distinguish PC-originated deterministic categorization from mandatory local-AI review of cloud-generated assignments.
- Security/integration/ledger specifications need a consistency and malformed-text pass.
- Harness tasks 01 and 02 appear complete on main; task 03 is on dev and associated with an open dev-to-main promotion PR. Archive only when lifecycle conditions are satisfied.

## Acceptance criteria
- [ ] Each identified documentation inconsistency has a canonical owner and disposition.
- [ ] README diagrams and examples match authority and local-AI review rules.
- [ ] Security specification malformed or duplicated passages are corrected without changing intended meaning.
- [ ] Repeated processing/validation explanations are consolidated or linked to their owner.
- [ ] Reference-chat wording reflects the eventual product decision.
- [ ] Completed task folders are archived according to Harness rules, without archiving work still in an open PR.
- [ ] Navigation and local Markdown links validate after the final edit.

## Subtasks
- [ ] Reconcile README AI flow | Distinguish cloud-originated review from PC-local deterministic-first processing.
- [ ] Reconcile reference-chat guidance | Apply the decision from the interaction-workflow task.
- [ ] Repair security specification text | Remove malformed joins and duplicated passages.
- [ ] Consolidate repeated requirements | Keep canonical processing and validation wording in one owner.
- [ ] Audit active task lifecycle | Archive fully completed tasks only after associated PRs are closed.
- [ ] Validate navigation and links | Check affected indexes, links, anchors, and references.

## Pull-request allocation
One focused documentation-maintenance PR after relevant product decisions are settled. Do not bundle substantive product redesign into this fixes-only task.

## Verification
Not started. Task archiving is gated by associated PR state.
