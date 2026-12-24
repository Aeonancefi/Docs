# Define household accounting and permissions

## Original request
Record the design-review findings as actionable tasks, with problems, proposed work, and implementation subtasks.

**Severity:** Substantial

## Problem
Several financial and household policy decisions remain ambiguous: who economically owns a purchase versus who paid, which records each member can see, who can change taxonomy and reusable rules, how corrections become learned mappings, and how foreign-exchange conversions are selected. These choices affect the canonical ledger and permissions model.

## Task
Resolve household ownership, visibility, correction authority, reusable-rule approval, and currency-conversion policy in the product and ledger specifications.

## Suggested solution
Keep payer/payment source separate from economic owner and household attribution. A practical starting proposal is shared household visibility by default with explicit private exceptions; owner-controlled taxonomy/rule administration while both members can correct transactions and propose reusable mappings. Treat conflicting automated classifications as unresolved until a person confirms them. Define a reproducible FX policy that retains original amounts and rate provenance.

## Context and constraints
- Do not assume the account/card holder is always the economic owner of an expense.
- User and girlfriend both use the tracker; shared and private data boundaries must be explicit.
- Corrections must remain auditable and override automation.
- A one-time correction must not silently become a global rule.
- Internal household transfers are not spending.
- Currency conversion must not overwrite original transaction amounts.
- Debt/loan tracking is a scope question; recommendation is to defer it unless a real household workflow requires it.
- These are proposed defaults, not user-approved policy.

## Acceptance criteria
- [ ] Payer, payment account, beneficiary, economic owner, and household allocation are distinct where needed.
- [ ] Household-wide and private visibility rules are documented for transactions, receipts, summaries, and notifications.
- [ ] Taxonomy and reusable-rule edit/proposal permissions are explicit.
- [ ] Human corrections, one-off overrides, and reusable mapping approval have separate semantics.
- [ ] Conflicting local-AI and deterministic results have an explicit resolution path.
- [ ] FX source, timestamp, direction, fallback, rounding, and missing-rate behavior are specified.
- [ ] Debt/loan scope is explicitly deferred or accepted with a defined boundary.

## Subtasks
- [ ] Define payer versus ownership | Separate who paid from who economically owns the purchase.
- [ ] Define household attribution | Support shared, individual, and mixed allocations without double counting.
- [ ] Decide default visibility | Specify shared-by-default behavior and private exceptions.
- [ ] Define member permissions | Distinguish viewing, correction, taxonomy administration, and rule approval.
- [ ] Define reusable-rule approval | Separate one-off correction from an approved scoped mapping.
- [ ] Define AI disagreement handling | Preserve evidence and ask a member instead of silently replacing a conflicting result.
- [ ] Define FX conversion policy | Select sources, timestamps, fallback, rounding, and audit fields.
- [ ] Set debt and loan scope | Recommend deferral unless an identified use case justifies inclusion.

## Pull-request allocation
One focused PR for canonical household/accounting policy and dependent product, ledger, and security specification updates.

## Verification
Not started. Several subtasks require explicit product decisions; do not silently treat suggested defaults as approved.
