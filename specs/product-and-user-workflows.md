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

- Use one Bot API bot in the shared household group for transaction notifications, replies, receipts, clarifications, and status updates for both members.
- Use Telethon under the owner's account only for specific owner-authorized capabilities that the Bot API cannot provide. Keep it supplementary; neither member needs a separate bot or interface.
- A transaction message should accept a receipt photo, product list, or explanation as a reply. Associate the reply with the bot notification using chat ID and message ID; link it to the canonical operation when the PC has processed the corresponding source event.
- Editing a user reply must update the stored input and trigger reprocessing of the affected transaction decision. Re-evaluate the edited content against current evidence and rules; replace conclusions derived from the prior version rather than stacking a second answer. Preserve message edit/version history for audit and safe retries. This edits the answer, not the bank transaction itself.
- Deleting a user reply may retract its contribution only if deletion events are reliably observable through the selected Telegram client. Do not promise this through Bot API alone; verify whether the owner Telethon client can observe deletions in the actual group. If unavailable, users can edit the reply to explicitly withdraw or correct it.
- Prefer native Telegram interactions: reply to the transaction and edit that reply when correcting it. Add buttons or commands only where they materially reduce ambiguity; do not require users to learn a command vocabulary.
- Make recent operations easy to find and correct. Ask for confirmation only before destructive financial changes.
- Both household members should be able to add cash income/expenses, correct recent operations, assign categories, explain ambiguous purchases, and attach receipts with minimal typing.

The Bot API bot and owner Telethon client have separate identities, permissions, and credentials. Both household members use the shared group and reply to the bot's transaction messages. Attribute every action to its actual sender using verified Telegram numeric user IDs; never rely on display names or usernames. Keep the owner session within the owner's explicitly authorized scope.

### Button-driven Telegram budget controls

The bot should expose a compact inline-keyboard interface rather than making users memorize commands or type category names. Commands such as /sum UAH may remain as shortcuts, but all common budget actions must be reachable through buttons.

The private bot chat is the default surface for each member's own navigation and summaries; the shared household group remains the place for transaction notifications, receipts, and transaction-specific questions. Both members use the same bot and can independently open **Overview**, **Budgets**, **Transactions to review**, and **Add cash operation**. Authorization and response visibility are determined by the sender's numeric Telegram ID and household policy.

Budget flow: **Budgets → month → currency (UAH/USD/EUR) → scope (household/member) → category**. The category page shows net spend, limit, remaining, sliding average, and data freshness. **Change limit** opens a numeric keypad and a confirmation step; no free-text category entry is needed. Paginate long category lists and sort over-limit/near-limit categories first. Store personal navigation defaults separately from shared budget data.

For a transaction that cannot be categorized from reliable metadata or itemized receipt evidence, show category buttons derived from the configured taxonomy and context, plus **Categorize manually**, **Mixed purchase**, **Attach receipt**, **Not sure**, and **Skip for now**. A whole-transaction category is accepted only when the member confirms it applies to the entire purchase. Manual categorization offers **Entire purchase** or **Split purchase**. Split mode allows named items or unnamed portions to be allocated to categories; it shows the allocated and remaining amounts and requires reconciliation before completion. Partial allocations may be saved, with the remainder explicitly unclassified. Do not force a merchant into one category based on merchant identity alone.

Example: a matched Silpo digital receipt with complete line items can be categorized per good. AliExpress is a better mixed-merchant example: an order may lack a usable per-good receipt, and item descriptions are irregular. Offer manual full or partial allocation immediately rather than waiting for an AI response.

Budget edits and transaction answers become durable, versioned commands in the cloud queue. The PC validates and applies them to the canonical ledger/budget store. Manual categorization commands are accepted even when the PC is offline or AI is paused; the cloud shows them as pending until the PC acknowledges application. The bot shows queued/applied/rejected states; stale buttons cannot overwrite newer records. While the PC is offline, show last-sync time and never present pending changes or stale aggregates as committed/current.

### Django

Django is the owner's full management and reporting interface, not a requirement for routine bookkeeping.

It must support:
- Creating, editing, voiding/deleting, searching, filtering, and reviewing operations.
- Inspecting and correcting imported records, duplicate matches, receipt associations, and category decisions.
- Managing the category taxonomy and reusable mappings/rules.
- Reviewing operation history and automated decisions.
- Monthly and annual reports with category, item, merchant, recipient, cash/card, income, expense, refund, and net cash-flow breakdowns.
- Pie/donut charts, trends, comparisons, and drill-downs that explain how totals were calculated.
- Account balances and movements, cash withdrawals/deposits, pending versus posted bank activity, and household/member attribution.
- Multi-currency reports show original amounts and a clearly identified converted household total using a documented rate/date policy.

Imported and manually entered operations use the same canonical ledger, validation, audit, and reconciliation rules.

### Telegram sums, category summaries, and monthly limits

Each household member can independently ask the bot for household totals and category summaries. Support concise commands such as /sum UAH, /summary UAH, and /budget; /budget groceries 12000 UAH sets the current month's groceries limit. The bot may support natural-language equivalents, but the basic commands must remain predictable.

- /sum UAH, /sum USD, and /sum EUR return month-to-date net household spending converted to the requested currency, excluding internal transfers. State the period and conversion basis; show original-currency contributions and never add unlike currencies directly.
- /summary UAH returns category net spend, configured limit, remaining amount, sliding average, and unclassified spend separately.
- /budget shows current-month category limits and progress. A member can set/update a category limit for the current month.
- Each member may make requests independently; responses must respect the household's configured visibility and authorization policy.
- The bot uses the same canonical budget records and ledger aggregates as Django. It must not keep a separate spreadsheet-like budget state.
- Django provides full editing/history and category-level charts. Historical limits remain available for comparison.

See [Budgets, category limits, and household summaries](budgets-and-category-limits.md) for calculations, persistence, currency conversion, and stale/offline behavior.

### Operation entry and review

Manual entry must capture the information relevant to the operation type: amount, currency, date/time, account or payment source, operation kind, category, counterparty/merchant, description, and optional item allocations/evidence. Defaults may reduce typing but must remain visible and editable. Support income, expenses, internal transfers, refunds/returns, and explicit adjustments. Do not silently treat a bank authorization, pending card operation, declined operation, reversal, or final posted transaction as separate expenses.

Support shared household expenses and member attribution without assuming every operation belongs equally to both members. Make ownership/attribution and any split explicit and editable. Category is the primary classification; optional tags are supplementary and must not become a competing category system.

### Cash handling

Cash income and expenses affect the configured cash account. A cash withdrawal from a bank/card account is an internal transfer into cash, not an expense; a cash deposit back to a bank account is the reverse transfer. Support opening cash balances, cash-count reconciliation, and explicit adjustment entries with a reason and audit history. Never silently overwrite a calculated balance to match a physical count.

## Categories and learned definitions

The owner defines the canonical household category taxonomy through Django or the authorized Telegram management interface; both update the same canonical database.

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

## Clarification behavior

Questions should include enough context to identify the operation, offer concise choices where possible, and accept a short free-text answer. Do not silently finalize an unresolved operation when the user does not answer. Expire or remind according to a configurable policy, without losing the pending state. Reuse an answer as a future rule only when its scope is clear; keep rules inspectable, editable, and removable. Conflicting or low-confidence rules must fall back to asking.

## Acceptance outcomes

- Most routine transactions need no human clarification.
- A receipt enriches an existing purchase instead of duplicating it.
- Household transfers do not inflate income or spending.
- Refunds reverse original purchase allocations.
- Both members can correct records through interfaces suited to their devices.
- The owner can inspect and explain every reported total.

### Cloud-assisted classification and PC review

The cloud has a synchronized cache of the PC database and may classify transactions deterministically from reliable metadata and PC-confirmed mappings while the PC is offline. Every cloud-generated category assignment is provisional and marked `local_ai_review_required=true`; it is not a final ledger decision, even when remote deterministic metadata rules produced it.

When synchronized, the PC validates each provisional assignment against the current canonical taxonomy and rules, then runs local AI to double-check every cloud-generated assignment. This is required even when the remote deterministic result appears certain; resource policy may defer the check, leaving it pending rather than silently skipping it. Users can still correct or manually allocate the purchase; validated PC corrections are sent back to the cloud and replace the cached provisional result.

The cloud may reuse only PC-confirmed mappings/rules. It cannot learn a reusable rule from its own provisional classification. Review state belongs to each item allocation when a transaction is split, so one confirmed item does not falsely verify the entire purchase. Bot summaries must distinguish provisional/pending-local-AI-review amounts from AI-verified categorized spending.

