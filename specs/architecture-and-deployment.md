# System architecture and deployment

## Architectural boundaries

Implementation is split into independently testable repositories and assembled in the documentation/root repository through Git submodules. Do not build one monolithic application containing Telegram, Django, OCR/LLM workers, and all integrations.

Provisional component boundaries:
- `telegram-client`: Telethon user-account client and Telegram workflows.
- `django-web`: Django management interface, administration, reports, charts, and settings.
- `finance-core`: canonical ledger, operation lifecycle, categories, rules, matching, and refunds.
- `local-worker`: laptop scheduler and job orchestration.
- `receipt-processing`: image preprocessing, OCR adapters, receipt parsing, and validation.
- `integrations`: Monobank, Silpo, and future source adapters.
- `model-runtime`: local model configuration, inference adapters, benchmarks, and evaluation.

Names and boundaries are provisional. Confirm dependency direction and deployment needs before creating repositories. Each implementation repository owns its code, tests, CI, dependency management, and technical documentation. Shared contracts must be versioned and tested.

## Authority and trust boundaries

The PC/laptop is the authoritative host for:
- Transaction ledger and account records.
- Canonical categories and tags.
- Learned aliases, mappings, and classification rules.
- Reconciliation state and financial history.

Cloud services are limited to event collection, webhook handling, Telegram delivery, and durable clarification transport while the PC is offline. Cloud-side pending work is not a second ledger and must not become authoritative for categories or financial decisions.

The local worker fetches cloud work, validates it against canonical local data, applies it idempotently, and acknowledges completion. The PC initiates authenticated outbound connections where practical. Do not expose SQLite, Django administration, or an unrestricted PC API directly to the public internet.

## Cloud collector and clarification service

The lightweight cloud service should:
- Receive Monobank webhooks and other externally delivered events.
- Persist raw events and pending work before acknowledging delivery.
- Expose authenticated APIs for laptop workers and Telegram components.
- Deliver Bot API prompts, clarification questions, reminders, and status notifications.
- Optionally host the lightweight Telegram Bot API webhook alongside Django.
- Persist pending clarification requests and answers while the PC is offline.
- Synchronize them with the PC on reconnect using stable IDs, idempotency, expiry/retry policies, and explicit delivery/acknowledgement states.

The cloud queue is transport/workflow state only. The PC remains canonical and validates/applies answers. Keep the hosted service stateless where practical, but do not sacrifice durable queue behavior.

If the chosen free host sleeps or cannot guarantee webhook delivery/background execution, verify Telegram webhook retry behavior and use a reliable persisted queue or a suitable always-on service. Do not rely on an unverified sleeping web host as the only durable event receiver.

## Laptop worker

When available, the laptop should:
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

The worker must tolerate long offline periods, duplicate deliveries, retries, and interrupted processing.

## Database

Start with SQLite on the PC as the lightweight default. Keep all database access behind finance-core/service interfaces; Telegram, Django, and workers must not be coupled to SQL implementation details.

Required SQLite practices:
- Transactions and foreign-key enforcement.
- Unique constraints and idempotency keys.
- WAL mode where appropriate.
- Bounded busy timeout and retry handling.
- Short write transactions.
- Controlled application-level write path/queue for concurrent writers.

Never share the SQLite database file with cloud services. Never place the live database on Google Drive or another network/synchronization filesystem.

Define measurable migration triggers for PostgreSQL or another server database:
- Sustained write contention.
- Multiple independent writers that cannot be serialized safely.
- Remote/network database access requirements.
- Unacceptable lock/retry rates.
- Database size, availability, or operational needs that exceed SQLite's practical limits.

Keep migration feasible through repository-owned export/migration paths and automated integrity checks.

## Synchronization protocol

The protocol between cloud services and the PC must define:
- Stable identifiers for source events, clarification requests, answers, and acknowledgements.
- Idempotency behavior for duplicate deliveries and retries.
- Authentication and authorization for every client.
- Durable pending states and explicit acknowledgement.
- Expiry, retry, and dead-letter/error handling.
- Conflict detection when a record changes while a clarification is outstanding.
- Versioning for API payloads and schema evolution.
- Recovery and resynchronization after long offline periods.

A clarification answer must not be applied to a different or already-invalidated operation. Preserve enough context/version information to detect stale answers and ask again when necessary.

## Deployment and operations

- Django and the lightweight Telegram webhook may share a host only if measured limits and operational behavior support it.
- OCR and LLM inference run on the laptop, not the free web host.
- The local worker runs opportunistically when the laptop is powered on and has free capacity.
- External webhook receivers persist events before returning success.
- Secrets are injected through deployment configuration, not source control.
- Services expose health, queue age, retry, and failure status without leaking financial details.
- Hosting provider, exact queue technology, sync transport, and deployment topology remain open decisions pending verification and benchmarks.

## Data flow

`External source → cloud durable event intake → authenticated sync → PC worker → finance-core validation/reconciliation → authoritative local database`

For clarification:

`PC worker → hosted pending clarification → Telegram Bot API → user answer → hosted durable answer queue → PC sync → canonical validation/application → acknowledgement`

For receipts:

`Telegram reply or direct upload → evidence storage → OCR/parsing → candidate match → finance-core reconciliation → enrich existing purchase or create eligible cash expense`
