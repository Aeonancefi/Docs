# Product and user workflows

## Purpose

Aeonancefi (Aeon + Finance) is a private household finance tracker. Its goal is to minimize the effort required to understand where household money goes.

The product tracks household income and spending from Monobank, cash entries, paper receipts, and digital receipts. It reconciles purchases and refunds, categorizes operations, and provides monthly and annual statistics.

It is not a DeFi portfolio tracker, investment platform, payment application, or third-party accounting service.

## Product principles

- Routine operations should be processed without asking either household member for explanations.
- Ask only when deterministic rules and available evidence cannot classify an operation reliably.
- Learn reusable merchant, recipient, item, and category mappings from answers, without assuming that every future transaction with the same entity has the same purpose.
- A purchase represented by a bank transaction, receipt photo, and digital receipt is one expense with multiple evidence sources, not multiple expenses.
- Refunds reverse the original purchase allocation; they are not ordinary income.
- Every import, match, classification, correction, and user answer must be traceable and safe to retry.
- Local OCR and LLM processing run on the laptop when possible.
- Privacy and data minimization are defaults.

## Interfaces

### Telegram

Telegram is the primary everyday interface for both household members.

- Use Telethon for a user-account client authenticated as the owner's Telegram account. Its permitted interactions are subject to Telegram API rules and account security.
- Use a separate Telegram Bot API bot for automated prompts, clarification questions, reminders, and status notifications.
- A transaction message should accept a receipt photo or explanation as a reply. Use the reply relationship to associate evidence with the referenced operation when unambiguous.
- Support conversational operations, contextual buttons/replies, and compact commands. Common actions must not require memorizing command syntax.
- Make recent operations easy to find and correct. Require explicit confirmation for destructive actions.
- The second household member should be able to add cash income/expenses, correct recent operations, assign categories, explain ambiguous purchases, and attach receipts with minimal typing.

The user-account client and Bot API bot have separate identities, permissions, and credentials.

### Django

Django is the owner's full management and reporting interface, not a requirement for routine bookkeeping.

It must support:
- Creating, editing, voiding/deleting, searching, filtering, and reviewing operations.
- Inspecting and correcting imported records, duplicate matches, receipt associations, and category decisions.
- Managing the category taxonomy and reusable mappings/rules.
- Reviewing operation history and automated decisions.
- Monthly and annual reports with category, item, merchant, recipient, cash/card, income, expense, refund, and net cash-flow breakdowns.
- Pie/donut charts, trends, comparisons, and drill-downs that explain how totals were calculated.

Imported and manually entered operations use the same canonical ledger, validation, audit, and reconciliation rules.

## Categories and learned definitions

The owner defines the canonical household category taxonomy through Django.

- Create, rename, reorder, disable/archive, and optionally nest categories.
- Every finalized income or expense must use an active user-defined category or an explicitly configured system category.
- Draft/unresolved operations may remain uncategorized only while visibly awaiting classification.
- Categories are shared by bank imports, cash entries, receipts, item allocations, rules, bot prompts, and reports. No component may maintain its own competing category list.
- Deterministic rules and the local LLM may suggest assignments only from the configured taxonomy.
- Unknown merchants, sources, recipients, items, or tags should trigger a concise contextual question rather than a guess.
- Answers may create or update reusable canonical definitions and mappings. Ambiguous answers require confirmation.
- Learned aliases and rules must remain editable and auditable through Django.
- Renaming or archiving a category must preserve historical reporting. Merges and historical reassignment are explicit audited operations.

Transfers between the owner and girlfriend are internal household transfers in both directions. They require no clarification and are excluded from income and expense totals.

## Expected classification behavior

Use deterministic rules first: merchant aliases, MCC/category hints, transaction descriptions, known recipients, item names, and prior user corrections. Invoke a local LLM only when rules and evidence are insufficient.

Examples:
- Known grocery merchants are categorized as groceries without a question.
- Known subscriptions and recurring services use configured categories.
- Transfers between household members are internal transfers.
- Transfers to friends, cosmetics, coffee, and ambiguous merchants are clarified only when existing rules and context are insufficient.
- An explanation such as "cosmetics and skincare" classifies the current operation and may teach a cautious reusable rule.

Never invent amounts, receipt lines, or missing evidence. Low confidence creates a question, not a guess.

## Receipt and purchase workflow

- Users can send receipt photos as replies to operation messages.
- Preserve the original image and extracted text under the data-retention and access-control policy.
- Extract merchant, timestamp, total, taxes/discounts where present, item descriptions, quantities, unit prices, and line totals.
- Validate arithmetic and flag inconsistencies.
- Match receipts to bank transactions using amount, merchant, time window, currency, and other evidence.
- A receipt matched to a card transaction enriches that transaction; it does not create another expense.
- A cash receipt may create a new expense if no existing operation represents it.
- Support split purchases, multiple receipts, tips, discounts, and uncertain matches.

## Refund workflow

Returns are first-class ledger events.

- Match full refunds to original purchases and reverse original category/item allocations.
- Match partial refunds to exact items and quantities when evidence permits.
- If a partial refund cannot be confidently assigned to an item, ask the user to identify the returned item.
- Preserve links between original purchases, return events, and adjustments.
- Support delayed refunds and bank descriptions that differ from the original transaction.

## Hosting constraint

Investigate the free Django hosting service with the approximately 500 MB limit identified by the owner. Verify what the quota measures, runtime, persistence, sleep behavior, request limits, webhook behavior, and background execution before choosing it.

The hosted environment may run the Django interface and a lightweight Telegram Bot API webhook/clarification service. It must not host the authoritative transaction database or local inference.

## Acceptance outcomes

- Most routine transactions need no human clarification.
- A receipt enriches an existing purchase instead of duplicating it.
- Household transfers do not inflate income or spending.
- Refunds reverse original purchase allocations.
- Both members can correct records through interfaces suited to their devices.
- The owner can inspect and explain every reported total.
