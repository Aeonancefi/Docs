# Quality requirements and delivery roadmap

## Engineering requirements

Each implementation repository owns its code, tests, CI, dependency management, and technical documentation. Shared contracts and schemas are versioned and tested across repository boundaries.

Required engineering properties:
- Idempotent ingestion and processing.
- Durable queues, bounded retries, and restart recovery.
- Exact decimal/integer arithmetic for money.
- Explicit currency and timezone handling.
- Schema-validated API and model payloads.
- Explainable deterministic rules.
- Auditable automated decisions and user overrides.
- Safe migrations and tested backups.
- No secrets, session files, real receipts, or personal financial exports in source control.

## Test coverage

### Ledger and accounting
- Duplicate source events and repeated processing.
- Duplicate receipt matching and one-purchase/multiple-evidence scenarios.
- Household transfers in both directions and one-sided bank visibility.
- Full, partial, delayed, and ambiguous refunds.
- Discounts, taxes, tips, split purchases, and multiple receipts.
- Manual edits, voids, duplicate merges, and audit history.
- Currency precision, rounding, and timezone boundaries.- Currency precision, rounding, and timezone boundaries.
- Multi-currency conversion and reporting-rate reproducibility.
- Pending authorization → posted transaction reconciliation, declines, reversals, and chargebacks.
- Bank-to-cash withdrawals, cash deposits, opening balances, cash-count reconciliation, and account balance discrepancies.
- Shared/member attribution, split allocations, and allocation-total reconciliation.

### Workflow and synchronization
- PC offline for extended periods.
- Duplicate webhook and Telegram deliveries.
- Worker interruption during processing.
- Repeated clarification answers.
- Expired, stale, unauthorized, or conflicting answers.
- Cloud queue acknowledgement and reconnect synchronization.- Cloud queue acknowledgement and reconnect synchronization.
- Hosted Django stale read projections and queued commands while the PC is offline.
- Conflicting edits, optimistic concurrency, rejected commands, and user-visible outcomes.
- Temporary evidence staging, transfer verification, expiry, and cleanup.
- Failed jobs, retry exhaustion, and recovery.

### OCR and categorization
- Golden receipt fixtures with personal details removed.
- Ukrainian product names and local receipt layouts.
- Low-quality images, partial receipts, and arithmetic inconsistencies.
- OCR/LLM evaluation against labeled examples.
- LLM schema violations, invented values, unknown categories, and prompt-injection-like receipt content.
- Deterministic rule tests that do not require an LLM.

### Operations and recovery
- Backup creation, integrity verification, retention, and restore.- Backup creation, integrity verification, retention, and restore.
- Full recovery of both database and referenced receipt/evidence files.
- Encryption-key loss/rotation and recovery from an independently stored key copy.
- Migration testing against a backup copy.
- Credential revocation and replacement.
- Health checks, queue-age monitoring, and failure notifications.

## Initial delivery order

1. **Domain foundation:** define canonical ledger, household members, accounts, categories, operation lifecycle, audit model, and shared contracts.1. **Domain foundation:** define canonical ledger, household members and permissions, bank/card/cash accounts, opening balances, categories, operation lifecycle, item allocations, audit model, and shared contracts.
2. **Local persistence:** implement SQLite behind finance-core services, idempotency, controlled writes, migrations, and tested encrypted backups.
3. **Synchronization:** define authenticated cloud-to-PC protocol, durable event intake, clarification queue, acknowledgements, retries, and offline recovery.3. **Synchronization:** define authenticated cloud-to-PC protocol, durable event intake, clarification and manual-command queues, stale read projections, evidence staging, acknowledgements, retries, and offline recovery.
4. **Telegram workflows:** add Telethon owner client, Bot API clarification bot, cash operations, receipt replies, and authorized user flows.
5. **Monobank:** implement event collection, normalization, durable persistence, and reconciliation.
6. **Receipt processing:** add image preprocessing, Ukrainian OCR, parsing, arithmetic validation, and matching.
7. **Categorization:** add deterministic rules, learned mappings, minimal clarification, and optional local LLM fallback.
8. **Refunds and Silpo:** implement refund reconciliation and Silpo digital receipt adapter(s), including item-level enrichment.
9. **Django:** implement full operation/category management, review workflows, monthly/annual statistics, charts, and drill-downs.
10. **Hardening:** benchmark local models, verify hosting limits, improve monitoring, privacy controls, recovery, and independent component CI.

This order is a dependency-oriented starting plan, not a requirement to create every repository immediately. Confirm repository boundaries and interfaces before splitting implementation.

## Performance and deployment gates

- Benchmark OCR and LLM candidates on the actual laptop under the 4 GB model-memory constraint.
- Measure total runtime memory, CPU usage, latency, disk traffic, and accuracy; model weight size alone is insufficient.
- Verify the free host's approximately 500 MB quota semantics, persistent storage, sleep behavior, request limits, webhook reliability, and background execution.
- Measure SQLite write contention and lock/retry rates before deciding whether to migrate to PostgreSQL.
- Verify Silpo access method, authentication, terms, and item-level data completeness before committing to an adapter.

## Release and operational readiness## Cross-document consistency

The product spec defines user-visible behavior; the architecture spec defines deployment and trust boundaries; the ledger spec defines financial invariants; the integration spec defines source/model adapters; the security spec defines controls; and this document defines verification. When requirements overlap, keep one canonical detailed definition and link to it rather than allowing conflicting copies. Shared API/schema contracts must be versioned and compatibility-tested.

## Release and operational readiness

A component is not ready for routine use until:
- Its failure and retry behavior is tested.
- It can resume safely after restart.
- Its data contracts are documented.
- Sensitive configuration is externalized.
- Its logs and health signals are useful without exposing private financial information.
- Backup/restore or replay behavior is documented where the component handles durable data.
- Cross-component compatibility is tested against the supported contract versions.
