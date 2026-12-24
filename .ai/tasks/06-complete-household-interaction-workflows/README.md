# Complete household interaction workflows

## Original request
Record the design-review findings as actionable tasks, with problems, proposed work, and implementation subtasks.

**Severity:** Substantial

## Problem
The normal interaction path is described, but several practical workflows and user-facing states remain underspecified. Users need to understand provisional spending, enter cash without friction, get started, control notification noise, and use manual categorization when the PC or AI is unavailable. Dedicated Telegram reference chats may add maintenance without clear value.

## Task
Complete the household-facing interaction rules for onboarding, cash entry, manual categorization, provisional budgets, notifications, and reference data management.

## Suggested solution
Keep the shared transaction group as the evidence and correction surface. Use private bot chats for personal summaries and controls where privacy requires it. Provide concise manual category/allocation flows. Show confirmed and provisional totals separately, with freshness timestamps. Keep reference chats optional; the canonical database remains the only source of truth.

## Context and constraints
- Telegram is the primary everyday interface; Django is the full management interface.
- Both household members may correct transactions.
- Manual categorization remains available while the PC is offline or AI is deferred.
- Queued commands are not shown as committed until the PC applies them.
- Avoid adding per-transaction button clutter.
- Recommendations are proposals, not approved UI decisions.

## Acceptance criteria
- [ ] A new household member can complete setup and understand the first transaction flow.
- [ ] Cash entry supports amount, currency, account/source, category, and optional item/receipt evidence with minimal steps.
- [ ] Provisional, pending-review, and verified spend are distinguishable in summaries and budget remaining.
- [ ] AI unavailable/deferred states explain what still works and when queued work will be retried.
- [ ] Notification rules prevent duplicate or low-value noise while preserving actionable questions.
- [ ] Reference chats are optional and do not become an alternate source of truth.
- [ ] Manual whole-transaction and partial item allocation flows remain usable offline.

## Subtasks
- [ ] Design first-run onboarding | Verify household members, explain bot/Django roles, and guide first entry.
- [ ] Complete manual cash entry | Define the shortest useful bot flow and Django parity.
- [ ] Define provisional budget display | Separate verified spend, provisional spend, and conservative remaining estimates.
- [ ] Define manual categorization fallback | Cover PC offline, AI paused, and deferred queue states.
- [ ] Define notification policy | Specify batching, deduplication, quiet periods, and actionable alerts.
- [ ] Reassess reference chats | Make them optional; prefer bot views over operationally required chat maintenance.
- [ ] Clarify pending command feedback | Show queued, applied, rejected, and stale states without claiming uncommitted changes succeeded.

## Pull-request allocation
One focused PR for user-facing workflow specification updates. Split UI implementation into later runtime PRs.

## Verification
Not started. Provisional budget presentation and reference-chat direction remain product decisions.
