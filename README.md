# Aeonancefi

**Aeon + Finance** — a private household finance tracker focused on one goal: **minimum effort to understand where our money goes**.

Aeonancefi combines bank transactions, cash expenses, paper and digital receipts, automatic categorization, refund reconciliation, and household analytics. Telegram is the primary everyday interface; Django provides management and reporting; a laptop performs local processing whenever available.

This repository is the project's documentation and architectural source of truth. Runtime components live in separate repositories; a dedicated `Platform` repository assembles pinned components through Git submodules.

## Product at a glance

- **Telegram-first:** a separate Bot API bot for notifications, user replies, photos, and clarifications; a Telethon owner-account client only for authorized workflows Bot API cannot provide.
- **Full manual control:** Django for creating, editing, correcting, reviewing, and reporting operations; conversational Telegram workflows for quick household entries.
- **One canonical ledger:** bank events, cash entries, receipts, categories, refunds, and learned rules share the same domain model.
- **Low-effort automation:** deterministic categorization first; local OCR and LLM assistance only where useful.
- **Local-first data:** the PC hosts the authoritative transaction and category database. Lightweight cloud services collect events and preserve clarification work while the PC is offline.
- **Traceable accounting:** receipts enrich purchases instead of duplicating them; refunds reverse original allocations; internal transfers and cash withdrawals are not counted as expenses.
- **Account-aware:** bank/card and cash accounts have balances, opening points, reconciliation, explicit currencies, and transfer handling.
- **Offline-tolerant:** when the PC is offline, cloud services queue events, answers, evidence references, and requested changes; any hosted read view is visibly stale and non-authoritative.
- **Privacy by default:** protect credentials, Telegram sessions, receipts, financial records, backups, and recovery keys.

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
