# Record design review findings as actionable backlog

## Original request

Record the previous product and architecture review findings as actionable task records, including each problem, proposed work, constraints, acceptance criteria, and implementation subtasks.

**Severity:** Substantial

## Problem

The design review identified several independent product, architecture, security, reliability, and documentation gaps. The findings need durable task records before implementation so that each can be planned, reviewed, and completed without losing the original context or treating proposals as approved policy.

## Task

Capture the review findings as six independently actionable backlog records and make them discoverable from the active-task index.

## Suggested solution

Create one task record per independent area: cloud-cache security and synchronization recovery; household accounting and permissions; interaction workflows; operational reliability; Household Demand Intelligence; and documentation/task-state reconciliation. Preserve unresolved decisions as proposals and keep implementation work in focused follow-up PRs.

## Context and constraints

- Do not implement product behavior in a backlog-only change.
- Do not turn suggested defaults into approved household, security, or retention policy.
- Keep task records under `.ai/tasks/` and link them from the active-task index.
- Preserve the original review findings and avoid duplicating canonical specifications.
- Every commit must map to an exact task title and subtask label in the task tree at that commit.

## Acceptance criteria

- [x] Six task records cover the identified independent review areas.
- [x] Each record contains a problem, task, suggested solution, constraints, acceptance criteria, and subtasks.
- [x] Unresolved product and policy choices remain explicitly unapproved.
- [x] The active-task index links all six records.
- [x] Commit subject mapping is valid against the task tree at the commit being checked.
- [ ] Each task is reviewed and scheduled independently before implementation.

## Subtasks

- [x] Capture review gaps | Add six actionable task records.
- [x] Preserve unresolved decisions | Mark recommendations as proposals, not approved requirements.
- [x] Index the new tasks | Link every task record from the active-task index.
- [x] Validate task mapping | Ensure commit subjects map to exact task and subtask labels.
- [x] Record CI evidence | Link the passing exact-head PR validation.
- [x] Refresh exact-head evidence | Record the passing validation for the final PR head.

## Pull-request allocation

One focused PR for backlog capture only. Product specification changes and runtime implementation remain separate follow-up tasks and PRs.

## Verification

- [x] All six task records and the active-task index are included in the PR.
- [x] Re-run exact-head PR CI after correcting the commit-to-task mapping: [run 51598828885](https://github.com/Aeonancefi/Docs/actions/runs/51598828885).
- [x] Refresh final PR-head evidence: [run 51599496160](https://github.com/Aeonancefi/Docs/actions/runs/51599496160) passed on the final PR head.
