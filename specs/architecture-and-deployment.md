# System architecture and deployment

## Architectural boundaries

Keep clear module and dependency boundaries, but split code into separate repositories only when independent testing, dependencies, ownership, or deployment justify it. The `Platform` repository assembles the components through Git submodules when that assembly becomes necessary. Avoid both a tightly coupled monolith and premature microservices.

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

The cloud hosts a synchronized cache/replica of the PC-owned database, in addition to event collection, webhook handling, Telegram delivery, and durable clarification transport. It may apply its own deterministic categorization from reliable transaction metadata and PC-confirmed mappings. These cloud-generated assignments are provisional and explicitly require local AI review; the cloud cache never becomes authoritative for the ledger or final financial classifications.

The local worker fetches cloud work, validates it against canonical local data, applies it idempotently, and acknowledges completion. The PC initiates authenticated outbound connections where practical. Do not expose SQLite, Django administration, or an unrestricted PC API directly to the public internet.

PC connectivity and AI execution readiness are separate states. The PC can be online and synchronizing while AI inference is paused or unavailable. The worker must always be able to fetch/acknowledge events, apply deterministic rules, process manual user commands, update the ledger, and publish status without loading a model or competing for GPU resources.

### Hosted Django while the PC is offline

The hosted Django application cannot directly read or write the authoritative SQLite file. If offline access is offered, it may use a limited, last-synchronized read projection and a durable command queue:
- Display the last synchronization time and mark stale data clearly.
- Queue user edits as commands referencing stable operation IDs and the version last viewed; do not present them as committed ledger changes.
- On PC reconnect, validate permissions, operation version, and domain invariants before applying each command.
- Reject or request user resolution for conflicting/stale commands; preserve the original request and outcome.
- Keep the cloud projection minimal and derived. It is a cache, not an independently editable ledger or authority for categories and balances.
- If this behavior is not implemented, make the hosted Django interface explicitly unavailable or read-only while the PC is offline rather than implying that edits have been saved.

## Cloud collector and clarification service

The lightweight cloud service should:
- Receive Monobank webhooks and other externally delivered events.
- Persist raw events and pending work before acknowledging delivery.
- Expose authenticated APIs for laptop workers and Telegram components.
- Deliver Bot API prompts, clarification questions, reminders, and status notifications.
- Optionally host the lightweight Telegram Bot API webhook alongside Django.
- Persist pending clarification requests and answers while the PC is offline.
- Synchronize them with the PC on reconnect using stable IDs, idempotency, expiry/retry policies, and explicit delivery/acknowledgement states.

The cloud queue is transport/workflow state only. The PC remains canonical and validates/applies answers. Keep the hosted service stateless where practical, but do not sacrifice durable queue behavior. Budget-limit changes and transaction-category button selections use the same durable command queue and acknowledgement lifecycle as other edits. The bot distinguishes queued, applied, rejected, and needs-review states; queued edits are never represented as committed.

The same boundary applies to manual changes submitted through hosted Django or Telegram inline keyboards: cloud storage may retain a pending, versioned command and its delivery status, but only the PC-side domain service commits it to the authoritative ledger/budget store. Telegram callback payloads contain opaque action IDs; command details remain server-side. Every command records actor, command ID, target ID, expected record version, values, and timestamp. The PC validates authorization, scope, category, currency, period, and version before applying it. Duplicate callbacks are idempotent; stale keyboards are rejected and refreshed rather than overwriting newer state. The cloud must not independently calculate or finalize balances, categories, refunds, or financial reports.

If the chosen free host sleeps or cannot guarantee webhook delivery/background execution, verify Telegram webhook retry behavior and use a reliable persisted queue or a suitable always-on service. Do not rely on an unverified sleeping web host as the only durable event receiver.

## Laptop worker and resource-aware AI scheduling

Expose a small, explicit PC worker status to the cloud and bot. Do not collapse PC connectivity into AI availability. At minimum publish:
- **Disconnected** — no recent authenticated worker heartbeat; cloud queues all commands and source events.
- **Online / sync only** — worker is connected but AI is paused, disabled, or not permitted by current resource policy; deterministic work and manual commands continue.
- **Online / AI available** — worker may claim eligible inference jobs.
- **Busy / deferred** — GPU/CPU/RAM thresholds, an active game, user pause, or another resource guard prevents inference; jobs remain queued.
- **Degraded / error** — worker or a processing dependency failed; preserve queued work and expose a concise reason/retry state.

The worker should send heartbeats with a state timestamp, capability flags, queue cursors, and a non-sensitive deferral reason. The cloud must treat stale heartbeats as disconnected. The bot must show a human-readable status such as **PC offline**, **PC online · AI paused**, or **PC online · AI ready**, with last-seen/sync time.

AI inference is opt-in per job and gated by local policy. Do not start an LLM merely because the PC booted or a job arrived. Support explicit user pause/resume and configurable resource thresholds; detect GPU load and optionally foreground/game activity. If the policy says defer, keep the job queued without blocking synchronization, deterministic categorization, manual categorization, or other non-AI work. Do not require the cloud to know detailed GPU telemetry; publish only readiness and a coarse deferral reason. On readiness change, resume eligible jobs safely and idempotently.

The bot's **Categorize manually** path is always available when inference is deferred or the PC is disconnected. A user can categorize an entire purchase or allocate part of it across categories; the cloud queues the versioned command, and the PC applies it on reconnect. A partial allocation remains partial and the unallocated amount stays unclassified.

When available, the laptop should:
1. Fetch pending operations and source records.
2. Synchronize supported Silpo receipts.
3. Run image preprocessing and Ukrainian OCR.
4. Parse and validate receipt structure and line items.
5. Apply deterministic categorization and matching rules.
6. For a cloud-generated provisional category, run the required local-AI double-check before marking it verified; for locally initiated classification, invoke local AI when deterministic rules and evidence are insufficient.
7. Reconcile purchases, receipts, transfers, and full/partial refunds.
8. Send only necessary clarification prompts through the bot.
9. Persist results, decisions, confidence, and processing logs.
10. Resume safely after interruption.

The worker must tolerate long offline periods, duplicate deliveries, retries, and interrupted processing.

The local worker is the only component that performs authoritative local writes when the PC database is offline from other services. Django and Telegram adapters call domain services through authenticated local interfaces or submit commands through the synchronization service; they must not each implement separate accounting logic.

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

Store receipt images and other binary evidence in a managed evidence store with stable IDs, hashes, access controls, and retention metadata. The PC's evidence store is authoritative alongside the database. If a Telegram photo arrives while the PC is offline, stage it in encrypted temporary cloud object storage, queue its opaque object reference and checksum, and transfer it to the PC before acknowledging full ingestion. Delete cloud staging copies after successful transfer/verification or their defined expiry. Do not put receipt images in Git or GitHub backups as ordinary repository files.

Define measurable migration triggers for PostgreSQL or another server database:
- Sustained write contention.
- Multiple independent writers that cannot be serialized safely.
- Remote/network database access requirements.
- Unacceptable lock/retry rates.
- Database size, availability, or operational needs that exceed SQLite's practical limits.

Keep migration feasible through repository-owned export/migration paths and automated integrity checks.

## Synchronization protocol

The protocol between cloud services and the PC must define:
- Stable identifiers for source events, clarification requests, answers, manual-change commands, evidence objects, and acknowledgements.
- Idempotency behavior for duplicate deliveries and retries.
- Authentication and authorization for every client.
- Durable pending states and explicit acknowledgement. Acknowledge an event only after its payload or staged evidence reference is durably stored.
- Expiry, retry, and dead-letter/error handling.
- Conflict detection when a record changes while a clarification is outstanding.
- Versioning for API payloads and schema evolution.
- Recovery and resynchronization after long offline periods.
- Separate worker connectivity and AI-readiness heartbeats, including stale-state detection and coarse deferral reasons.
- Acknowledgement and replay semantics for manual whole-transaction and partial-allocation commands while AI jobs remain deferred.
- Pagination/cursors, tombstones, payload size limits, retention, and compatibility rules for schema/API versions.
- Conflict outcomes and user-visible status for queued edits; no silent last-write-wins for financial records.

A clarification answer must not be applied to a different or already-invalidated operation. Preserve enough context/version information to detect stale answers and ask again when necessary.

## Budget summaries and projections

Budget totals are queries over the canonical PC ledger and category allocations; they are not maintained by incrementing/decrementing a separate counter for every incoming bank event. Deterministic categorization and ledger commits update the local summary immediately. The cloud may serve a last-synchronized projection for Telegram requests, but it must expose its last-sync time and pending/unclassified events; it cannot independently finalize category assignments or claim current remaining budgets while the PC is offline.

Budget persistence, currency conversion, sliding-average snapshots, and summary semantics are specified in [Budgets, category limits, and household summaries](budgets-and-category-limits.md).

## Deployment and operations

- Django and the lightweight Telegram webhook may share a host only if measured limits and operational behavior support it.
- OCR and LLM inference run on the laptop, not the free web host.
- The local worker runs opportunistically when the laptop is powered on. Synchronization and deterministic/manual processing can run while AI is paused; inference runs only when the local resource policy explicitly permits it.
- External webhook receivers persist events before returning success.
- Secrets are injected through deployment configuration, not source control.
- Services expose health, queue age, retry, and failure status without leaking financial details.
- Hosting provider, exact queue technology, sync transport, and deployment topology remain open decisions pending verification and benchmarks.

## Evidence storage and synchronization

The database and evidence files form one recoverable dataset. Store evidence outside the SQLite database where practical, but link it by immutable ID and content hash. Define upload limits, supported formats, malware/content validation, encryption in transit and at rest, retention, and deletion behavior. A database restore without its referenced evidence is an incomplete restore. Cloud staging must be temporary and must not become the only copy of a receipt.

## Data flow

`External source → cloud durable event intake → authenticated sync → PC worker → finance-core validation/reconciliation → authoritative local database`

For clarification:

`PC worker → hosted pending clarification → Telegram Bot API → user answer → hosted durable answer queue → PC sync → canonical validation/application → acknowledgement`

For receipts:

`Telegram reply or direct upload → evidence storage → OCR/parsing → candidate match → finance-core reconciliation → enrich existing purchase or create eligible cash expense`

## Cloud cache and provisional categorization

The cloud database is a synchronized cache of the PC-owned financial database, not merely an event inbox and not an independent authority. It may hold a queryable replica/projection of operations, accounts, categories, allocations, mappings, and relevant version metadata so the bot can answer quickly and process safe metadata-only rules while the PC is offline. The PC remains the sole authority for accepting financial state and for publishing canonical corrections.

The cloud may apply deterministic categorization when transaction metadata is sufficient (for example, an exact previously confirmed merchant/description mapping). This is a provisional cache-side result: every category or item allocation produced by cloud-side automation must carry `local_ai_review_required=true` until the PC's local AI has double-checked it. This requirement applies even when the cloud assignment came from an exact deterministic metadata mapping; it is not merely a fallback for ambiguous cases. The bot and reports must distinguish provisional/pending-local-review assignments from PC-verified assignments; do not silently present them as fully verified.

On synchronization, the PC re-checks every provisional assignment against its canonical taxonomy, rules, and available evidence, and schedules the required local-AI double-check for each cloud-generated assignment, even when the cloud's deterministic result appears certain. Local deterministic checks may detect invalid IDs, stale rules, or contradictions and may reject/override an assignment, but they do not silently clear the AI-review requirement. The local AI result is a suggestion subject to schema/domain validation; the PC-side finance service decides what becomes canonical. If AI is deferred by resource policy, the assignment remains provisional with `local_ai_review_required=true`; synchronization, deterministic safety checks, and manual corrections continue.

The PC sends canonical transaction changes, user corrections, confirmed/rejected classifications, and approved reusable mapping/rule changes back to the cloud. The cloud updates its cache from these authoritative updates and may use confirmed mappings for future deterministic provisional classifications. It must not promote its own provisional result into a confirmed mapping or overwrite a newer PC version. Synchronization uses stable IDs, record versions, origin/version metadata, idempotency, and explicit acknowledgements; conflicts are retained for resolution, never settled by silent last-write-wins.

A minimal classification record/state must include the assigned category/allocation, decision origin (cloud deterministic, PC deterministic, local AI, or user), rule/model version where applicable, confidence/evidence references where applicable, `local_ai_review_required`, AI review state, and canonical record version. Suggested review states include `pending_local_ai_review`, `ai_verified`, `corrected`, and `rejected`. Store this at the allocation level when a purchase is split across categories; an operation-level flag alone cannot represent mixed verification states.

Cloud deterministic processing must use the same versioned contracts and compatible canonical category IDs/rule snapshots as the PC. If its cache or rule version is stale, it must abstain and leave the amount unclassified/pending rather than guess. Cloud cache freshness, provisional classification totals, and pending local-AI-review counts must be visible in bot status and summaries.

