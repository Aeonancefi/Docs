# Ledger and accounting requirements

## Canonical financial model

The ledger is the single source of truth for household financial operations. Imported and manually created records use the same domain validation, audit history, and reconciliation services.

Represent at least:
- Operations: income, expense, internal transfer, refund/return, and explicit adjustment/void state.
- Accounts or payment sources: bank/card accounts, cash, and other configured sources.
- Household members and ownership/attribution where useful.
- Categories and optional parent/child hierarchy.
- Merchants, recipients, items, aliases, and source mappings.
- Item allocations for purchases and refunds.
- Evidence: raw bank events, receipt images, digital receipts, OCR text, and user explanations.
- Links between source events, ledger operations, original purchases, refunds, and corrections.
- Classification/matching decisions, confidence, rule/model version, and user overrides.

Exact table and class names are implementation decisions. Preserve the domain distinctions above.

Model account ownership and household attribution explicitly. Distinguish a payment instrument (for example, a card) from the underlying bank account where needed, and distinguish cash accounts from bank accounts. Support individual and shared operations; do not assume all household spending is split equally. Optional tags may supplement categories but must not replace the canonical category taxonomy.

## Money, currency, and time

- Use exact decimal/integer minor-unit arithmetic. Never use binary floating point for ledger amounts.
- Store currency explicitly per operation and per relevant source amount. Do not assume all operations use UAH.
- Define currency precision and rounding rules.
- Preserve original source amount/currency when conversion is introduced; conversion must record rate, source, and timestamp.
- Define a household reporting currency as configuration, not a hard-coded assumption. Show original amounts and currencies alongside converted totals.
- Define conversion-rate selection, date (transaction/settlement/reporting), precision, and rounding policy. Never silently combine unlike currencies.
- Store timestamps in a consistent UTC representation and retain the relevant local timezone/context for user-facing dates and reporting.
- Distinguish transaction date, posting date, receipt date, and import/processing time where available.

## Operation lifecycle and source records

Keep raw source events separate from derived ledger entries. Raw events are immutable evidence of what an external system delivered; ledger entries are validated accounting interpretations.

Use an explicit retry-safe lifecycle. Exact state names may evolve, but the distinctions must remain:

`received → persisted → queued → processing → (awaiting_user | reconciled) → finalized`

Failures remain visible and retryable. A user answer resumes the relevant operation rather than creating a duplicate.

Distinguish source/payment lifecycle states such as pending authorization, posted/settled, declined, reversed, and chargeback where the provider exposes them. A pending authorization and its later posted transaction must reconcile to one economic purchase, not two. A reversal/chargeback must remain linked to the original event and follow explicit accounting treatment.

Failures remain visible and retryable. A user answer resumes the relevant operation rather than creating a duplicate.

Enforce:
- Stable external and internal IDs.
- Idempotent ingestion and processing.
- Uniqueness constraints for source events and generated ledger effects.
- Explicit provenance from ledger operation to source evidence.
- Versioning or optimistic concurrency checks for edits and stale clarifications.
- A durable audit history of automated and manual changes.

## Purchases and receipt reconciliation

A card transaction, paper receipt, and Silpo digital receipt may all describe the same purchase. They must reconcile to one financial effect with multiple linked evidence records.

Match using available evidence such as amount, currency, merchant, timestamp window, item totals, and source identifiers. Keep uncertain matches pending review rather than forcing a match.

A receipt matched to an existing bank transaction enriches it with item-level data. It does not create a second expense. A cash receipt may create a new expense when no existing operation represents it.

Support:
- Multiple receipt/evidence records per operation.
- Split purchases and item allocations.
- Discounts, taxes, tips, quantities, and unit prices.
- Arithmetic validation and discrepancy flags.
- Partial or incomplete receipts.
- Confidence and explanation for automatic matching.
- Item/category allocations whose sum reconciles exactly to the operation total after discounts, taxes, tips, and rounding. Preserve any unallocated difference explicitly rather than silently dropping it.

## Refunds and returns

Refunds are linked financial events, not generic income.

- Full refunds reverse the original purchase's net effect and category/item allocations.
- Partial refunds reduce the corresponding item/quantity allocation when evidence is sufficient.
- Ambiguous partial refunds require a user clarification identifying the returned item or allocation.
- Delayed refunds remain linked to the original purchase.
- Preserve the original transaction and refund evidence even when a correction is required.
- Reports show purchases, refunds, and net spending distinctly.

Never silently rewrite the original purchase to make a refund disappear.

## Accounts, balances, and cash

Maintain account-level movements and balances for bank accounts, cards where separately relevant, and cash. Support opening balances with an effective date, imported balance snapshots/statements where available, and reconciliation against provider-reported or physically counted balances. A balance discrepancy must create a reviewable reconciliation item or explicit adjustment with a reason; it must not silently rewrite transaction history.

Cash withdrawals from a bank/card account and cash deposits back into an account are transfers between household-controlled accounts, not income or expenses. The cash purchase made later is the expense. Cash opening balance and physical cash-count reconciliation must be supported. Account balance views include pending/posted distinctions where the source exposes them.

## Internal household transfers

Transfers between the owner and girlfriend are internal movements in both directions.

- Recognize known counterparties and configured accounts.
- Do not ask for clarification for recognized household transfers.
- Link both sides when both are represented in source data.
- Exclude internal transfers from household income and expense totals.
- Avoid double counting when only one side is observed.
- Treat transfers between the household's own accounts, including bank-to-cash withdrawals, as transfers. Transfers to external people are not automatically internal; classify them as expense, repayment, gift, or another configured purpose only from evidence or clarification.
- Keep transfers visible in account-level cash-flow views.

## Manual corrections and deletion

The Django interface must support creating and editing income, expenses, transfers, descriptions, timestamps, amounts, currencies, accounts/sources, merchant/recipient, category, item allocations, and evidence associations.

Support duplicate merging, split allocations, and correction of imported records.

Prefer auditable void/soft-delete over destructive removal:
- Require confirmation for destructive actions.
- Preserve original source events and prior values.
- Record actor, timestamp, reason, and changed fields.
- Provide a controlled correction path for mistaken edits, voids, or deletions.

The Telegram interface should support common recent-operation corrections with explicit confirmation for destructive actions.

## Categories and history

The owner controls the canonical category taxonomy. Every finalized income/expense uses an active user-defined category or an explicitly configured system category.

- Category rename preserves historical identity and reporting.
- Archive/disable prevents new assignments but retains historical records.
- Category merge or historical reassignment is explicit, auditable, and reversible where practical.
- Classification rules and LLM suggestions must reference existing category IDs, not free-form invented category names.
- Internal transfer classification is separate from income/expense categories.
- Define whether categories apply at operation level, item-allocation level, or both. Where item-level categories are used, operation totals must reconcile to their allocations.
- Rule precedence must be deterministic and documented (for example, explicit user correction over a specific merchant/item mapping over broad heuristics). Detect conflicting rules rather than relying on incidental query order.

## Category budgets and spend aggregates

Category limits and spend summaries are derived from the canonical ledger, not maintained as mutable per-transaction counters. The detailed user workflow and budget persistence model are defined in [Budgets, category limits, and household summaries](budgets-and-category-limits.md).

Persist monthly budget records with a unique compound key over budget month, category, household/member scope, and currency. Store the user-configured limit separately from the persisted sliding-average snapshot and its calculation metadata. A category budget is denominated in one currency; converted spend must retain exchange-rate provenance.

Calculate remaining budget as the configured limit minus net categorized expense allocations for the period. Linked refunds reduce the original category allocation. Transfers and income do not consume expense budgets. Unclassified and not-yet-synchronized operations remain visible separately and must not be silently assigned to a category.

## Reporting semantics

Reports must distinguish:
- Gross purchases/expenses.
- Refunds and returns.
- Net spending.
- Income.
- Internal transfers (excluded from household income/expense totals).
- Cash versus card/account activity.
- Account balances and account-to-account transfers.
- Pending authorizations versus posted/settled operations where available.
- Original currency amounts and converted household totals with the applied rate metadata.
- Category budget limits, net spend, remaining amount, sliding-average comparison, and separately reported unclassified spend.
- Shared versus member-attributed operations where configured.

Provide monthly and annual totals, trends, category and item drill-downs, merchant/recipient breakdowns, and household/per-member views where useful. Every aggregate should be traceable to the underlying ledger entries and allocations.

## Auditability

For each financial effect, retain enough information to answer:
- Which source or person created it?
- Which original event/evidence supports it?
- Which rules, model, or user answer classified it?
- What values changed, by whom, when, and why?
- Which purchase/refund/transfer is it linked to?
- Was the result automatic, reviewed, or manually overridden?

Logs and audit history must not expose credentials or unnecessary sensitive receipt contents.

## Classification provenance and verification state

A category assignment is not fully described by `category_id` alone. Persist its origin and verification lifecycle so cloud automation can be useful without becoming authoritative. At minimum, each operation-level classification or item allocation records:

- `category_id` and the target allocation/amount where applicable.
- `decision_origin`: cloud deterministic, PC deterministic, local AI, or user.
- `local_ai_review_required` and `local_ai_review_status` (pending local-AI review, AI-verified, corrected, or rejected).
- Rule/model version and confidence/evidence references when applicable.
- Record version and timestamps for conflict detection and audit.

Cloud deterministic assignments based on transaction metadata or previously PC-confirmed mappings are provisional and set `local_ai_review_required=true`. The PC validates them against current canonical rules and evidence, then requires local AI to double-check every such cloud-generated assignment, not only ambiguous ones. Resource policy may defer this review, leaving the flag set and the assignment provisional. A user correction validated by the PC supersedes the provisional result. The PC then synchronizes its canonical decision and any explicitly approved reusable mapping back to the cloud cache.

For split purchases, verification state is per allocation, not just per operation. Reports must not count a provisional assignment as PC-verified spend. Keep provisional/pending-local-AI-review, AI-verified, corrected, and unresolved amounts separately traceable. A stale cloud rule/category version must cause abstention, not a guessed assignment.

