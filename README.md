# Aeonancefi

**Aeon + Finance** — a private household finance tracker focused on one goal: **minimum effort to understand where our money goes**.

Aeonancefi combines bank transactions, cash expenses, paper and digital receipts, automatic categorization, refund reconciliation, and household analytics. Telegram is the primary everyday interface; Django provides management and reporting; a laptop performs local processing whenever available.

This repository is the project's documentation and architectural source of truth. Runtime components live in separate repositories; a dedicated `Platform` repository assembles pinned components through Git submodules.

## Product at a glance

- **Telegram-first:** one shared household group with both members and the bot; reply to a bot transaction message to attach receipts, describe purchases, or correct data. Telethon is reserved for owner-authorized workflows the Bot API cannot provide.
- **Full manual control:** Django for creating, editing, correcting, reviewing, and reporting operations; conversational Telegram workflows for quick household entries.
- **One canonical ledger:** bank events, cash entries, receipts, categories, refunds, and learned rules share the same domain model.
- **Low-effort automation:** deterministic categorization first; local OCR and LLM assistance only where useful.
- **Local-first data:** the PC hosts the authoritative transaction and category database. Lightweight cloud services collect events and preserve clarification work while the PC is offline.
- **Traceable accounting:** receipts enrich purchases instead of duplicating them; refunds reverse original allocations; internal transfers and cash withdrawals are not counted as expenses.
- **Account-aware:** bank/card and cash accounts have balances, opening points, reconciliation, explicit currencies, and transfer handling.
- **Budget-aware:** request UAH/USD/EUR totals, category spend and remaining monthly limits, and compare spending with a persisted sliding average through compact Telegram buttons or optional command shortcuts.
- **Offline-tolerant:** when the PC is offline, cloud services queue events, answers, evidence references, and requested changes; any hosted read view is visibly stale and non-authoritative.
- **Privacy by default:** protect credentials, Telegram sessions, receipts, financial records, backups, and recovery keys.

## What using Aeonancefi should feel like

The normal path should require almost no bookkeeping: a transaction arrives, the bot gathers available evidence, and the system classifies it. You only step in when something is genuinely ambiguous or inconsistent.

### Everyday purchase: interaction graph

The everyday interface is one shared Telegram group containing both household members and the Bot API bot. The bot posts each transaction as a normal message; either member replies to that message. The reply is linked to the notification first, then to the canonical operation when the PC processes the event. Telethon is a supplementary owner-account client only for capabilities the Bot API cannot provide.

```mermaid
flowchart TD
    A["Monobank reports a card transaction"] --> B["Cloud stores the source event durably"]
    B --> C["Bot posts a transaction message with a stable reference"]
    B --> D["PC worker receives the event"]
    D --> E["finance-core creates or updates the canonical operation"]
    E --> F["Try to match an available itemized digital receipt"]
    C --> G["A household member replies to that message"]
    G --> H["Bot stores the reply against the notification reference"]
    H --> I["Cloud queues the reply and any attached evidence"]
    I --> J["PC worker links the reply to the operation"]
    E --> J
    F --> K{"Itemized receipt matched?"}
    K -->|Yes| N["Validate receipt and categorize line items"]
    K -->|No| L{"User supplied a receipt or details?"}
    J --> L
    L -->|Yes| M["Process supplied photo or text"]
    L -->|No| O["Use transaction details and known rules"]
    M --> N
    N --> P["PC validates and locally AI-checks every cloud-generated category"]
    O --> P
    P --> Q{"Material ambiguity or mismatch?"}
    Q -->|No| R["Save the operation and available allocations"]
    Q -->|Yes| S["Ask one focused question"]
    S --> T["Member answers or edits the original reply"]
    T --> U["Store the new reply revision and reprocess"]
    U --> P
    R --> V["Make the operation available in Django reports"]
    R --> W["Learn a scoped rule only when justified"]
```

The cloud inbox can notify you and preserve replies while your laptop is offline. Replies are associated with the bot's transaction-message reference, not an assumed local ledger ID. The laptop later joins the queued event and replies, processes them, and updates the canonical ledger. Until then, the bot shows processing as pending.

### Example conversation

```text
You pay 684.20 UAH at Silpo.

Bot:
  Monobank purchase — Silpo — 684.20 UAH
  Reply to this message with a receipt photo,
  a product list, or a short explanation.

You:
  [replies to the transaction message with a receipt photo]

Bot:
  Receipt found and matched to this purchase.
  8 items recognized. Total: 684.20 UAH.
  6 items categorized automatically.
  2 items need your input:
    • "Face cr cream" — 129.00 UAH
    • "Coffee Arabica" — 95.00 UAH
  Reply with the corrections, for example:
  "Face cream is skincare; coffee is groceries."

You:
  [edits the original reply] Face cream is skincare.
  Coffee is groceries.

Bot:
  Saved. Purchase reconciled: 684.20 / 684.20 UAH.
  Categories and item allocations updated.
```

This is an illustrative interaction, not a promise that every receipt will be recognized perfectly. A matched Silpo digital receipt with complete line items can be categorized per good. AliExpress is a better example of an irregular mixed merchant: item-level data may be unavailable or hard to classify. In that case, the bot offers manual whole-purchase or partial allocation buttons immediately. If the PC is online but AI is paused because the GPU is busy, the same manual path remains available; inference waits.

### Corrections should be conversational and auditable

The bot should keep each question attached to its transaction and each answer attached to the field or item it resolves. You should be able to:

- Answer or clarify in plain language: "That was skincare, not groceries."
- Correct a product name or OCR misspelling: "It's 'Face cream', not 'Face cr cream'."
- Edit your existing reply; the bot receives the edit, reprocesses the new content, and reconsiders the affected decision.
- Delete your own reply to retract that answer only if the selected Telegram client can reliably observe deletion events in the household group. Bot API alone does not provide a general group-message deletion update; otherwise, edit the reply to withdraw its content.
- Replace a receipt, attach another receipt, or detach a wrongly matched one.
- Correct the amount, category, merchant, item, quantity, or account, with an audit trail.

The bot updates the existing operation rather than creating another expense. Editing a reply replaces its previous content and triggers idempotent reprocessing; it does not reverse the bank transaction. A correction overrides an automated suggestion. Learned rules remain scoped and editable; a one-time answer must not silently become universal.

### Other common paths

| Situation | Expected behavior |
|---|---|
| Familiar merchant and reliable rule | Categorize automatically; no question. |
| Purchase with a receipt | Attach receipt to the bank transaction, extract items, and reconcile the total. |
| Product list instead of a photo | Parse the list, match items where possible, and ask only about unresolved details. |
| Silpo digital receipt available | Retrieve it through the configured integration and match it to the transaction; use OCR if unavailable. |
| No receipt | Categorize from merchant, transaction description, account, and known rules; ask only if still ambiguous. |
| Cosmetics, coffee, or an unfamiliar transfer to a friend | Ask for the missing category, purpose, or item only when existing evidence/rules cannot decide. |
| Transfer between household members | Treat as an internal transfer; do not ask and do not count it as income or spending. |
| Cash purchase | Add it through a short bot flow or Django; attach a receipt and categorize it like any other expense. |
| Full refund | Match it to the original purchase and reverse its original item/category allocations. |
| Partial refund | Match the exact item and quantity when possible; otherwise ask which item was returned. |
| Pending card authorization later becomes posted | Update/reconcile the same economic operation; do not count it twice. |
| Laptop offline | Queue events, answers, manual category allocations, and receipt evidence securely; show pending status and process them after sync. |
| PC online but GPU busy / AI paused | Continue sync, deterministic rules, and manual categorization; defer model jobs until the PC reports AI-ready. |
| Unmatched or conflicting evidence | Keep the operation unresolved and ask one focused question; never silently guess. |

### Sums, category budgets, and asking the bot

Each household member can independently request totals and category progress from the bot. Examples: `/sum UAH` for month-to-date net spending converted to UAH, `/summary UAH` for category spending, limits, remaining amounts and sliding averages, and `/budget groceries 12000 UAH` to set this month's groceries limit. The same budget data is available in Django; no separate spreadsheet or per-user budget store is maintained. Unclassified spend is shown separately until a reliable category is assigned. See [Budgets, category limits, and household summaries](specs/budgets-and-category-limits.md) for exact behavior.

### Shared reference chats and asking the bot

Keep the canonical definitions visible in Telegram rather than burying them in configuration files. Alongside the household transaction group, use dedicated reference chats (or topics, if preferred) for lists such as:

- Categories and subcategories.
- Merchant and product aliases.
- Known recipients and household members.
- Reusable classification rules and their scope.
- Accounts and payment sources.

The bot should be able to show these lists, add or rename an entry, archive an obsolete one, and explain where a rule is used. Any Telegram management surface is only a view over the canonical database, not a separate source of truth. Changes use the same validation and audit history as Django. The owner can still perform complete management in Django.

You can also ask the bot for useful information without referring to a transaction: show this month's spending, compare categories, find uncategorized operations, list pending questions, explain a total, or find a transaction. Ask for clarification only when the requested change is ambiguous or destructive.

### After the transaction

Once processed, the operation becomes part of the same ledger used by Django. You can inspect and edit it there, manage categories and reusable rules, review the audit history, and explore monthly or annual charts by category, item, merchant, recipient, account, cash/card, and household member.

The bot handles routine collection and clarification; Django is the full control panel. Neither interface owns a separate financial record set.

## System outline

`External sources → cloud intake/queues → authenticated sync → PC worker → finance-core → authoritative local database`

`Telegram users ↔ Telegram Bot API workflows`

`Django UI/API → authenticated application boundary → finance-core`

The PC remains authoritative. The remote database is a synchronized cache of the PC database, not just an event queue: it can serve cached views and apply deterministic metadata-based categorization using PC-confirmed mappings. Every remote-generated category assignment is provisional and sets `local_ai_review_required=true`, even when remote deterministic metadata rules are certain. The PC validates it and locally AI-checks it before verification; resource deferral leaves it visibly pending. PC corrections and verified decisions flow back to update the remote cache. Connectivity and AI readiness are separate: the PC may synchronize while inference is paused. OCR and LLM inference run locally, not on the free web host. PC synchronization remains available while AI is paused by resource policy; manual full/partial categorization stays available without inference. Receipt files may be staged in encrypted temporary cloud storage while the PC is offline, then transferred to the PC and removed according to retention rules.

## Specifications

| Specification | Scope |
|---|---|
| [Product and user workflows](specs/product-and-user-workflows.md) | Telegram and Django interfaces, categories, receipts, refunds, hosting constraint, user experience |
| [System architecture and deployment](specs/architecture-and-deployment.md) | Authority boundaries, cloud/local split, SQLite, synchronization, deployment |
| [Repository architecture and shared interfaces](specs/repository-architecture-and-interfaces.md) | Repository ownership, dependency direction, SQLAlchemy/Alembic, Pydantic contracts, APIs, deployment boundaries |
| [Ledger and accounting](specs/ledger-and-accounting.md) | Canonical domain, money/time, matching, transfers, refunds, corrections, reporting semantics |
| [Budgets and category limits](specs/budgets-and-category-limits.md) | Multi-currency totals, category budgets, remaining spend, sliding averages, offline projection rules |
| [Integrations and local processing](specs/integrations-and-local-processing.md) | Monobank, Silpo, Telegram, OCR, receipt decoding, local models, LLM boundaries |
| [Security, data integrity, and recovery](specs/security-and-recovery.md) | Threats, credentials, network boundaries, audit, encrypted backups, recovery |
| [Quality requirements and roadmap](specs/quality-and-roadmap.md) | Tests, quality gates, performance and deployment verification |
| [Implementation iterations](specs/implementation-iterations.md) | Ordered delivery plan, iteration outcomes, acceptance gates, immediate first milestone |
| [AI engineering stack and practices](specs/ai-engineering-stack-and-practices.md) | Vacancy research, Python/LLM/C++ stack, LangGraph, RAG, MCP, evaluation, observability, production practices, applied learning |

The README is the short project entry point. Detailed requirements belong in the focused specifications. Update the owning specification when a requirement changes and keep this navigation current.

## Repository strategy

The target repository boundaries are documented in [Repository architecture and shared interfaces](specs/repository-architecture-and-interfaces.md). Create repositories only when a boundary needs independent dependencies, tests, ownership, or deployment. The target set includes `finance-contracts`, `finance-core`, `integrations`, `telegram-bot`, `telegram-client`, `receipt-processing`, `model-runtime`, `local-worker`, `django-web`, and `Platform`.

Do not create all repositories upfront. The first vertical slice needs only durable Monobank event intake and Telegram notification delivery; the local financial database, OCR, categorizer, Django management, and additional integrations arrive in later iterations.

## First delivery sequence

1. Verify Monobank event delivery, Bot API delivery, and cloud persistence.
2. Deliver new Monobank card transaction notifications to the shared household Telegram group.
3. Accept authorized text replies and associate them with the correct notification.
4. Accept receipt photos, set up basic local OCR, and investigate/implement supported receipt decoding.
5. Introduce the first local SQLite financial database with convenient manual access.
6. Configure canonical categories, deterministic rules, and a benchmarked local LLM categorizer.
7. Complete PC synchronization, offline handling, Django management/reporting, refunds, Silpo, and operational hardening.

The exact gates and scope are in [Implementation iterations](specs/implementation-iterations.md). The order intentionally proves notifications before building the complete ledger and processing stack.

## Scope

Aeonancefi is for household income and spending. It is not a DeFi portfolio tracker, investment platform, banking/payment application, or third-party accounting service.

---

*Product direction and architectural constraints are defined in the linked specifications. Provider capabilities, receipt decoding methods, model selection, exact hosting, and migration triggers must be verified by research or measurement.*
