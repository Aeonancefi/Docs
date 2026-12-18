# Aeonancefi

**Aeon + Finance.** A private household finance tracker with one goal: **minimum effort to understand where our money goes**.

Aeonancefi combines Monobank operations, cash expenses, paper and digital receipts, automatic categorization, refund reconciliation, and monthly/annual analytics. Telegram is the primary interface. A laptop performs heavier local processing whenever available; lightweight cloud services collect events and preserve work while the laptop is offline.

This repository is the documentation and architectural source of truth. Implementation components will live in separate repositories and be assembled here through Git submodules. Do not put the Telegram client, Django application, OCR/LLM workers, and integrations into one monolithic repository.

## Product principles

- **Low effort first:** routine expenses should be categorized without asking either household member to explain them.
- **Ask only when needed:** ask for context only when deterministic rules and available evidence cannot classify an operation reliably.
- **Learn from answers:** explanations improve reusable merchant, recipient, item, and category rules. Do not assume every future transaction with the same person or merchant has the same purpose.
- **One real expense, one ledger effect:** a card transaction, receipt, and Silpo digital cheque may be evidence for the same purchase. Reconcile them instead of double-counting.
- **Correct accounting:** full and partial refunds reverse the original expense and its category/item allocation; a refund is not ordinary income.
- **Traceable automation:** every imported event, classification, match, correction, and user answer must be auditable and safe to retry.
- **Local-first intelligence:** OCR and LLM processing run locally on the laptop when possible. Financial records remain available while it is offline.
- **Privacy by default:** never commit credentials, Telegram session files, bank tokens, receipt images, or personal financial data.

## Telegram-first experience

Telegram is the primary interface for both household members.

- Use **Telethon** for a user-account client authenticated as the owner's Telegram account. It can read and interact with permitted chats and send transaction/receipt messages as that account.
- Use a separate **Telegram Bot API bot** for automated prompts, clarification requests, reminders, and status notifications.
- A transaction message should be replyable with a receipt photo. Use the reply relationship and transaction evidence to match the receipt.
- Users should not need a dashboard for routine bookkeeping. Django is for statistics, review, configuration, and corrections.

The user-account client and bot have different identities, permissions, and credentials. Keep sessions/tokens separate, restrict access, and document Telegram API limitations and account-security implications before deployment.

## Sources of financial data

1. **Monobank:** card transactions and account events, collected through a lightweight publicly reachable webhook/API service. Persist events before acknowledging them; process later and make ingestion idempotent.
2. **Cash:** quick manual income and expense entries through Telegram.
3. **Paper receipts:** photos sent as replies to operation messages or submitted directly. Extract receipt metadata and individual line items.
4. **Silpo:** automatically retrieve digital receipts and item-level purchase data through either the official MCP connection or a direct API/client integration. MCP and direct access are alternative adapters behind one stable integration interface; choose based on verified availability, authentication, terms, reliability, and maintainability. Do not make the rest of the system depend on one Silpo transport.
5. **Future sources:** keep ingestion extensible, but add integrations only for concrete needs.

## Automation and accounting

### Categorization

Use deterministic rules first: merchant aliases, MCC/category hints, transaction descriptions, known recipients, item names, and learned user corrections. Use a local LLM as a fallback to interpret ambiguous descriptions and explanations and suggest categories/items.

Expected behavior:
- Known grocery merchants → groceries, without a question.
- Known subscriptions and recurring services → configured categories.
- Transfers between you and your girlfriend → internal household transfers, without clarification prompts. Recognize both directions and exclude these movements from income/expense totals.
- Transfers to friends, cosmetics, coffee, and ambiguous merchants → ask only when existing rules and context are insufficient.
- An explanation such as "cosmetics and skincare" classifies the current operation and may teach a cautious reusable rule.
- Never invent amounts, receipt lines, or missing evidence. Low confidence creates a question, not a guess.

### Receipts and matching

- Preserve the original image and extracted text with appropriate access controls.
- Extract merchant, timestamp, total, taxes/discounts where present, item descriptions, quantities, unit prices, and line totals.
- Validate arithmetic and flag inconsistencies.
- Match receipts against bank transactions using amount, merchant, time window, currency, and other evidence.
- A receipt matched to a card transaction enriches that transaction; it must not create a second expense.
- A cash receipt may create a new expense if no existing operation represents it.
- Support split purchases, multiple receipts, tips, discounts, and uncertain matches.

### Returns and partial refunds

Returns are first-class ledger events, not generic income.

- Match a full refund to its original purchase and reverse original category/item allocations.
- Match partial refunds to the exact purchased item and quantity when evidence permits.
- If a partial refund cannot be confidently assigned to an item, ask the user to select or explain the returned item.
- Preserve links between original purchases, return events, and adjustments.
- Support delayed refunds and refunds whose bank description differs from the original transaction.

### Operation lifecycle

Use an explicit, retry-safe lifecycle. Exact state names may evolve, but the distinctions must remain:

`received → persisted → queued → processing → (awaiting_user | reconciled) → finalized`

Failures remain visible and retryable. A user answer resumes the relevant operation rather than creating a duplicate. Keep raw source events and derived ledger entries distinct.

## Django statistics and web interface

Build a Django website for monthly and annual household statistics, with clear visualizations:

- Category distribution, including attractive pie/donut charts.
- Spending by category over time.
- Individual purchased items and item-level totals.
- Merchant and recipient breakdowns.
- Income, expenses, refunds, and net cash flow.
- Monthly comparisons and annual summaries.
- Cash versus card spending.
- Household totals and per-member views where useful.

Reports distinguish gross purchases, refunds, and net spending. Category and item drill-downs explain how totals were calculated. The site does not host local inference.

**Web hosting constraint:** investigate the free Django hosting service with the approximately **500 MB limit** you identified. Verify what that quota measures, plus runtime, database persistence, sleep behavior, and request limits. The hosted environment may run the Django web interface and a lightweight Telegram Bot API webhook/clarification service; it must not become the authoritative transaction database or run OCR/LLM inference. The authoritative transaction and category database remains on your PC.

## Manual operation management and categories

Manual bookkeeping is a core feature, not an administrative afterthought. Imported and manually entered operations must use the same canonical ledger, validation, audit trail, and reconciliation rules.

### Django interface for the owner
- Create income, expense, and internal-transfer operations manually, including cash operations and corrections to imported records.
- Edit operation date/time, amount, currency, account/source, merchant or recipient, description, category, item allocations, and attached evidence where applicable.
- Delete or void incorrect operations with a confirmation step. Prefer auditable soft deletion/voiding over destructive removal; preserve source events and history, and provide a controlled way to correct mistaken deletions.
- Search, filter, inspect, merge duplicates, split allocations, and review unresolved receipt matches and categorization decisions.
- Provide a clear operation history showing original imported values, automated changes, manual edits, and who made each change.

### Telegram bot interface for the second household member
- Provide a faster conversational flow for adding cash expenses/income, correcting a recent operation, assigning a category, adding a short explanation, and attaching a receipt photo.
- Support compact commands and guided prompts, but do not require command syntax for common actions. Offer contextual buttons/replies for category selection and confirmation.
- Make recent operations easy to find and correct; destructive delete/void actions require explicit confirmation.
- A reply with a receipt photo or explanation should attach to the referenced operation whenever the relationship is unambiguous.
- Keep bot actions equivalent to the Django capabilities where practical, while optimizing the interaction for a phone and minimal typing.

### User-defined category system
- The owner defines and maintains the household category taxonomy through Django: create, rename, reorder, disable/archive, and optionally organize categories into parent/child groups.
- Every posted income or expense operation must be assigned to an active user-defined category or an explicitly configured system category. Draft/unresolved operations may remain uncategorized only while visibly awaiting classification.
- Categories are canonical shared data used by bank imports, cash entries, receipts, item allocations, rules, bot prompts, and reports. Do not create separate category lists in each component.
- Deterministic rules and the local LLM may suggest category assignments, but must use the configured taxonomy; they must never silently invent categories.
- When the bot encounters an unknown merchant/source, recipient, item, or category/tag, it asks a concise contextual question instead of guessing. The answer can create or update a reusable, canonical local definition or mapping (with confirmation where the answer is ambiguous), so future matching operations are handled automatically.
- Store learned aliases, source mappings, and classification rules in the same authoritative database as the category definitions; make them editable and auditable through Django.
- Category edits must preserve historical reporting semantics. Renaming a category does not rewrite history; merging or reassigning categories is an explicit audited operation. Archiving prevents new assignments but keeps historical records and reports intact.
- Internal household transfers use a dedicated transfer classification and are excluded from income/expense totals to prevent double counting.

## Execution architecture

### Lightweight cloud collector

- Receive Monobank webhooks and other externally delivered events.
- Persist raw events and pending work durably before acknowledging delivery.
- Expose authenticated APIs for laptop workers and Telegram components.
- Deliver bot prompts and reminders.
- Optionally host a lightweight Telegram Bot API bot/webhook alongside Django. Its scope is receiving Telegram updates, presenting clarification questions, accepting answers, and relaying those answers to the PC-hosted finance service.
- Keep the hosted bot responsive while the PC is offline by persisting pending clarification requests and user answers in a small durable cloud-side queue/state store. Synchronize them with the PC when it reconnects; use stable IDs, idempotency, expiry/retry policy, and explicit delivery/acknowledgement states so answers are not lost or applied twice.
- Treat the cloud-side queue as transport/workflow state only, not a second authoritative ledger or category database. Do not create conflicting category definitions in the cloud; the PC remains canonical and validates/applies answers when synchronized.
- Keep the hosted bot stateless where practical and lightweight enough for the free hosting limits. If the host sleeps or cannot guarantee webhook delivery/background execution, use Telegram webhook retries plus a reliable external/persisted queue or move this small service to a suitable always-on host.
- Remain small enough for low-cost/free hosting where practical.

Do not run OCR or LLM inference in the cloud collector. Do not depend on a sleeping web host as the only durable event receiver without verifying wake-up behavior, request timeouts, and webhook retry guarantees.

### Laptop processing worker

When the laptop is available, it should:
1. Fetch pending operations and source records.
2. Synchronize supported Silpo receipts.
3. Run image preprocessing and Ukrainian OCR.
4. Parse and validate receipt structure and line items.
5. Apply deterministic categorization and matching rules.
6. Invoke a local LLM only for ambiguous interpretation.
7. Reconcile purchases, receipts, transfers, and full/partial refunds.
8. Send only necessary clarification prompts through the bot.
9. Persist results, decisions, confidence, and processing logs.
10. Resume safely after interruption.

The worker tolerates long offline periods, retries, duplicate deliveries, and interrupted processing.

## Local OCR and model research

The laptop has a **4 GB RAM constraint for local models**. Treat this as a hard deployment constraint to benchmark, not an assumption that every small model fits. Keep OCR and language-model inference separate: receipt text recognition does not require a general-purpose vision LLM.

### Initial candidates to benchmark

| Component | Candidate | Why test it | Notes |
|---|---|---|---|
| OCR recognition | [PaddleOCR PP-OCRv5 East Slavic](https://www.paddleocr.ai/main/en/version3.x/algorithm/PP-OCRv5/PP-OCRv5_multi_languages.html) | Explicit Ukrainian, Russian, Belarusian and English support | Small recognition model; pair with compatible text detection. |
| OCR recognition | [PP-OCRv6 tiny Cyrillic ONNX](https://huggingface.co/metrika-labs/PP-OCRv6_tiny_rec_cyrillic_onnx) | Lightweight Cyrillic model including Ukrainian | Third-party model card/conversion; verify provenance, quality and license. |
| OCR runtime | [RapidOCR](https://github.com/RapidAI/RapidOCR) | ONNX-oriented CPU inference | Benchmark end-to-end receipt quality, not only character accuracy. |
| Small multilingual LLM | [Qwen3-0.6B GGUF](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF) | Small, Apache-2.0, multilingual model candidate | Test Ukrainian explanations, JSON reliability, and category accuracy. |
| Small multilingual LLM | [Qwen3-1.7B GGUF](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF) | Potentially stronger interpretation at relatively small size | Quantized weights are not total runtime memory; benchmark realistic context sizes. |
| Receipt VLM experiment | [Receipt-VLM Qwen2.5-VL-3B GGUF](https://huggingface.co/mazenDDr/receipt-vlm-qwen2.5-vl-3b-GGUF) | Receipt-focused extraction experiment with published evaluation | Not Ukrainian-ready; CORD-derived conventions may not transfer. Vision projector adds substantial memory. |

**AirLLM is an experiment, not the assumed answer to 4 GB system RAM.** Its layer-wise approach is advertised around fitting large models into limited GPU VRAM. That does not automatically mean practical CPU-only inference inside 4 GB of system RAM. Benchmark actual runtime, storage traffic, latency, and memory use on the target laptop. Compare against llama.cpp GGUF CPU inference and small ONNX OCR models.

Prefer a cascade: image preprocessing → compact OCR → deterministic receipt parser and arithmetic checks → small LLM only for ambiguous fields. A vision-language model is an optional fallback, not the default for every receipt.

Model selection must consider license, Ukrainian-language quality, actual peak system RAM, CPU speed, disk requirements, structured-output reliability, and performance on a representative local receipt test set. Do not ship model weights in Git; document reproducible download sources and checksums separately.

## Repository organization

This `Docs` repository is the documentation root. Implementation will be split into independently testable repositories and connected through Git submodules.

Proposed boundaries (names are provisional):
- `telegram-client` — Telethon user-account client, bot integration, message/reply workflows.
- `django-web` — Django application, administration, reports, charts, settings.
- `finance-core` — canonical ledger, operation lifecycle, categories, rules, reconciliation, refunds.
- `local-worker` — laptop scheduler, job execution, OCR/LLM orchestration.
- `receipt-processing` — image preprocessing, OCR adapters, receipt parsing and validation.
- `integrations` — Monobank, Silpo, and future external source adapters.
- `model-runtime` — local model configuration, inference adapters, benchmarks, evaluation.

Avoid premature repository creation: confirm boundaries against dependency direction and deployment needs. Each implementation repository owns its code, tests, CI, dependency management, and technical documentation. Shared contracts are versioned and tested.

## Security and data handling

- Never commit Telegram session files, bot tokens, Monobank tokens, passwords, private keys, receipt photos, or real transaction exports.
- Use least-privilege credentials and separate secrets for the user client, bot, collector, and integrations.
- Encrypt backups and sensitive stored data; define retention and restore procedures.
- The PC is the authoritative host for the transaction ledger, category/tag definitions, learned aliases/rules, and related metadata. Start with SQLite as the lightweight default; keep database access behind the finance-core/service layer rather than coupling Telegram, Django, and workers directly to SQL details.
- Use SQLite transactions, foreign keys, uniqueness/idempotency constraints, WAL mode where appropriate, bounded busy-timeout/retry handling, and short write transactions. Route concurrent writes through a controlled application-level write path/queue; never assume SQLite supports multiple simultaneous writers.
- Back up the database automatically to Google Drive and to a private GitHub repository in the organization. Encrypt backups before they leave the PC; never commit plaintext financial data, credentials, Telegram sessions, or encryption keys. Use consistent SQLite snapshots/backup tooling rather than copying a live database file, and test restore regularly.
- Treat GitHub as a secondary encrypted backup destination, not the live database or a transaction-by-transaction event log. Define snapshot cadence, retention, repository size controls, and recovery procedures so Git history does not grow without bound.
- Keep database schema changes versioned and reproducible. Django migrations and Django admin may manage schema evolution and administrative data workflows where appropriate, while the canonical domain model remains in finance-core. Test migrations against a backup copy before production use.
- Define measurable migration triggers for PostgreSQL or another server database: sustained write contention, multiple independent writers that cannot be serialized safely, remote/network database access, unacceptable lock/retry rates, or database size/availability needs. Keep migrations feasible through a repository-owned migration/export path and automated integrity checks.
- Treat Telegram messages, receipt text, and model outputs as untrusted input.
- Require explicit user confirmation for ambiguous financial corrections. Never initiate bank transfers or other financial actions.
- Keep an audit trail for automatic decisions and user overrides.
- Provide a way to export and fully back up the ledger independently of the hosting provider.

## Quality requirements

- Idempotent ingestion and processing.
- Durable queue and retry/recovery tests.
- Exact decimal arithmetic for money; never use binary floating point for ledger amounts.
- Explicit currency handling.
- Tests for duplicate transactions, receipt matching, household transfers, full refunds, partial refunds, delayed refunds, discounts, and split receipts.
- Golden receipt fixtures with personally identifying details removed.
- OCR and LLM evaluations measured against labeled examples, including Ukrainian product names and local receipt layouts.
- Deterministic rules must be explainable and testable without an LLM.
- LLM output must be schema-validated and must never directly mutate finalized ledger data without validation.
- Backups and migrations must be tested.

## Initial milestones

1. Define the canonical ledger and household/account model.
2. Build Telegram ingestion and manual cash operations.
3. Implement Monobank collection with a durable queue and idempotency.
4. Add receipt photo replies, OCR, parsing, and transaction matching.
5. Add deterministic categorization, learned rules, and minimal clarification prompts.
6. Implement full and partial refund reconciliation.
7. Add Silpo receipt synchronization and item-level enrichment.
8. Build Django monthly/annual statistics and visual drill-downs.
9. Benchmark local OCR and LLM candidates on the target laptop and optimize the worker.
10. Harden deployment, backups, privacy, monitoring, and independent component CI.

## Scope boundaries

Aeonancefi is not a DeFi portfolio tracker, investment platform, accounting service for third parties, or banking/payment application. Its scope is household income and spending: Monobank, cash, receipts, categories, items, refunds, and useful statistics.

---

*This README records the initial product direction and architecture. Implementation details, model choices, hosting provider, and repository boundaries remain subject to measured experiments and documented decisions.*
