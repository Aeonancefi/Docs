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
- **Offline-tolerant:** when the PC is offline, cloud services queue events, answers, evidence references, and requested changes; any hosted read view is visibly stale and non-authoritative.
- **Privacy by default:** protect credentials, Telegram sessions, receipts, financial records, backups, and recovery keys.

## What using Aeonancefi should feel like

The normal path should require almost no bookkeeping: a transaction arrives, the bot gathers available evidence, and the system classifies it. You only step in when something is genuinely ambiguous or inconsistent.

### Everyday purchase: interaction graph

The everyday interface is one shared Telegram group containing the two household members and the bot. The bot posts each transaction as a normal message; either member simply replies to or quotes that message. The reply itself identifies the transaction, so routine work does not depend on per-transaction inline keyboards or memorized commands.

```mermaid
flowchart TD
    A["You pay by Monobank card"] --> B["Monobank sends transaction event"]
    B --> C["Cloud intake stores event safely<br/>and prevents duplicate imports"]
    C --> D["Bot sends transaction message"]
    C --> E["Event syncs to your laptop"]
    E --> F["finance-core creates or updates<br/>the canonical transaction"]
    D --> G{"Can the purchase be<br/>understood automatically?"}
    G -->|No receipt needed| H["Known merchant / rule / context<br/>classifies it"]
    G -->|Receipt or details available| I["You reply to the transaction<br/>with a photo or product list"]
    I --> J["System tries to retrieve a matching<br/>Silpo digital receipt when possible"]
    J --> K{"Digital receipt found<br/>and matched?"}
    K -->|Yes| N["Use digital receipt items"]
    K -->|No| L["Laptop runs Ukrainian OCR<br/>and parses the photo or text"]
    L --> M["Validate merchant, date, items,<br/>quantities, discounts and total"]
    M --> O["Match evidence to the transaction"]
    N --> O
    O --> P["Apply deterministic category rules;<br/>use local LLM only for ambiguity"]
    H --> Q["Reconcile transaction, receipt,<br/>items, allocations and total"]
    P --> Q
    Q --> R{"Evidence and totals<br/>consistent, confidence sufficient?"}
    R -->|Yes| S["Save categorized operation<br/>and item allocations"]
    R -->|No| T["Bot asks only the missing question<br/>or shows the mismatch"]
    T --> U["You answer, choose, or correct"]
    U --> V["Validate the answer and update<br/>the operation / item allocations"]
    V --> Q
    S --> W["Learn a scoped reusable rule<br/>when the answer supports one"]
    W --> X["Operation is ready for reports"]
```

The cloud inbox can notify you and preserve replies while your laptop is offline. The laptop later processes the queued event and evidence; until then, the bot must show that processing is pending rather than pretending the local ledger has already been updated.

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
  [replies] Face cream is skincare.
  Coffee is groceries.

Bot:
  Saved. Purchase reconciled: 684.20 / 684.20 UAH.
  Categories and item allocations updated.
```

This is an illustrative interaction, not a promise that every receipt or Silpo integration will be recognized perfectly. If the digital receipt is unavailable, OCR and parsing are the fallback; if both sources are uncertain, the bot asks instead of inventing data.

### Corrections should be conversational and auditable

The bot should keep each question attached to its transaction and each answer attached to the field or item it resolves. You should be able to:

- Reply with a correction in plain language: "That was skincare, not groceries."
- Correct a product name or OCR misspelling: "It's 'Face cream', not 'Face cr cream'."
- Edit your existing reply; the bot receives the edit, reprocesses the new content, and reconsiders the affected decision.
- Delete your own reply to retract that answer. The bot removes its effect from the current interpretation and reopens the affected question when needed; this does not delete or undo the transaction.
- Replace a receipt, attach another receipt, or detach a wrongly matched one.
- Correct the amount, category, merchant, item, quantity, or account, with an audit trail.
- Ask the bot to show the current interpretation before confirming it.

The bot should update the existing operation, not create a second expense for every correction or repeated upload. Editing a user's reply replaces that input and triggers reprocessing; it never reverses the underlying bank transaction. Deletion-based retraction is supported only if the chosen Telegram client can reliably observe message-deletion events in the household group. A correction overrides an automated suggestion; learned rules are scoped and editable, and a one-time answer must not silently become a universal rule. Prefer ordinary replies and native message editing; do not add correction buttons or commands.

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
| Laptop offline | Queue events, answers, and receipt evidence securely; show pending status and process them after sync. |
| Unmatched or conflicting evidence | Keep the operation unresolved and ask one focused question; never silently guess. |

### Shared reference chats and asking the bot

Keep the canonical definitions visible in Telegram rather than burying them in configuration files. Alongside the household transaction group, use dedicated reference chats (or topics, if preferred) for lists such as:

- Categories and subcategories.
- Merchant and product aliases.
- Known recipients and household members.
- Reusable classification rules and their scope.
- Accounts and payment sources.

The bot should be able to show these lists, add or rename an entry, archive an obsolete one, and explain where a rule is used. These chats are an accessible management surface, not separate databases: every change updates the same canonical definitions used by transaction processing and Django, with validation and audit history. The owner can still perform complete management in Django.

You can also ask the bot for useful information without referring to a transaction: show this month's spending, compare categories, find uncategorized operations, list pending questions, explain a total, or find a transaction. Requests that change financial data or shared definitions must identify the intended change and be confirmed when ambiguous.

### After the transaction

Once processed, the operation becomes part of the same ledger used by Django. You can inspect and edit it there, manage categories and reusable rules, review the audit history, and explore monthly or annual charts by category, item, merchant, recipient, account, cash/card, and household member.

The bot handles routine collection and clarification; Django is the full control panel. Neither interface owns a separate financial record set.

## System outline

`External sources → cloud intake/queues → authenticated sync → PC worker → finance-core → authoritative local database`

`Telegram users ↔ Telegram Bot API workflows`

`Django UI/API → authenticated application boundary → finance-core`

The PC remains authoritative. Cloud-side queues hold transport and clarification state only; a hosted read projection may show the last synchronized state, while edits remain pending commands until the PC validates and applies them. OCR and LLM inference run locally, not on the free web host. Receipt files may be staged in encrypted temporary cloud storage while the PC is offline, then transferred to the PC and removed according to retention rules.

## Specifications

| Specification | Scope |
|---|---|
| [Product and user workflows](specs/product-and-user-workflows.md) | Telegram and Django interfaces, categories, receipts, refunds, hosting constraint, user experience |
| [System architecture and deployment](specs/architecture-and-deployment.md) | Authority boundaries, cloud/local split, SQLite, synchronization, deployment |
| [Repository architecture and shared interfaces](specs/repository-architecture-and-interfaces.md) | Repository ownership, dependency direction, SQLAlchemy/Alembic, Pydantic contracts, APIs, deployment boundaries |
| [Ledger and accounting](specs/ledger-and-accounting.md) | Canonical domain, money/time, matching, transfers, refunds, corrections, reporting semantics |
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
2. Deliver new Monobank card transaction notifications to the owner's Telegram bot.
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
