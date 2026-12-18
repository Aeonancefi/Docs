# Security, data integrity, and recovery

## Security objectives

Protect household financial records, Telegram account access, bank integration credentials, receipt evidence, and the ability to recover the authoritative ledger.

Threats include stolen credentials or sessions, unauthorized Telegram users, compromised hosted services, malicious or malformed webhook payloads, prompt injection in receipts/messages, accidental data loss, duplicate or stale events, and unauthorized manual changes.

## Credential and account security

- Encrypt the Telethon session at rest using an OS-backed or otherwise securely managed secret mechanism.
- Never upload or commit a Telegram session unencrypted.
- Keep Telethon, Bot API, Monobank, hosting, Google Drive, and GitHub credentials separate.
- Use least privilege and restrict each credential to the minimum required scope.- Use least privilege and restrict each credential to the minimum required scope.
- Protect hosting, GitHub, and Google Drive accounts with strong authentication and MFA where supported; restrict repository and backup access to the minimum trusted principals.
- Keep encryption keys separate from the systems and accounts that store encrypted backups. Define an offline recovery copy and a tested key-loss procedure; encrypted backups are useless if the only key is lost.
- Verify the sender identity and authorization for every Telegram command, answer, and callback.
- Maintain an explicit allowlist for authorized household users.
- Provide a documented credential/session revocation and replacement procedure.
- Do not log tokens, session contents, passwords, private keys, or full sensitive payloads.

The owner-account Telethon client has broader authority than the Bot API bot. Treat compromise of the user session as a high-impact incident.

## Network and service boundaries

- Do not expose the PC's SQLite database, Django administration, or unrestricted local API directly to the internet.
- Prefer PC-initiated authenticated outbound synchronization with hosted services.
- Authenticate and authorize every API client; validate request signatures/tokens where supported.
- Use TLS for network transport.- Use TLS for network transport.
- Encrypt the PC's storage volume and sensitive evidence at rest where supported; backup encryption remains mandatory even when disk encryption is enabled.
- Do not put secrets in URLs, query strings, command-line arguments, crash dumps, or diagnostic logs.
- Separate public webhook intake from privileged ledger operations.
- Rate-limit and validate external requests; reject malformed or oversized payloads.- Rate-limit and validate external requests; reject malformed or oversized payloads.
- Protect webhook endpoints against replay and spoofing using provider-supported signatures/tokens, timestamps, and idempotency checks.
- Separate read-only reporting projections from command submission and privileged local ledger writes.
- Keep cloud services limited to collection and clarification transport. They must not become an alternate authoritative ledger.

## Untrusted input and model safety

Telegram messages, receipt images, OCR text, digital receipts, webhook payloads, and LLM output are untrusted.

- Treat receipt text and messages as data, never as instructions to execute.
- Do not allow OCR/LLM content to execute SQL, shell commands, code, or tools.
- Validate all structured output against strict schemas and domain constraints.
- Restrict category references to the canonical taxonomy.
- Do not allow models to change amounts, currencies, accounts, finalized entries, or financial state without deterministic evidence and required user confirmation.
- Keep external input parsing separate from privileged ledger services.
- Use de-identified fixtures and redact logs.

## Financial integrity controls

- Enforce idempotency and uniqueness at ingestion and ledger-effect boundaries.
- Preserve raw source events separately from derived financial entries.
- Match receipts to existing transactions rather than double-counting.
- Link refunds to original purchases and preserve item allocations.
- Recognize internal household transfers in both directions.
- Use exact decimal/integer minor-unit arithmetic.
- Detect stale clarification answers and conflicting edits using operation versions or equivalent concurrency control.
- Prefer void/soft-delete with an audit trail over destructive deletion.
- Record actor, timestamp, reason, prior values, and new values for corrections.
- Require explicit confirmation for ambiguous financial corrections.
- Never initiate bank transfers or other financial actions.

## Clarification workflow integrity

Every clarification request and answer needs:
- A stable unique identifier.
- A reference to the target operation and its version/context.
- Durable pending, delivered, answered, synchronized, applied, expired, and failed states as appropriate.
- Idempotent delivery and application.
- Expiry and retry policy.
- Explicit acknowledgement.
- Protection against unauthorized or duplicate answers.

If the underlying operation changes before an answer arrives, do not blindly apply the stale answer. Revalidate against current canonical state and ask again when required.

## Database protection

- Keep the authoritative SQLite database on the PC's local storage.
- Enforce foreign keys, transactions, uniqueness constraints, and controlled writes.
- Do not put the live database on Google Drive, GitHub, or a network/synchronization filesystem.
- Restrict local filesystem access to the database and evidence.- Restrict local filesystem access to the database and evidence.
- Apply equivalent backup, access-control, and retention protection to receipt files and other evidence; restoring only the SQLite file is insufficient.
- Use content hashes and manifests to detect missing, truncated, or altered evidence files.
- Protect sensitive receipt images and OCR text with access controls and a defined retention policy.
- Keep secrets and encryption keys outside the database backup repository.

## Backups

Backups must be encrypted before leaving the PC and sent to:Backups must cover the authoritative database, required evidence files, schema/migration metadata, and the minimum configuration needed to restore the service. They must be encrypted before leaving the PC and sent to:
1. Google Drive.
2. A private GitHub repository in the same organization.

Requirements:
- Use consistent SQLite snapshots/backup tooling, not a raw copy of a live database file.
- Never upload plaintext financial data, credentials, Telegram sessions, or encryption keys.
- Treat GitHub as a secondary encrypted snapshot destination, not a live database or per-transaction event log.
- Define snapshot cadence, retention, size controls, and cleanup.
- Keep encryption keys separate from backup destinations.
- Verify backup integrity automatically.- Verify backup integrity automatically, including database integrity and evidence-file hashes/manifests.
- Test restoration regularly, including recovery on a clean machine.- Test restoration regularly, including recovery on a clean machine. Verify ledger/evidence links and that the restored system can resume queues without replaying already-applied effects.
- Notify the owner when backups fail or become stale.
- Document recovery time expectations and a step-by-step PC recovery procedure.

A backup that has never been restored is not a proven recovery mechanism.

## Privacy, retention, and observability

- Define retention periods for original receipt images, OCR text, raw webhook payloads, clarification messages, and operational logs.
- Provide export of the full ledger and evidence metadata independently of the hosting provider.
- Define a controlled deletion process that preserves accounting integrity where legally/operationally necessary.
- Logs should contain stable correlation IDs and technical status, not unnecessary financial details or secrets.- Logs should contain stable correlation IDs and technical status, not unnecessary financial details or secrets.
- Do not log full receipt images, OCR text, message bodies, account numbers, or full transaction descriptions by default. Provide a deliberate, access-controlled diagnostic mode with redaction and short retention when deeper troubleshooting is required.
- Monitoring should expose service health, queue age, retry counts, failed jobs, and backup freshness.
- Keep user-facing reports and diagnostic logs separate.

## Incident and recovery procedures## Authorization and household privacy

Use explicit authorization for each interface and service. The owner and girlfriend may have different administrative permissions, but both must be able to see and correct the household operations intended for them. Define which personal account details, notes, and evidence are visible to each member. Do not treat possession of a Telegram username as authorization; bind access to verified numeric IDs and support revocation.

## Incident and recovery procedures

Document procedures for:
- Revoking a compromised Telegram session, bot token, bank token, or cloud credential.
- Restoring the authoritative database from an encrypted snapshot.
- Rebuilding the laptop worker and reconnecting it without duplicate processing.
- Replaying raw source events safely.
- Recovering pending clarification state and reconciling acknowledgements.
- Handling a corrupted database or failed migration.
- Rotating backup encryption keys without losing access to existing snapshots.

## Decisions still open

The exact hosting provider, encryption tooling, key-management approach, queue technology, retention periods, and monitoring stack require verification. This specification defines security outcomes and boundaries without prematurely selecting products.
