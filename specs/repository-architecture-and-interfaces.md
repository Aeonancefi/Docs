# Repository architecture and shared interfaces

## Purpose and governing decisions

This document defines the intended repository boundaries, ownership, dependency direction, shared Python interfaces, deployment responsibilities, and rules for evolving the system. The implementation is deliberately staged: repositories are created when an iteration needs an independently testable or deployable boundary, not merely because a box appears in this design.

The system has one financial authority: the local PC database. Cloud services receive external events, deliver Telegram messages, and retain durable transport/workflow state while the PC is offline. They do not independently finalize financial records, categories, balances, or reports.

Core decisions:

1. Keep provider, Telegram, OCR, LLM, web, and deployment code outside the financial domain.
2. Keep one canonical ledger and one category taxonomy.
3. Expose stable versioned contracts at process/network boundaries.
4. Use SQLAlchemy 2.x and Alembic in `finance-core`; Django ORM is not a second writable financial model.
5. Use Pydantic 2 for external API, command, event, and model-output schemas. Domain invariants remain in `finance-core`.
6. Use SQLite locally first. Do not put its live file on a network or synchronization filesystem.
7. Build the first Monobank-to-Telegram vertical slice before implementing the full platform.
8. Prefer a modular monolith within each deployment boundary over premature microservices.

## Target repositories

The target layout is the long-term separation, not a requirement to create all repositories immediately.

| Repository | Owns | Must not own |
|---|---|---|
| `Docs` | Product requirements, architecture, decisions, contracts documentation, iteration plan | Runtime application code or live financial data |
| `finance-contracts` | Versioned Pydantic schemas for commands, events, API requests/responses, integration results, and model suggestions | SQLAlchemy models, database access, accounting decisions |
| `finance-core` | Canonical financial domain, ledger services, category/rule semantics, SQLAlchemy persistence, Alembic migrations, audit and reconciliation | Telegram, Django views, provider SDKs, OCR engines, LLM runtime |
| `integrations` | Monobank and Silpo adapters, provider authentication, webhook parsing, source-event normalization and provider-specific receipt decoding | Canonical ledger rules, Telegram conversations, user-facing reporting |
| `telegram-bot` | Bot API interaction, onboarding, transaction notifications, text/photo intake, clarification conversations | Direct database writes, provider credentials, independent category taxonomy |
| `telegram-client` | Telethon owner-account session and authorized owner-account workflows that Bot API cannot provide | Bot API bot identity, ledger persistence, shared business rules |
| `receipt-processing` | Image handling, OCR, receipt parsing, field validation, line-item extraction, receipt-to-transaction match candidates | Final financial writes, category authority, provider webhook intake |
| `model-runtime` | Local LLM loading/inference adapters, structured-output validation helpers, model configuration, benchmarks and evaluation | Ledger mutations, provider-specific business rules, canonical categories |
| `local-worker` | PC-side synchronization, job orchestration, retries, scheduling, calling core/receipt/model services | Reimplementing accounting or provider payload interpretation |
| `django-web` | Django UI/admin, manual review, category management, reports, charts, authenticated command/read API | A competing writable ledger or duplicate accounting logic |
| `Platform` | Git submodule pins, local/cloud deployment manifests, configuration templates, setup/backup/restore scripts and integration smoke tests | Domain logic or copies of component source |

### Repository creation policy

Do not create an empty repository just to reserve a name. Start with the smallest coherent set:

- `integrations` for the Monobank event receiver/adapter.
- `telegram-bot` for notifications and inbound messages.
- `finance-contracts` when the first cross-process payloads need a stable shared package.
- `finance-core` when the local financial ledger is introduced.
- `receipt-processing` when OCR/decryption work becomes independently testable.
- `local-worker` when PC-side processing and synchronization begin.

Add `model-runtime`, `django-web`, `telegram-client`, and `Platform` at the iteration where each becomes necessary. Until a boundary needs independent dependencies, tests, or deployment, keep its code as a clearly separated module in the relevant application repository. Do not split one service into several network services without a measured reason.

## Dependency direction

Dependencies point from adapters and applications toward contracts and domain services. The domain never imports a UI, provider SDK, OCR engine, or model runtime.

- `finance-contracts` has no dependency on `finance-core` or application repositories.
- `finance-core` owns its internal domain types and persistence mappings. It may expose service methods and map validated boundary data; its core domain must not require Pydantic or Django.
- `integrations`, `telegram-bot`, `receipt-processing`, and `model-runtime` depend on versioned contracts where data crosses a boundary.
- `local-worker` orchestrates these packages and invokes `finance-core` services. It does not copy their rules.
- `django-web` talks to the authenticated application API. It must not maintain a second set of writable SQLAlchemy/Django models for the same ledger.
- `telegram-client` submits commands through the same application boundary as other clients.
- `Platform` assembles pinned repositories; it is not imported by runtime applications.

A shared contract is a boundary schema, not an excuse to share every internal class. Avoid circular imports and cross-repository access to private implementation modules.

## Shared Python technology

| Concern | Standard | Ownership and rules |
|---|---|---|
| Financial persistence | SQLAlchemy 2.x | `finance-core` only; ORM mappings remain private to that package |
| Schema migrations | Alembic | Owned and released with `finance-core`; migrations are tested from supported prior schemas |
| Boundary schemas | Pydantic 2 | `finance-contracts`; versioned and backward-compatibility tested |
| HTTP API | Django views/DRF for hosted product API; small authenticated webhook endpoints in `integrations` | Keep API transport separate from domain services |
| HTTP clients | httpx | Use timeouts, bounded retries, explicit error mapping |
| Configuration | Environment variables plus typed settings | No secrets in source control or committed example files |
| Logging | Python standard logging with structured fields | Correlation IDs; redact financial details and secrets |
| Tests | pytest | Unit tests per package; contract and integration tests across boundaries |
| Packaging | pyproject.toml | Every Python repository declares dependencies, supported Python versions, and package version |

Do not use Django models as the common data model. Django is a presentation and administration framework. SQLAlchemy is framework-independent and allows the same persistence/domain package to run under the local worker, Telegram workflows, and tests. Django may use read-only projections for display, but all mutations must call the same application/domain services.

Do not make Pydantic models the domain model. Pydantic validates untrusted inputs and serializes outputs; `finance-core` enforces financial invariants independently of transport.

## Canonical APIs and contracts

All HTTP endpoints use a versioned prefix such as `/api/v1`. Commands and events carry stable IDs, schema versions, timestamps, actor/source metadata, and idempotency keys where applicable. Money is represented as decimal strings or integer minor units with an explicit ISO currency code; never serialize money as a binary floating-point number.

### Shared contract families

- `TransactionEvent`: normalized source event, including source/provider ID, event kind, account reference, amount/currency, event and posting timestamps, provider status, and source metadata.
- `CreateOperationCommand`: requested manual income, expense, transfer, or adjustment, including actor and idempotency key.
- `CorrectOperationCommand`: operation ID, expected version, changed fields, reason, actor, and idempotency key.
- `IncomingMessage`: Telegram user ID, chat/message/reply IDs, message type, text/caption, received time, and media reference.
- `EvidenceObject`: immutable evidence ID, media type, size, content hash, storage reference, source message, and retention metadata.
- `ReceiptExtraction`: candidate merchant/date/currency/total/tax/discount/items, raw OCR reference, field-level confidence, parser version, and validation issues.
- `CategorySuggestion`: existing category ID, confidence, explanation code, and rule/model provenance. A free-form category name is not an acceptable final assignment.
- `ClarificationRequest` and `ClarificationAnswer`: stable request ID, target operation/version, question context, authorized actor, answer, and lifecycle state.
- `SyncAcknowledgement`: event/command ID, applied/rejected/conflict outcome, resulting local version, and machine-readable reason.
- `CategoryBudget` and `BudgetSummary`: period/category/scope/currency, user limit, sliding-average snapshot metadata, categorized net spend, remaining amount, unclassified amount, and projection freshness.

Keep raw provider payloads as protected evidence in the integration intake store; do not force provider-specific fields into the canonical ledger schema. Contracts must be documented with examples and compatibility policy.

### Proposed application APIs

These are logical endpoints. Final HTTP methods and exact payload schemas are defined in the owning repository's OpenAPI/contract tests.

**Monobank event intake (`integrations`):**
- `POST /webhooks/monobank/{configured-endpoint}` — receive, validate, deduplicate, and durably store a provider event before acknowledging it.
- Internal worker/API operation to claim and normalize unprocessed source events.
- A bounded reconciliation operation for provider statement/polling data if webhook delivery is not a complete source of truth and the provider supports it.

**Telegram bot backend (`telegram-bot`):**
- Receives Bot API updates through webhook or polling, according to deployment.
- Sends transaction notifications using normalized event data.
- Accepts text and photo messages, preserving sender, reply, and message identifiers.
- Stores or forwards inbound message/evidence references durably; never writes ledger tables directly.

**PC synchronization (introduced with `local-worker`):**
- Fetch pending source events, user messages, evidence references, and commands using cursors.
- Acknowledge each item with applied, rejected, duplicate, or conflict status.
- Upload processed results and clarification requests/answers.
- Authenticate each client, enforce payload limits, and make all operations idempotent.

**Django application API (introduced with `django-web`):**
- Read transactions, accounts, categories, balances, evidence, and audit history.
- Submit create/correct/void commands with expected versions.
- Manage category definitions and mapping rules through the same domain service.
- Return reports derived from the canonical ledger or a clearly timestamped read projection.

Do not expose the local SQLite file or a privileged local API directly to the public internet. Prefer PC-initiated authenticated synchronization.

## Deployment boundaries and data authority

### Cloud

Cloud deployment may host the Monobank public receiver, Bot API webhook, Telegram notification delivery, and durable transport inbox/outbox. A lightweight persistent store is required even in the first iteration: webhook success must mean the event has been durably accepted, not merely received in process memory.

Cloud storage holds raw event delivery state, inbound message/evidence staging references, notification status, and clarification/command transport state. It is not the financial ledger. Do not calculate authoritative balances or finalize categories/refunds in cloud code.

The previously identified approximately 500 MB free-host quota must be measured and verified: determine whether it applies to database, filesystem, memory, bandwidth, or combined usage; verify sleep/wake behavior, persistence, webhook reachability, background execution, and retry semantics. Never assume a free sleeping host is a reliable webhook receiver without an external delivery/retry strategy.

### PC

The PC is authoritative for the financial ledger, canonical categories, rules, audit history, receipt evidence after transfer, and final reconciliation. Start with local SQLite through `finance-core`, SQLAlchemy 2.x, and Alembic.

SQLite requirements: foreign keys enabled; unique/idempotency constraints; short transactions; WAL where appropriate; bounded busy timeout/retries; consistent backup snapshots; controlled writes; explicit schema version. Do not put the live database on Google Drive, GitHub, or a network share.

The local worker can be offline for long periods. Cloud queues retain unprocessed inputs and answers until the PC reconnects. Commands are not shown as committed until the PC validates and applies them. A future hosted read projection must display its last-sync time and visibly indicate stale data.

### Evidence storage

Store binary evidence outside the relational database where practical, referenced by immutable ID and content hash. The PC evidence store is authoritative. If the PC is offline, use encrypted temporary cloud staging with size/type limits, retention, and checksums. Transfer and verify before deleting staging copies. A database backup without its referenced evidence is incomplete.

### Backup and recovery

Back up consistent SQLite snapshots plus referenced evidence, schema/migration metadata, and necessary configuration. Encrypt before upload to Google Drive and a private GitHub repository in the organization. Do not store secrets, Telethon sessions, plaintext receipts, or encryption keys in Git. Keep recovery keys independently and test full restore. GitHub stores encrypted snapshots, not a live database or transaction-by-transaction event log.

## Financial domain boundary

`finance-core` is the sole owner of:
- Accounts, account balances, household members, and attribution.
- Monthly category budgets, budget scopes, sliding-average snapshots, and spend aggregates.
- Operations: income, expense, transfer, refund/return, and audited adjustment/void.
- Canonical categories and optional supplementary tags.
- Merchant/recipient/item aliases and learned mapping rules.
- Source-event-to-operation provenance and idempotency.
- Receipt matching and item allocations.
- Pending/posted lifecycle reconciliation.
- Refund links and category/item allocation reversals.
- Audit history and reporting semantics.

Every mutation passes through a domain service. No bot handler, Django view, OCR parser, LLM, or provider adapter may execute direct ledger SQL or bypass validation. Use a repository/unit-of-work boundary internally; keep it small and do not expose SQLAlchemy sessions to other repositories.

## Provider and processing interfaces

Use stable interfaces with provider-specific adapters:

- `BankEventProvider`: verify/receive/normalize bank events; preserve provider IDs and statuses.
- `StatementProvider`: fetch bounded statement/balance data when supported.
- `DigitalReceiptProvider`: retrieve and decode provider receipts into the common receipt contract.
- `MessageTransport`: send notifications and receive user messages.
- `EvidenceStore`: store, retrieve, hash, and expire evidence objects.
- `ReceiptExtractor`: turn an image/document into a structured extraction candidate.
- `Categorizer`: produce a category suggestion from transaction, evidence, and the canonical category list.

Interfaces belong with the contract/owning integration boundary; provider SDKs and credentials remain in `integrations`. OCR and LLM implementations are replaceable. Do not let a provider-specific API type leak into `finance-core`.

Receipt decryption/decoding is an adapter capability, not a general assumption that every receipt is encrypted. Before implementing it, identify the exact source, payload format, encryption/signature scheme, key ownership, and terms/authorization. Keep keys outside source control; validate decrypted output as untrusted input and retain provenance. If the format is not documented or cannot be lawfully/securely decoded, report that blocker and use the supported image/OCR path.

## Local model boundary

Deterministic categorization runs before the local LLM. The model receives only the necessary transaction description/context and the configured category IDs/labels. It returns a schema-validated suggestion. It cannot access SQL, execute tools, invent transaction amounts, add categories, or mutate finalized records. Low confidence or conflicting rules produce a clarification.

The model runtime is selected by measured performance on the actual laptop, including the 4 GB RAM constraint. Benchmark peak total process/system RAM, CPU, disk traffic, latency, Ukrainian quality, structured-output validity, license, and accuracy. Model weights are downloaded separately and never committed to Git.

## Repository quality and release rules

Every repository owns its tests, CI, dependency declarations, and technical README. Minimum checks include formatting/lint, type checks where used, unit tests, package build, dependency/security checks appropriate to the project, and contract compatibility tests. Cross-repository integration tests run against pinned compatible versions in `Platform`.

Use semantic package versions for shared Python libraries. Pin exact compatible versions/commits in the assembly repository. A contract change must state whether it is backward compatible; deploy consumers before producers for additive changes, and use explicit version transitions for breaking changes. Do not coordinate compatibility by silently copying files between repositories.

## Applied AI engineering stack

The technology choices, agent/RAG/MCP adoption gates, C++ inference track, evaluation, observability, security practices, and vacancy-derived learning objectives are defined in [AI engineering stack and practices](ai-engineering-stack-and-practices.md). Follow that document when introducing model-runtime or agent orchestration dependencies; do not add frameworks to the core domain.

## Decisions deliberately deferred

Do not choose a cloud queue/database, hosting provider, OCR model, LLM, exact decryption method, or PostgreSQL migration date before testing. Keep provider credentials, deployment secrets, and user data out of repository source. Split or merge repositories only when independent deployment, dependency isolation, ownership, or CI cost demonstrates a real need.
