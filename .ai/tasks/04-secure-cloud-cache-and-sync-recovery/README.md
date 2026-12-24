# Secure cloud cache and define sync recovery

## Original request
Record the design-review findings as actionable tasks, with problems, proposed work, and implementation subtasks.

**Severity:** Substantial

## Problem
The remote database is a synchronized cache of sensitive household financial data, not merely a transport queue. Its threat model, retention, recovery, and synchronization failure semantics are not specified tightly enough. The PC remains authoritative, but replay, conflict, deletion, bootstrap, and stale-cache behavior are incomplete.

## Task
Define a secure cloud-cache and recoverable synchronization contract without transferring canonical ledger authority away from the PC.

## Suggested solution
Treat the cloud cache as a sensitive replica with explicit data minimization. Define authentication, encryption, access boundaries, retention, deletion, backup/restore, and incident handling. Specify a versioned, idempotent sync protocol with explicit acknowledgements and conflict outcomes; never rely on silent last-write-wins.

## Context and constraints
- PC database remains canonical.
- Cloud may cache synchronized records and apply provisional deterministic categorization only from PC-confirmed rules.
- Every cloud-generated category/allocation remains provisional and requires local AI review.
- Cloud data may include transaction metadata, category history, household identifiers, and temporarily staged receipt evidence.
- A stale cloud projection must be visibly stale and must not imply current balances or budgets.
- Suggestions are proposals, not approved security or retention policy.

## Acceptance criteria
- [ ] Cloud-cache threat model and data classification are documented.
- [ ] Authentication, authorization, encryption, secret handling, and log-redaction requirements are explicit.
- [ ] Cache contents, retention periods, deletion propagation, and temporary receipt handling are defined.
- [ ] Bootstrap, incremental sync, replay, idempotency, versioning, tombstones, acknowledgements, and conflict recovery are specified.
- [ ] Cloud backup/restore and PC replacement/rebootstrap behavior are defined.
- [ ] Failure cases have observable states and acceptance criteria.
- [ ] Canonical authority and provisional local-AI review semantics remain consistent across specifications.

## Subtasks
- [ ] Threat-model the cloud replica | Identify exposed data, trust boundaries, abuse cases, and impact.
- [ ] Define cache data minimization | Decide which fields and evidence must exist remotely and why.
- [ ] Define transport and storage protection | Specify authentication, authorization, encryption, key handling, and rotation.
- [ ] Define retention and deletion | Cover transaction metadata, receipts, logs, backups, and account removal.
- [ ] Specify sync bootstrap | Define initial snapshot, cursors, checkpoints, and recovery after cursor loss.
- [ ] Specify replay and idempotency | Define stable IDs, event deduplication, retries, and acknowledgements.
- [ ] Specify edits and tombstones | Define deletion propagation and stale-version handling.
- [ ] Specify conflict resolution | Define version comparison, conflict records, and explicit user-resolution paths.
- [ ] Define cloud backup and restore | Ensure backups cannot become a competing authority.
- [ ] Define PC replacement recovery | Document safe restore, reauthentication, and cache reconciliation.

## Pull-request allocation
One focused PR for cloud-cache security and sync/recovery semantics. Keep implementation-specific controls in their owning runtime repositories.

## Verification
Not started. Design and acceptance review required before implementation.
