# Aeonancefi

**Aeon + Finance** — a private household finance tracker focused on one goal: **minimum effort to understand where our money goes**.

Aeonancefi combines bank transactions, cash expenses, paper and digital receipts, automatic categorization, refund reconciliation, and household analytics. Telegram is the primary everyday interface; Django provides management and reporting; a laptop performs local processing whenever available.

This repository is the project's documentation and architectural source of truth. Implementation components will live in separate repositories and be assembled here through Git submodules.

## Product at a glance

- **Telegram-first:** Telethon owner-account client plus a separate Bot API bot for prompts and clarifications.
- **Full manual control:** Django for creating, editing, correcting, reviewing, and reporting operations; conversational Telegram workflows for quick household entries.
- **One canonical ledger:** bank events, cash entries, receipts, categories, refunds, and learned rules share the same domain model.
- **Low-effort automation:** deterministic categorization first; local OCR and LLM assistance only where useful.
- **Local-first data:** the PC hosts the authoritative transaction and category database. Lightweight cloud services collect events and preserve clarification work while the PC is offline.
- **Traceable accounting:** receipts enrich purchases instead of duplicating them; refunds reverse original allocations; internal transfers and cash withdrawals are not counted as expenses.
- **Account-aware:** bank/card and cash accounts have balances, opening points, reconciliation, explicit currencies, and transfer handling.
- **Offline-tolerant:** when the PC is offline, cloud services queue events, answers, and requested changes; any hosted read view is visibly stale and non-authoritative.
- **Privacy by default:** protect credentials, Telegram sessions, receipts, financial records, backups, and recovery keys.

## System outline

`External sources → lightweight cloud intake/queues → authenticated sync → PC worker → finance-core → authoritative local database`

`Telegram users ↔ Telethon/Bot API workflows`

`Django ↔ finance-core` for operation management, category configuration, review, and analytics.

The PC remains authoritative. Cloud-side queues hold transport and clarification state only; a hosted read-only projection may show the last synchronized state, while edits remain pending commands until the PC validates and applies them. OCR and LLM inference run locally, not on the free web host. Receipt files may be staged in encrypted temporary cloud storage while the PC is offline, then transferred to the PC and removed according to retention rules.

## Specifications

Detailed requirements and constraints are maintained in focused documents:

| Specification | Scope |
|---|---|
| [Product and user workflows](specs/product-and-user-workflows.md) | Telegram and Django interfaces, categories, receipts, refunds, hosting constraint, user experience |
| [System architecture and deployment](specs/architecture-and-deployment.md) | Component boundaries, cloud/local split, SQLite, synchronization, deployment |
| [Ledger and accounting](specs/ledger-and-accounting.md) | Canonical domain, money/time, matching, transfers, refunds, corrections, reporting semantics |
| [Integrations and local processing](specs/integrations-and-local-processing.md) | Monobank, Silpo, Telegram, OCR, local models, LLM boundaries and evaluation |
| [Security, data integrity, and recovery](specs/security-and-recovery.md) | Threats, credentials, network boundaries, audit, encrypted backups, recovery |
| [Quality requirements and roadmap](specs/quality-and-roadmap.md) | Tests, quality gates, delivery order, performance and deployment verification |

The README is the short project entry point. The specification files contain the detailed requirements; update the relevant spec when a requirement changes and keep this overview/navigation current.

## Implementation repositories

The following boundaries are provisional and must be confirmed against dependency direction and deployment needs before creating repositories:

- `telegram-client` — Telethon client and Telegram workflows.
- `django-web` — Django management interface and reports.
- `finance-core` — canonical ledger, categories, rules, reconciliation, and refunds.
- `local-worker` — laptop scheduler and processing orchestration.
- `receipt-processing` — image preprocessing, OCR, parsing, and validation.
- `integrations` — Monobank, Silpo, and future source adapters.
- `model-runtime` — local model adapters, configuration, benchmarks, and evaluation.

Each implementation repository owns its code, tests, CI, dependencies, and technical documentation. Shared contracts are versioned and tested. Avoid creating repositories before their boundaries and interfaces are clear.

## Initial delivery direction

1. Define the canonical ledger, household/account model, categories, and shared contracts.
2. Implement local persistence, idempotency, migrations, and encrypted backup/restore.
3. Define cloud-to-PC synchronization and durable clarification handling.
4. Add Telegram workflows and manual cash operations.
5. Integrate Monobank, then receipt OCR/matching and deterministic categorization.
6. Add refund reconciliation and Silpo digital receipt enrichment.
7. Build Django management and monthly/annual reporting.
8. Benchmark local models and harden hosting, monitoring, privacy, and recovery.

## Scope

Aeonancefi is for household income and spending. It is not a DeFi portfolio tracker, investment platform, banking/payment application, or third-party accounting service.

---

*Product direction and architectural constraints are defined in the linked specifications. Provider choices, model selection, exact hosting, and provisional repository boundaries remain open until verified by research or measurement.*
