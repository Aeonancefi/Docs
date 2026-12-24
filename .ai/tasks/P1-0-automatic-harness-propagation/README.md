# Integrate Harness into all Aeonancefi projects automatically

## Original request

"Integrate harness here and all projects downward automatically"

**Severity:** Substantial

## Problem

The canonical Docs repository already consumes Harness, but the organization repository inventory and parent/child relationships must be verified before attempting integrations. Planned component boundaries are not proof that repositories exist.

## Task

Capture the request and establish a verified inventory and implementation scope before changing repositories.

## Suggested solution

Inventory actual organization repositories, reconcile them with the canonical repository architecture, and define safe onboarding requirements. Do not assume child repositories exist or create placeholders.

## Context and constraints

- Preserve the existing Docs Harness integration.
- Use the Harness submodule and reusable CI; never copy Harness implementation files.
- Preserve each consumer's existing workflow, instructions, CI lifecycle, and merge authority.
- Do not write to protected branches or change organization settings without explicit approval.

## Acceptance criteria

- [x] Original request and constraints are captured in a canonical task record.
- [x] The actual organization repository inventory is recorded.
- [ ] The approved onboarding mode is documented before implementation.

## Subtasks

- [x] Create propagation task | Capture the original scope and implementation gates.
- [x] Inventory organization repositories | Verify actual repositories and project ownership.
- [x] Place task record in canonical task tree | Store the task under .ai/tasks and link it from the task index.
