# Implementation iterations and acceptance gates

## Goal and delivery strategy

Deliver a useful working system in small end-to-end increments. The first visible result is a Telegram bot notification in the shared household group when a new transaction appears on the owner's Monobank card. Then add user replies, receipt photos, OCR/receipt decoding, categories and local categorization, and a simple local database with convenient manual access.

Do not begin by implementing every target repository or the full accounting platform. Each iteration must produce a demonstrable outcome, have automated tests, and preserve a migration path to the final architecture.

## Delivery principles

- **Notifications first:** prove Monobank event intake and Telegram delivery before building classification or reporting.
- **Durable intake from day one:** a webhook event or Telegram update is not accepted until it is persisted in a cloud inbox/outbox with a stable ID.
- **Separate transport storage from the financial database:** the early cloud inbox is only a delivery/retry buffer. The local financial SQLite database is introduced later and remains authoritative.
- **Text and photos are evidence/commands, not automatic financial truth:** preserve sender and reply relationships; do not invent ledger entries from ambiguous messages.
- **OCR before LLM:** use OCR and deterministic parsing for receipt facts; use a model only for ambiguous interpretation.
- **Categories are user-owned:** seed a single taxonomy and never allow the model to create category names or IDs.
- **Local-first processing:** OCR and LLM work run on the PC. Cloud components stage and queue work while the PC is offline.
- **No duplicate economic effects:** bank updates, messages, receipt photos, digital receipts, and refunds must be linked/idempotent.
- **Keep scope narrow:** do not add Silpo, Django reporting, multi-account imports, full refund automation, or a second Telegram client until the earlier gates pass.

## Iteration 0 — Verify the Monobank and Telegram path

**Outcome:** verified integration plan and a testable minimal deployment design.

Tasks:
1. Verify current Monobank API/webhook capabilities, event payloads, authentication/signature mechanism, delivery retries, supported account/card scope, pending/posted semantics, and any polling/statement fallback. The current personal API schema exposes statement item ID, description, MCC/original MCC, amount/operation amount, currency, hold state, timestamp, comment, receipt/invoice IDs, and optional counterparty identifiers; it does not document a general merchant ID or product basket. The statement endpoint is limited to 31 days plus one hour and one request per 60 seconds. Webhook delivery expects HTTP 200 within five seconds, retries after 60 and 600 seconds, then disables the webhook after another failure. Treat webhook payloads as untrusted until statement reconciliation.
2. Confirm how to register and validate the webhook for the owner's intended card/account without exposing credentials.
3. Create the Telegram Bot API bot, configure the numeric Telegram ID allowlist for both household members, and prove outbound delivery to the shared group. Record the group permissions and bot privacy-mode requirements.
4. Verify the intended cloud host's quota semantics, persistence, sleep behavior, public webhook support, background execution, and logs. Do not assume a free host can receive events reliably while asleep.
5. Define minimal event fields, notification template, idempotency key, and secret storage.
6. Create de-identified or synthetic provider fixtures; never commit real account data or tokens.

Acceptance:
- A real test event can be received through the intended supported Monobank mechanism, or the exact blocker and supported alternative are documented.
- The bot can post a test message to the shared household group.
- Hosting can durably retain an event before acknowledging it, or a reliable external delivery/retry arrangement is selected.
- No secret or real financial payload is committed.

## Iteration 1 — Monobank transaction notifications in Telegram

**Outcome:** both household members can see a Telegram notification in their shared group for each supported new card transaction.

Scope:
- Implement a small cloud intake service in `integrations` (or a clearly isolated module until it merits its own repository).
- Validate and persist the raw Monobank event before acknowledging delivery.
- Normalize supported event fields into a versioned `TransactionEvent`.
- Implement a durable outbox for Telegram notifications and retry failed sends.
- Implement `telegram-bot` outbound notification templates.
- Deduplicate repeated provider deliveries and repeated notification jobs.
- Preserve provider event ID, account/card alias, amount/currency, description/merchant, transaction time, status, and correlation ID where available.
- Distinguish pending and posted updates. If the provider sends both, update/relate the notification rather than presenting two independent purchases.
- Provide concise failure/health signals without logging full sensitive payloads.

Acceptance:
- A real supported Monobank card event produces one notification.
- Replaying the same event does not produce a duplicate notification.
- A simulated delivery failure is retried without losing the event.
- Pending-to-posted updates are represented correctly when the provider exposes them.
- The service can restart with queued events intact.
- Either household member can identify the transaction and reply to its notification.

Out of scope: financial categorization, OCR, local ledger, Django, Silpo, and LLM.

## Iteration 2 — Receive and associate text replies

**Outcome:** the bot accepts text from authorized household users and reliably associates a reply with the intended transaction.

Tasks:
1. Receive Bot API updates durably and preserve numeric sender ID, chat ID, message ID, reply-to message ID, text, caption, and timestamps.
2. Restrict actions to the configured numeric Telegram allowlist; attribute every message to its sender.
3. Resolve replies to the original transaction notification using stable notification/event IDs, not message text.
4. Support simple explicit responses: explanation/category hint, correction note, cash expense/income note, and a request to mark a transaction as transfer where permitted.
5. Acknowledge receipt and show whether the message is queued, processed, or needs clarification.
6. Keep unrecognized text in an inbox for manual review; do not silently discard it or invent a transaction.
7. Handle `edited_message` updates as revisions of the original reply: persist the latest content/version and re-run the affected decision without duplicating effects. Ignore stale or duplicate revisions idempotently.
8. Verify deletion-event visibility in the actual group using the owner Telethon client. Implement delete-to-retract only if reliable; Bot API alone does not expose a general group-message deletion update. Otherwise document edit-to-withdraw as the supported path.

Acceptance:
- Either authorized household member can reply to the bot's transaction notification in the shared group.
- The reply is stored against the notification's chat/message identifiers and later linked to the canonical operation, including when the PC was offline.
- Editing the original reply replaces its prior content and triggers idempotent reprocessing; no duplicate operation or financial effect is created.
- Editing the reply to explicitly withdraw its content is supported. Deletion-based retraction is optional and implemented only after reliable group deletion events are proven observable through Telethon.
- Unauthorized senders are rejected without exposing financial information.
- Duplicate or delayed updates do not create duplicate work or roll back a newer revision.
- Free-text explanations are preserved as user evidence.
- Ambiguous text remains pending and receives a concise follow-up question.
- The PC may be offline without losing the reply.

## Iteration 3 — Photo intake, receipt evidence, OCR, and receipt decoding

**Outcome:** a user can reply to a transaction with a receipt photo; the system preserves it and produces a validated extraction candidate.

### Photo and evidence intake

- Download supported Telegram photo/document formats through the Bot API.
- Associate media with the replied-to notification/operation when unambiguous.
- Store immutable evidence ID, content hash, MIME type, size, sender, source message, and received time.
- Apply file size/type limits and validate content; treat image text, QR codes, barcodes, and embedded links as untrusted.
- If the PC is offline, stage the file in encrypted temporary cloud storage with a durable reference and expiry. Transfer and verify it on PC reconnect; remove the staging copy after successful verification or expiry.
- Deduplicate identical uploads without preventing a reviewed user from linking one evidence item to another operation.

### Basic OCR and parser

- Build a local OCR adapter and run it on the PC.
- Start with compact CPU-friendly OCR candidates; benchmark Ukrainian receipt quality and total memory use rather than selecting by model size alone.
- Extract merchant, date/time, currency, grand total, taxes, discounts, quantities, item names, unit prices, and line totals where present.
- Add deterministic parsing and arithmetic checks before considering an LLM.
- Store original image, OCR text, parser version, extraction candidate, field confidence, and validation issues as evidence.
- Do not create or finalize a financial operation from OCR alone.

### Receipt decryption/decoding

- Identify the exact receipt source and format first. Determine whether this means a provider's encrypted digital receipt payload, a protected file, or a QR-linked fiscal receipt.
- Implement a provider-specific decoder only when format, cryptographic scheme, key ownership, authorization, and terms are known.
- Keep decryption keys outside source control and logs. Validate decoded content as untrusted input and preserve source provenance.
- Use the same normalized receipt extraction contract for decoded digital receipts and OCR results.
- If no supported decryption method exists, keep the image/QR/OCR path working and document the unsupported format rather than guessing or bypassing protection.

Acceptance:
- Authorized photo reply is durably stored and linked to the correct notification.
- Duplicate upload is recognized by hash.
- OCR returns a structured candidate with field-level confidence and arithmetic warnings.
- Poor or partial images remain reviewable; no fabricated fields are filled in.
- A supported digital receipt can be decoded using a documented authorized method, or the exact format limitation is recorded.
- Evidence and queued work survive restart.

## Iteration 4 — First local financial database and convenient manual access

**Outcome:** a user can inspect, add, correct, and void basic operations in a local authoritative database.

This iteration intentionally introduces the first financial database after the cloud event/message inbox has already proven durable delivery. The cloud inbox is not reused as the financial ledger.

Tasks:
1. Create `finance-core` with a small canonical schema: household members, accounts, operations, categories, source events, evidence references, operation versions, and audit history.
2. Use SQLite on the PC, SQLAlchemy 2.x, and Alembic migrations. Enable foreign keys, unique constraints, idempotency, short transactions, and WAL where appropriate.
3. Define exact money representation, explicit currency, timestamps/timezone, operation types, pending/posted status, and source provenance.
4. Implement domain services for create, correct, void, list/search, and attach evidence. All writes pass through these services.
5. Provide convenient local manual access through a minimal local-only Django interface. It may use read-only projections for listing/search, but every create/edit/void action must call finance-core services; do not create a second writable Django ORM model. Bind it to localhost and do not expose it publicly. This establishes the `django-web` repository early; hosted deployment, reports, and advanced administration remain in Iteration 7.
6. Import the previously collected Monobank events and text/photo evidence through an idempotent adapter. Preserve raw source data separately from financial interpretations.
7. Provide a basic export and consistent backup/restore command before routine use.

Initial scope:
- One Monobank card/account and one household cash account if needed for manual entries.
- Income and expense records plus transfer representation.
- Basic categories and member attribution.
- No advanced item-level accounting, multi-currency conversion engine, cloud Django projection, or automated refund matching yet.

Acceptance:
- The local database can be created from scratch and migrated reproducibly.
- Replaying all earlier events/messages does not duplicate records.
- User can add, edit, search, inspect, and void an operation through the local interface.
- Every change records actor, time, prior/new values, and reason where applicable.
- Database integrity checks pass; backup can be restored on a clean test copy.
- No application other than `finance-core` writes financial tables directly.

## Iteration 5 — Canonical categories and local categorizer

**Outcome:** transactions receive safe category suggestions using the owner's taxonomy; cloud-generated deterministic assignments are always double-checked by local AI before PC verification, while locally initiated categorization uses deterministic rules first and local LLM fallback.

Tasks:
1. Define category CRUD and lifecycle: create, rename, reorder, optional hierarchy, archive/disable, merge, and historical preservation.
2. Seed the initial categories through an explicit user-reviewed import. Categories are stored in the local database and have stable IDs.
3. Add deterministic rules for exact merchant aliases, known descriptions/MCC hints, known household transfers, and explicit user corrections. Treat merchant/MCC as transaction-level evidence only; a general retailer such as Silpo cannot classify the individual products in a mixed basket without receipt/item evidence.
4. Add rule provenance, scope, precedence, confidence, conflict detection, and optional expiry/review.
5. Benchmark a small local model on the actual PC under the 4 GB RAM constraint. Measure peak total RAM, CPU, latency, Ukrainian text quality, structured output, and classification accuracy.
6. Add a `Categorizer` adapter that receives only the necessary transaction context and canonical category IDs.
7. Validate model output against a strict schema and domain rules. Model output is a suggestion; it cannot create categories, change amount/currency/account, execute tools, or finalize a record.
8. Ask the user only when deterministic rules and model confidence are insufficient or conflicting.
9. Turn a correction into a reusable rule only when its scope is clear; keep the rule editable and auditable.
10. Ensure a confirmed category assignment immediately changes the derived category-spend aggregate; leave ambiguous operations visibly unclassified rather than guessing.

Acceptance:
- Every finalized income/expense references an existing active category or explicit system category.
- Deterministic rules run without loading the LLM.
- LLM suggestions use only configured category IDs and are schema validated.
- Low-confidence, conflicting, or invalid suggestions request clarification.
- User corrections override automated suggestions.
- Repeated representative tests meet a documented accuracy/latency/RAM baseline; otherwise keep the LLM disabled and use rules plus questions.
- A deterministic category mapping updates the correct category aggregate without invoking the LLM.

## Iteration 6 — Complete the local-first processing loop

**Outcome:** the PC worker synchronizes events, replies, photos, OCR results, categories, and user answers without losing or duplicating work.

Tasks:
- Implement authenticated PC-initiated synchronization with cursors, stable IDs, versioned contracts, acknowledgements, retries, and dead-letter handling.
- Add local job orchestration and safe restart/replay.
- Publish independent PC connectivity and AI-readiness states to the cloud: disconnected, online/sync-only, online/AI-ready, busy/deferred, and degraded/error.
- Add explicit AI pause/resume and resource-aware inference scheduling. GPU load, game/foreground activity, and configurable CPU/RAM/GPU thresholds can defer inference without blocking sync, deterministic rules, or manual commands.
- Keep deferred AI jobs queued and resume them idempotently when the worker reports AI-ready.
- Transfer staged evidence to the PC evidence store and verify hashes before cloud cleanup.
- Send clarification questions through the Bot API and persist answers while the PC is offline.
- Support manual whole-transaction and partial item/amount allocations from Telegram buttons while the PC is offline or AI is deferred; preserve unallocated remainder as unclassified.
- Apply answers only to the referenced operation/version; detect stale answers and request a new answer if needed.
- Add operational health, queue age, retry counts, and backup freshness.
- Keep cloud data limited to transport state and a minimal read projection if required.

Acceptance:
- PC can be offline and later resume without loss or duplicate financial effects.
- Every queued event/command has a visible terminal or pending state.
- The bot distinguishes PC offline, PC online with AI paused/deferred, and PC online with AI ready.
- AI jobs are not started while resource policy blocks inference; synchronization and manual categorization remain functional.
- A manual partial allocation can be queued and later applied without assigning its remainder or duplicating financial effects.
- Stale/conflicting commands are rejected or sent for user resolution, never silently last-write-wins.
- Evidence is verified before cloud staging copies are removed.
- Restore and replay do not reapply completed effects.

## Iteration 7 — Full Django management and reporting

**Outcome:** the owner has a convenient management interface without creating a second financial authority.

Tasks:
- Expand local Django UI/admin for categories, mappings, transactions, accounts, evidence, audit, and reconciliation.
- Add search/filter, manual create/edit/void, duplicate review, and category/rule management.
- Add monthly/annual category, item, merchant, recipient, cash/card, income/expense, and net-spending reports.
- Add currency-aware /sum UAH|USD|EUR and /summary UAH|USD|EUR Telegram requests, with original-currency breakdowns and explicit conversion provenance.
- Add the monthly category-budget table, current-month limit editing, remaining-budget calculations, and persisted sliding-average snapshots using the previous three completed months by default.
- Keep unclassified spend separate from categorized budget consumption; mark cloud projections stale while the PC is offline.
- Add pie/donut charts, trends, and drill-down to underlying records.
- Add household/member attribution and account balances.
- If hosted access is required, implement a visibly stale read projection and queued versioned commands; show edits as pending until PC acknowledgement.

Acceptance:
- Every displayed total is reproducible from canonical ledger entries.
- /sum UAH, /sum USD, and /sum EUR never add unlike currencies without a documented conversion.
- Category summaries show net spend, limit, remaining amount, sliding average/window, and unclassified spend separately.
- Both household members can view summaries and update authorized current-month limits through Telegram; Django exposes the same records.
- Editing an operation, allocation, category, refund, or exchange-rate record recomputes affected aggregates idempotently.
- Hosted stale data is visibly marked with its last sync time.
- A queued edit is never displayed as committed before PC acknowledgement.
- Conflicts and rejected edits are visible and recoverable.

## Iteration 8 — Accounting completeness and additional providers

**Outcome:** the tracker handles the household's broader financial cases and additional sources.

Scope, ordered by evidence and value:
- Pending-to-posted reconciliation, reversals, declines, chargebacks, and provider balance/statement reconciliation.
- Internal household transfers and bank-to-cash withdrawals/deposits without expense inflation.
- Cash opening balances and physical cash reconciliation.
- Full and partial refunds linked to original item/category allocations.
- Silpo digital receipts through the verified supported adapter; enrich existing purchases instead of duplicating them.
- Multiple accounts/cards, member attribution, split purchases, and multi-currency reporting.
- Telethon owner-account automation only for workflows unavailable through Bot API and only within authorized Telegram usage.

Acceptance:
- No duplicate economic effects across source updates, receipts, and refunds.
- Transfers are excluded from household income/expense totals.
- Refunds reverse original allocations.
- Provider adapters can be replaced without changing the canonical ledger.

## Iteration 9 — Production hardening

**Outcome:** reliable routine operation and recoverability.

Tasks:
- Verify host quota, persistence, sleep behavior, webhook reliability, and background limits with measured evidence.
- Encrypt PC storage/evidence and all off-device backups; keep recovery keys independently.
- Back up consistent database snapshots plus evidence manifests to Google Drive and private GitHub.
- Test full restore, key recovery, migration recovery, and queue resume on a clean environment.
- Add retention/deletion policies, credential revocation, least-privilege access, redacted logs, monitoring, and failure notifications.
- Measure SQLite contention and migrate to PostgreSQL only when documented thresholds justify it.
- Pin compatible component versions in `Platform`; run cross-repository contract and integration tests.

Acceptance:
- Restore of database and evidence succeeds on a clean machine.
- Key recovery is proven independently of backup destinations.
- A component restart or prolonged PC outage does not lose accepted events or create duplicate ledger effects.
- No secret, real receipt, or plaintext financial export exists in source control.
- Operational alerts expose failures without exposing sensitive financial details.

## Applied AI engineering track

Apply the learning and technology guidance in [AI engineering stack and practices](ai-engineering-stack-and-practices.md) alongside these iterations. In particular:

- Iterations 0–2 practice production API integration, typed contracts, authorization, event delivery, idempotency, and failure handling.
- Iteration 3 adds OCR/document processing and a reproducible extraction benchmark.
- Iteration 4 adds production Python persistence, migrations, domain services, and tests.
- Iteration 5 adds structured LLM output, deterministic-vs-model evaluation, local inference benchmarking, and LLM observability.
- Iteration 6 introduces LangGraph only for a genuinely stateful receipt/clarification workflow with checkpointing and human resume.
- Later iterations can add MCP, RAG, and C++ inference work only when their adoption gates are met.

This learning track must not delay the first usable Monobank-to-Telegram result.

## Cross-iteration definition of done

Every iteration must include:
- A user-visible demonstration of its stated outcome.
- Unit tests for business behavior and failure cases.
- Contract/schema tests for changed boundaries.
- Idempotency/retry/restart tests wherever durable work is involved.
- Safe configuration and secret handling.
- A short technical README/update to the owning specification.
- A clear list of known limitations and the next dependency.

Do not start a later iteration merely because its code is easy to prototype. The current iteration's acceptance gate must pass first, except for explicitly isolated experiments that cannot affect production data.

## Immediate next work

Start with Iteration 0. Verify Monobank event capabilities, Telegram bot delivery, and hosting persistence. Then implement only Iteration 1: one supported Monobank card event reliably becomes one Telegram notification. Keep the initial event inbox minimal and durable; defer the financial ledger, OCR, LLM, and Django until their iterations.

Iteration 5 — extend acceptance criteria:
- Cloud deterministic categorization may use only current cached metadata, canonical category IDs, and PC-confirmed mappings; every cloud-generated assignment sets `local_ai_review_required=true`, including exact deterministic metadata matches.
- PC synchronization validates provisional assignments with local rules and requires local AI to double-check each one; resource deferral leaves `local_ai_review_required=true` and the assignment provisional.
- PC corrections and verified decisions update the cloud cache idempotently; cloud provisional outputs never become confirmed reusable rules by themselves.
- Split purchases track local-AI-review state per allocation, and reports distinguish provisional from PC-verified category totals.

