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

## Money, currency, and time

- Use exact decimal/integer minor-unit arithmetic. Never use binary floating point for ledger amounts.
- Store currency explicitly per operation and per relevant source amount. Do not assume all operations use UAH.
- Define currency precision and rounding rules.
- Preserve original source amount/currency when conversion is introduced; conversion must record rate, source, and timestamp.
- Store timestamps in a consistent UTC representation and retain the relevant local timezone/context for user-facing dates and reporting.
- Distinguish transaction date, posting date, receipt date, and import/processing time where available.

## Operation lifecycle and source records

Keep raw source events separate from derived ledger entries. Raw events are immutable evidence of what an external system delivered; ledger entries are validated accounting interpretations.

Use an explicit retry-safe lifecycle. Exact state names may evolve, but the distinctions must remain:

`received → persisted → queued → processing → (awaiting_user | reconciled) → finalized`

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

## Refunds and returns

Refunds are linked financial events, not generic income.

- Full refunds reverse the original purchase's net effect and category/item allocations.
- Partial refunds reduce the corresponding item/quantity allocation when evidence is sufficient.
- Ambiguous partial refunds require a user clarification identifying the returned item or allocation.
- Delayed refunds remain linked to the original purchase.
- Preserve the original transaction and refund evidence even when a correction is required.
- Reports show purchases, refunds, and net spending distinctly.

Never silently rewrite the original purchase to make a refund disappear.

## Internal household transfers

Transfers between the owner and girlfriend are internal movements in both directions.

- Recognize known counterparties and configured accounts.
- Do not ask for clarification for recognized household transfers.
- Link both sides when both are represented in source data.
- Exclude internal transfers from household income and expense totals.
- Avoid double counting when only one side is observed.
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

## Reporting semantics

Reports must distinguish:
- Gross purchases/expenses.
- Refunds and returns.
- Net spending.
- Income.
- Internal transfers (excluded from household income/expense totals).
- Cash versus card/account activity.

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
