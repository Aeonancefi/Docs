# Set operational reliability targets

## Original request
Record the design-review findings as actionable tasks, with problems, proposed work, and implementation subtasks.

**Severity:** Substantial

## Problem
The design describes offline operation and local processing but does not define measurable operational targets or enough monitoring/recovery behavior. Local-AI review queues may starve, Monobank webhook delivery can stop after failed acknowledgements, reconciliation cadence is unspecified, and hosting/resource costs have no explicit limits.

## Task
Define operational reliability, queue management, external-source reconciliation, monitoring, and resource/cost targets.

## Suggested solution
Set measurable objectives for sync freshness, queue age, clarification latency, backup success, and recovery. Prioritize local-AI review by risk and age with starvation protection. Monitor Monobank webhook health and reconcile using documented API limits. Treat PC connectivity and AI readiness as separate capabilities.

## Context and constraints
- PC can be offline or online with AI deferred because the GPU is busy.
- Sync, deterministic checks, and manual corrections must continue while AI is paused.
- Monobank webhook delivery must be acknowledged promptly and reconciled independently.
- Avoid assuming always-on local inference or expensive hosted infrastructure.
- Numerical targets should be chosen from actual household usage and hosting constraints, not invented.

## Acceptance criteria
- [ ] RPO/RTO and PC replacement recovery objectives are defined.
- [ ] Local-AI review queue ordering, aging, retry, and starvation behavior are defined.
- [ ] Monobank reconciliation schedule, API limits, webhook-disabled detection, and alerting are documented.
- [ ] Sync freshness, queue age, clarification, backup, and restore objectives are measurable.
- [ ] Hosting budget and PC resource policy have explicit thresholds and degradation behavior.
- [ ] Operational dashboards/alerts expose status without leaking sensitive financial content.

## Subtasks
- [ ] Set recovery objectives | Define RPO/RTO for PC loss, cloud loss, and receipt staging.
- [ ] Define AI review scheduling | Prioritize by risk and age; prevent starvation and endless retries.
- [ ] Define webhook health monitoring | Detect failed delivery, disabled webhook, and stale event intake.
- [ ] Define reconciliation cadence | Use documented Monobank rate and date-window limits.
- [ ] Define service objectives | Set measurable sync, queue, clarification, backup, and restore targets.
- [ ] Define hosting cost limits | Establish monthly budget, resource ceilings, and degradation rules.
- [ ] Define PC capability telemetry | Report sync connectivity separately from AI availability and deferral.
- [ ] Define alert ownership | Specify recipients for critical alerts and suppress duplicates.

## Pull-request allocation
One focused PR for operational requirements, monitoring targets, and recovery objectives.

## Verification
Not started. Numerical targets require realistic workload and hosting measurements.
