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
- Currency precision, rounding, and timezone boundaries.
- Multi-currency conversion and reporting-rate reproducibility.
- /sum UAH/USD/EUR conversion, original-currency breakdowns, and missing-rate behavior.
- Monthly category budget compound-key uniqueness across period/category/scope/currency.
- Budget remaining calculations after refunds, split allocations, and category corrections.
- Sliding-average snapshots, zero-spend months, window boundaries, and recalculation after historical edits.
- Unclassified spend separation and stale cloud budget projections while the PC is offline.
- Independent Telegram access and budget-change audit history for both household members.
- Pending authorization → posted transaction reconciliation, declines, reversals, and chargebacks.
- Bank-to-cash withdrawals, cash deposits, opening balances, cash-count reconciliation, and account balance discrepancies.
- Shared/member attribution, split allocations, and allocation-total reconciliation.

### Workflow and synchronization
- PC offline for extended periods.
- Duplicate webhook and Telegram deliveries.
- Worker interruption during processing.
- Repeated clarification answers.
- Expired, stale, unauthorized, or conflicting answers.
- Cloud queue acknowledgement and reconnect synchronization.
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

### Worker availability and AI scheduling
- PC heartbeat expiry and disconnected-state detection.
- Separate sync connectivity and AI readiness; verify status transitions and stale status handling.
- AI pause/resume and resource guard behavior under GPU load, gaming/foreground activity, CPU/RAM pressure, and model runtime failure.
- Confirm no model is loaded or inference started while policy defers AI.
- Confirm sync, deterministic categorization, manual whole-transaction categorization, and partial allocations continue while AI is deferred.
- Manual partial allocations reconcile exactly and leave the remainder unclassified.
- Deferred inference jobs resume idempotently after AI readiness returns.

### Operations and recovery
- Backup creation, integrity verification, retention, and restore.
- Full recovery of both database and referenced receipt/evidence files.
- Encryption-key loss/rotation and recovery from an independently stored key copy.
- Migration testing against a backup copy.
- Credential revocation and replacement.
- Health checks, queue-age monitoring, and failure notifications.

## Initial delivery order

The canonical implementation sequence and iteration acceptance gates are maintained in [Implementation iterations](implementation-iterations.md). Do not maintain a competing phase order here.

The high-level order is:

1. Verify Monobank delivery, Telegram Bot API delivery, and durable cloud intake.
2. Deliver Monobank card transaction notifications to the shared household Telegram group.
3. Accept and associate authorized text replies.
4. Accept receipt photos; implement basic local OCR and investigate supported receipt decoding.
5. Introduce the first local SQLite financial database with convenient manual access.
6. Configure the canonical category taxonomy, deterministic rules, and benchmarked local LLM categorization.
7. Complete local synchronization, offline recovery, Django management/reporting, accounting completeness, additional providers, and operational hardening.

The cloud event/message inbox used in the first iterations is transport storage only. It is not the financial ledger. The PC SQLite database introduced later is authoritative.

## Performance and deployment gates

- Benchmark OCR and LLM candidates on the actual laptop under the 4 GB model-memory constraint.
- Measure total runtime memory, CPU usage, latency, disk traffic, and accuracy; model weight size alone is insufficient.
- Verify the free host's approximately 500 MB quota semantics, persistent storage, sleep behavior, request limits, webhook reliability, and background execution.
- Measure SQLite write contention and lock/retry rates before deciding whether to migrate to PostgreSQL.
- Verify Silpo access method, authentication, terms, and item-level data completeness before committing to an adapter.

## Cross-document consistency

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
