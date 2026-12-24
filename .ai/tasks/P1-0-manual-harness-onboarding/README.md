# Integrate Harness into Aeonancefi projects manually

## Original request

"Integrate harness here and all projects downward automatically"

Clarification: "No. Manual mode."

**Severity:** Substantial

## Problem

The canonical Aeonancefi/Docs repository already consumes Harness, but the organization currently has no child repositories. Organization-wide automatic discovery and write access are not wanted. Future project components must not be treated as existing repositories or created as placeholders.

## Task

Keep the Docs repository integrated and define a repeatable, manually initiated Harness onboarding process for each real Aeonancefi child repository when it is created.

## Suggested solution

Maintain a small consumer registry in this repository. When a real child repository exists and the owner requests onboarding, inspect its existing branch model, protections, CI, instructions, and workflows; prepare a focused integration PR in that repository using the pinned Harness submodule and reusable CI. Update the registry after the integration is reviewed and merged.

## Context and constraints

- Manual mode only: no GitHub App, organization-wide automation, scheduled discovery, automatic repository creation, or unattended writes.
- The organization inventory is authoritative; planned repository boundaries are not existing repositories.
- Do not create placeholder repositories.
- Preserve each consumer's existing Git workflow, agent instructions, project standards, task history, CI lifecycle, and merge authority.
- Use the Harness Git submodule and reusable CI; never copy Harness implementation files.
- Keep repository-specific code and domain policy in the owning repository.
- Keep credentials, financial records, Telegram sessions, receipts, and recovery material out of source control.
- Do not modify protected/default branches, merge PRs, change PR readiness, or change repository administration settings without explicit authorization.

## Acceptance criteria

- [x] A verified inventory identifies the current Aeonancefi repositories and planned-but-not-created boundaries.
- [x] The Docs repository's existing Harness integration and stable pin are recorded.
- [x] Manual onboarding is the selected operating mode; organization-wide automation is excluded.
- [x] A manual onboarding checklist preserves target-specific workflows and requires a focused PR.
- [x] A consumer registry records actual repositories, integration state, exact pin, and PR evidence.
- [ ] Every future child repository is onboarded only after it exists and the owner requests integration.
- [x] CI validates the manual integration without direct pushes to protected branches.
- [x] User retains review, readiness, and merge authority.
- [x] The consumer root reading order requires the canonical Harness integration guide before target-specific instructions and task work.
- [x] Applicable nested consumer agent instructions are discovered and loaded by scope before task-specific work.

## Subtasks

- [x] Inventory organization repositories | Verify actual repositories and project ownership.
- [x] Map project descendants | Reconcile repository inventory with the canonical architecture specification.
- [x] Select manual mode | Exclude GitHub App and organization-wide automation.
- [x] Define manual onboarding | Document the manual consumer integration procedure.
- [x] Maintain consumer registry | Record only real repositories and verified Harness pins.
- [x] Verify manual integration | Validate the checklist and consumer-specific CI behavior.
- [ ] Onboard future consumers | Open one focused PR after each child repository is created and requested.
- [x] Require integration guide before target work | Place the shared authority contract before consumer-specific reading and task work.
- [x] Load scoped consumer agent instructions | Require applicable nested AGENTS, CLAUDE, editor/agent and tool-specific instructions before acting in scope.
- [x] Record validation evidence | Link the passing exact-head PR CI run.

## PR allocation

One focused Docs PR for the manual procedure, consumer registry, this task record, the consumer's mandatory integration-instruction entrypoint, and scoped target-agent instruction discovery. Each future consumer receives its own integration PR in its own repository. Harness changes remain separate.

## Verified inventory (2026-12-24)

- The GitHub organization repository listing and organization-scoped search returned only [Aeonancefi/Docs](https://github.com/Aeonancefi/Docs).
- Docs already consumes Harness through the `.harness` submodule and reusable CI caller, pinned to stable 1.9.0 at `43565ea308847361ca5b7f959d1dfb1b4e5676ef`.
- Planned boundaries are `finance-contracts`, `finance-core`, `integrations`, `telegram-bot`, `telegram-client`, `receipt-processing`, `model-runtime`, `local-worker`, `django-web`, and `Platform`; none is currently an existing repository.
- The architecture says to create repositories only when an iteration needs an independently testable or deployable boundary.

## Verification

- [x] Organization repository inventory checked.
- [x] Existing Docs Harness integration checked.
- [x] Manual onboarding procedure and registry documented.
- [x] Consumer CI validates the resulting change.
- [x] Final exact-head full consumer CI passed: [run 51608996773](https://github.com/Aeonancefi/Docs/actions/runs/51608996773); exact-head push routing passed: [run 51608990043](https://github.com/Aeonancefi/Docs/actions/runs/51608990043).
