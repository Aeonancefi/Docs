# Budgets, category limits, and household summaries

## Purpose

Provide fast, currency-aware answers to questions such as:

- How much have we spent this month in UAH, USD, or EUR?
- How much has each category spent, what is its monthly limit, and how much remains?
- How does current category spending compare with our recent monthly average?
- What limits have we set for this month?

The same budget and reporting data must be available through Telegram and Django. Neither interface keeps its own copy of budgets.

## Currency-aware totals

Every operation retains its original amount and ISO currency. Never add UAH, USD, and EUR amounts directly.

Telegram supports compact requests such as /sum UAH, with a default period of month-to-date. The response reports the total in the requested currency, the period, the conversion policy/rate date, and a breakdown of how much came from each original currency. Equivalent requests work for USD and EUR. A period can be specified explicitly when needed.

Use the household reporting conversion policy defined by the ledger. For reproducibility, each converted contribution records the original amount/currency, target currency, rate, rate source, rate date, and rounded result. Do not silently substitute a missing rate; report the unconverted amount and the missing conversion.

A total must state what it measures: net spending, gross purchases, income, refunds, or account balance. /sum UAH defaults to month-to-date net household spending, excluding internal transfers. It is not a bank/card balance query.

## Category summary and budget interaction

Both household members can request summaries independently. The bot responds to the requesting member in the same private conversation when available, or in the shared group without exposing information outside the household's configured access policy.

A category summary for a requested currency and period includes, per category:

- Net spending so far, after linked refunds.
- Monthly limit in that currency, if configured.
- Remaining amount (limit minus net spending), which may be negative.
- Recent sliding average monthly spend, with the averaging window stated.
- Difference from the sliding average.
- Unclassified/pending spend shown separately, never silently assigned to a category.

Keep requests concise and conversational. Examples:

- /sum UAH — month-to-date net spending converted to UAH.
- /summary UAH — category breakdown with limits, remaining amounts, and sliding averages.
- /budget — current month's configured category limits and progress.
- /budget groceries 12000 UAH — set or replace the current month's groceries limit.

The exact command parser may accept case-insensitive currency codes and natural-language equivalents, but the above forms must be supported. Validate category names against the canonical taxonomy; ask one concise question if a name is ambiguous. A budget change must identify the actor, period, category, currency, old/new values, and timestamp in the audit history.

Django provides the full monthly limit editor, history, category summaries, and charts. Telegram is the quick read/update interface, not a separate budget store.

## Button-driven Telegram budget interface

Use one Bot API bot for both household members. Each person can open the bot privately for personal, uncluttered budget controls; the shared group remains the transaction/evidence space. The same inline-keyboard actions are also available in the group when a transaction is being clarified. Every callback is authorized by the sender's numeric Telegram ID, not by possession of an old button message.

The main menu is compact:

- **Overview** — month-to-date household spend, selected currency, categorized/unclassified/pending totals, and last synchronization time.
- **Budgets** — current month, household/member scope, currency, and category progress.
- **Transactions to review** — only items requiring a decision.
- **Add cash operation** — a short guided flow for cash expenses/income.
- **Settings** — personal display defaults; shared taxonomy and household settings remain owner-authorized.

Budget navigation is button-first: choose month → choose UAH/USD/EUR → choose household or personal scope where authorized → tap a category. The category view shows spent, limit, remaining, sliding average, and freshness. Actions are **Change limit**, **Change scope**, **Back**, and **Done**. A limit edit uses category and currency buttons, then a compact numeric keypad with clear, backspace, and confirm; typed prose is not required. Confirm the proposed value before queuing the change.

The summary should use paginated category buttons rather than a long keyboard. Show over-limit and near-limit categories first, then the rest alphabetically; never imply that an unclassified amount belongs to a selected category. Each member's last-used currency, period, and scope may be stored as UI preferences, but budget records remain shared canonical data.

When receipt integration provides a complete, matched itemized bill, such as a supported Silpo digital receipt, classify its goods individually using deterministic product mappings and local AI only where necessary. Do not ask the user to classify the whole merchant merely because the merchant is broad.

For an ambiguous transaction without sufficient item evidence, such as an AliExpress order, present a compact set of context-appropriate category buttons plus **Categorize manually**, **Mixed purchase**, **Attach receipt**, **Not sure**, and **Skip for now**. **Categorize manually** opens two paths: **Entire purchase** (one category for the full amount) and **Split purchase** (allocate portions/items across categories). Split allocation lets the member add an item/description or unnamed portion, select a category, and enter/adjust its amount with the keypad. Show allocated and remaining amounts continuously; require exact reconciliation to the transaction total before marking the allocation complete. Allow partial manual categorization to be saved while the remainder stays explicitly unclassified. Never infer that the unallocated remainder belongs to an already selected category. **Not sure** leaves the operation unclassified.

Manual categorization must be available whenever AI processing is unavailable, whether the PC is offline, the AI worker is paused, or resource policy defers inference. It must not wait for AI availability. Manual answers are durable commands and can be queued remotely for later authoritative application.

Buttons are versioned commands, not direct database mutations. The cloud stores the actor, command ID, target operation/budget, expected record version, selected values, and creation time. The PC validates permissions, category state, period, currency, expected version, and ledger invariants before applying the command. Duplicate callbacks are idempotent. A stale button is rejected with a refreshed view rather than overwriting newer data. Show **Queued**, **Applied**, **Rejected**, or **Needs review** distinctly; never show a queued edit as committed. While the PC is offline, the bot may accept and queue a budget-limit change, but must label it pending and keep the displayed remaining amount based on the last confirmed limit and last synchronized ledger projection.

Use Telegram's callback data only for opaque, compact action IDs; keep command payloads server-side. Expire or invalidate old keyboards after state changes. Avoid placing sensitive financial details in callback data or public group messages. For private summaries, use the user's private bot chat; in the shared group, return only the household-approved shared view.

## Budget persistence model

Persist monthly limits and the corresponding sliding-average snapshot in a dedicated category-budget table (or equivalent normalized model). A proposed logical record contains:

| Field | Meaning |
|---|---|
| period_start | First calendar day of the budget month in the household timezone |
| category_id | Canonical category identifier |
| scope_id | Household-wide or a specific household member; use an explicit household scope for shared budgets |
| currency_code | ISO 4217 currency for the limit and its average |
| limit_amount | User-configured monthly limit |
| sliding_avg_amount | Calculated average monthly net spend over the configured prior-month window |
| sliding_avg_months | Number of completed months included |
| sliding_avg_calculated_at | Calculation timestamp |
| calculation_version | Version of the calculation policy |
| created_at, updated_at | Audit timestamps |

Use a unique compound key across period_start, category_id, scope_id, and currency_code. This extends the requested date/category key because currencies and household/member scopes must not collide. The budget period is a month, not an arbitrary daily date.

Store monetary values as exact decimal/integer minor units with explicit currency precision. A limit is denominated in one currency; do not mix currencies within a budget row. A category can have separate UAH, USD, or EUR limits if the household explicitly configures them.

The sliding average is derived from completed prior months, using net category spending after refunds and the same currency/reporting conversion policy as the budget row. State the window (initial default: previous three completed months) and whether months with zero spend are included; include zero-spend months. Recalculate when the underlying ledger or conversion data changes, and persist the snapshot and calculation metadata so the displayed figure is explainable and reproducible. Do not treat the average as a user limit or overwrite the user's configured limit with it.

## How remaining budget is calculated

A budget does not need an AI model to decrement during the day. It is a query over categorized ledger allocations:

remaining = monthly_limit - net_categorized_spend

When a transaction is finalized or its category allocation changes, the report reflects that ledger state. Refunds reduce the original category's net spend. Transfers do not consume category budgets.

The system must distinguish three states:

1. **Categorized:** a deterministic rule or reviewed local processing has assigned the operation/allocation to a canonical category. Count it immediately.
2. **Unclassified:** the transaction is known, but the category is not yet reliable. Show it in a separate unclassified amount; do not pretend it belongs to a category.
3. **Pending source/processing:** the event or user evidence has not yet reached the authoritative PC ledger. Show the pending status and last-sync time where applicable; do not claim the budget projection is current.

Where an operation has item-level allocations, category spend is calculated from those allocations. Where only operation-level categorization exists, use the operation's category. Never count both the operation total and its item allocations.

## Categorization without a cloud AI model

The cloud service can accept bank events and deliver Telegram notifications without running an LLM. The PC-side finance service applies deterministic mappings first: explicit user rules, merchant aliases, MCC hints, transaction descriptions, account context, and previously confirmed mappings. A category known from these rules can update the budget as soon as the operation is committed. Merchant identity is not product identity: a general retailer such as Silpo can sell groceries, household supplies, medicine, and personal-care products in one transaction, but a matched itemized digital receipt can provide the product evidence needed to classify each good. AliExpress is a better example of an irregular mixed merchant: order data may not be available per item, and product descriptions may be inconsistent or ambiguous. Do not assume an AliExpress purchase can be classified from the merchant alone.

Unknown or ambiguous transactions remain unclassified until evidence or a user answer resolves them. Receipt items can be categorized later by deterministic item/merchant mappings or the local LLM. When the category is resolved, the budget view is recomputed from the ledger; no separate decrement/increment bookkeeping is needed.

An always-on LLM is not required for budget tracking. A small always-available worker can apply deterministic rules and recompute totals without loading a model; invoke the local model only when a transaction or receipt is genuinely ambiguous and the PC's AI execution policy permits it. Manual whole-transaction or partial allocation must remain available while AI is deferred. A spare Android phone may be benchmarked later as an optional worker host, but do not make reliability depend on it until sustained background execution, memory, thermal behavior, charging safety, connectivity recovery, and restart supervision have been tested. The cloud must not invent or finalize category assignments independently of the PC authority. A hosted bot summary may use a last-synchronized budget projection and must show its freshness. While the PC is offline, new bank events can be shown as pending/unclassified, but category remaining amounts must not be presented as fully up to date. This avoids a second competing category engine in the cloud.

## Scope and integrity rules

- Budgets apply to expenses, not income or internal transfers.
- Refunds reduce the category and period of the original purchase according to the reporting policy; do not count a refund as new income.
- A purchase spanning multiple categories consumes each category by its reconciled allocation.
- An uncategorized amount remains visible outside category budgets.
- Editing a transaction, category, allocation, refund, or currency conversion must recalculate affected summaries and averages idempotently.
- Historical limits and average snapshots remain available for comparison; changing this month's limit must not rewrite previous months.
- A category rename preserves its identity; category merge/reassignment follows the ledger's audited category migration rules.
- Household and member-specific budgets are separate scopes. Do not infer a member split from shared household spending.

## Initial delivery

Introduce budget persistence and reporting with the first usable local ledger/category implementation, not in the first Monobank notification-only slice. Add Telegram read commands when category totals can be computed from canonical ledger data; add budget editing after the budget table and audit path exist.

Acceptance:
- UAH, USD, and EUR sums never mix raw currencies and show conversion provenance.
- Category summary shows net spend, configured limit, remaining amount, sliding average, and unclassified spend separately.
- Deterministic category assignments update summaries without requiring an LLM.
- Unknown transactions do not silently consume an arbitrary category budget.
- Budget edits are scoped, audited, and immediately reflected in the current period.
- Tests cover refunds, split allocations, missing exchange rates, offline/stale projections, and duplicate event processing.

## Cloud-side deterministic classification and local verification

The cloud database mirrors the latest PC-synchronized household data as a cache. It can use transaction metadata and previously PC-confirmed mappings to apply deterministic category suggestions without waiting for the PC. Such assignments are provisional and must be marked `local_ai_review_required=true`; they are not yet PC-verified category decisions, even if the cloud's deterministic mapping is exact.

When the PC reconnects, it validates provisional assignments against its current canonical taxonomy and local deterministic rules, then performs the required local-AI double-check for every cloud-generated assignment. This AI check is not conditional on ambiguity; resource policy may defer it, but may not silently skip it. Until the check completes, show provisional spend separately from AI-verified category spend (or clearly label it as pending local-AI review); do not treat it as a final verified budget allocation. A manual user correction is authoritative once validated by the PC and clears/replaces the relevant provisional assignment.

The PC publishes corrections and verified classifications back to the cloud cache. Cloud-side deterministic results may be based on PC-confirmed mappings, but must never teach or confirm a mapping from their own unreviewed output. Track review state per item allocation where purchases are split. Keep cloud provisional, pending-local-AI-review, PC-verified, user-corrected, and unresolved totals distinguishable.

