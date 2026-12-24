# Aeonancefi Docs index

This repository is the canonical product, architecture, and implementation-plan source for Aeonancefi. Existing specifications remain the owners of product and system requirements; this index defines how agents discover and apply them.

## Mandatory reading order

1. Read the shared Harness entry points and complete mandatory reading set:
   - `.harness/README.md`
   - `.harness/INDEX.md`
   - `.harness/AGENTS.md`
   - `.harness/.ai/README.md`
   - Every standard listed by `.harness/.ai/standards/README.md`
   - Every workflow listed by `.harness/.ai/workflows/README.md`
2. Read the [canonical Harness consumer integration procedure](.harness/tools/harness/integration/README.md) for every task, before loading target-specific instructions. It defines shared-versus-consumer ownership, instruction authority, conflict resolution, and package path mapping; it is not limited to Harness installation or CI changes.
3. Inspect and load all applicable nested consumer instructions before acting in their documented scope, including `AGENTS.md`, `CLAUDE.md`, editor/agent and tool-specific instruction files. The root `AGENTS.md` is the entrypoint, not a guarantee that no scoped instructions exist; use the integration guide's discovery and authority rules.
4. Read [the Aeonancefi overview](README.md).
5. Read every specification below in order before making repository-wide architecture, product-scope, or roadmap changes. For a narrowly scoped task, read its owning specification and all cross-cutting specifications it affects.
6. Read [local workflows](.ai/workflows/README.md) and every workflow listed there.
7. Read [the task index](.ai/tasks/README.md) and the active task record before continuing existing work.

## Canonical specifications

| Order | File | Owns |
|---:|---|---|
| 1 | [Product and user workflows](specs/product-and-user-workflows.md) | User-facing behavior, Telegram/Django workflows, categories, receipts, and corrections |
| 2 | [System architecture and deployment](specs/architecture-and-deployment.md) | Local/cloud authority, trust boundaries, synchronization, database, and deployment |
| 3 | [Repository architecture and interfaces](specs/repository-architecture-and-interfaces.md) | Repository ownership, dependency direction, shared contracts, and component boundaries |
| 4 | [Ledger and accounting](specs/ledger-and-accounting.md) | Canonical financial model, reconciliation, transfers, refunds, and reporting semantics |
| 5 | [Integrations and local processing](specs/integrations-and-local-processing.md) | Monobank, Silpo, Telegram, OCR, receipt processing, and local inference |
| 6 | [Security and recovery](specs/security-and-recovery.md) | Threat model, credentials, data integrity, backups, and recovery |
| 7 | [Quality and roadmap](specs/quality-and-roadmap.md) | Quality gates, tests, performance, and delivery roadmap |
| 8 | [Implementation iterations](specs/implementation-iterations.md) | Ordered implementation scope, dependencies, and acceptance gates |
| 9 | [AI engineering stack and practices](specs/ai-engineering-stack-and-practices.md) | AI engineering technologies, evaluation, observability, and adoption gates |

## Ownership boundaries

- `README.md` is the product overview and navigation surface.
- `specs/` owns durable product, architecture, security, quality, and roadmap decisions.
- `.ai/workflows/` owns recurring consumer-specific repository procedures.
- `.ai/tasks/` owns active work scope, progress, and verification pointers.
- `.harness/` owns shared agent standards, workflows, and portable tooling.
- `.github/workflows/` owns the target CI caller; the reusable CI implementation remains in Harness.
- `.github/harness/ci.json` owns only optional Aeonancefi-specific checks.

Do not duplicate specification content in task records, agent instructions, or CI configuration. Update the owning specification first when a durable requirement changes.
