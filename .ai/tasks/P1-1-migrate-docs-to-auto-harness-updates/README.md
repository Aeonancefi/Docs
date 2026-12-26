# Migrate Docs to automatic stable Harness updates

## Original request

"Continue automatically. Make all appropriate checks, fixes and merges to dev and main."

The preceding user requirement is to let every integrated consumer receive Harness updates through the mutable stable channel, with reviewable pin-update PRs, and to block older PRs when Harness-owned instructions or scripts change. A PR targeting `dev` must not be blocked by unrelated application-only changes on `dev`.

**Severity:** Substantial

**Priority:** P1 — the current consumer's fixed 1.9.0 pin cannot receive the automatic updater or current shared instructions.

## Context and constraints

- Target: `Aeonancefi/Docs`; no organization-wide repository discovery, creation, or automatic onboarding is authorized.
- Per-consumer automatic Harness pin refresh is explicitly required; it is distinct from manual onboarding of future child repositories.
- Latest stable Harness release observed: 1.16.0. The mutable `stable` channel currently resolves to `99437a13ec6046c48aa43e0e3ce3cb8d016bca62`; use this exact commit for the submodule gitlink.
- The existing consumer branch model is `main <- dev <- feature/*`; preserve merge-commit promotion and synchronization.
- Keep full validation on non-draft PRs before merge. A `dev` push may run only the Harness scan/notification path, not duplicate full validation after merge.
- Pin-update PRs must target `dev`, remain drafts, and require owner review/merge; never merge generated pin PRs automatically.
- Preserve project specifications and consumer-owned workflows. Harness owns shared tools, standards, reusable workflows and freshness policy.
- No direct writes to protected `main` or `dev`; use feature PRs and the existing main-to-dev / dev-to-main PRs.
- Refresh affected older PR branches and rebuild their exact work-context packages before resuming their implementation/review.
- Do not change repository administration settings without verified capability and explicit authorization.

## Acceptance criteria

- [ ] The `.harness` gitlink and all shared reusable-workflow references select the current stable Harness release/channel consistently.
- [ ] The consumer CI caller meets the current Harness permissions and trigger contract, including daily refresh, `workflow_dispatch`, PR synchronization, a `dev` scan trigger and final `auto-update-pin: true`.
- [ ] Automatic pin-update PRs target `dev`, remain drafts and update the gitlink and every shared workflow reference together.
- [ ] A closed-PR branch cleanup caller uses the same stable Harness channel.
- [ ] The consumer documentation distinguishes manual organization onboarding from automatic per-consumer Harness refresh.
- [ ] Older PRs are refreshed and validated against the new Harness integration; unrelated application-only changes do not create false stale-PR failures.
- [ ] Full CI passes on exact non-draft PR merge candidates before merges; no redundant full CI runs after protected-branch merges.
- [ ] The main-to-dev synchronization and dev-to-main promotion preserve the selected branch model and release-table requirements.
- [ ] The `MainProtect` ruleset requires the Harness freshness status check for PRs targeting `dev`.
- [ ] Post-merge verification confirms expected branch refs, gitlinks, workflow references and stable release state.

## Subtasks

- [x] Capture migration task and plan | Record this scope before implementation.
- [x] Capture migration scope | Record this scope before implementation.
- [x] Add task index entry | Link this task from the active-task index.
- [x] Verify latest stable release | Resolve the stable tag and immutable release evidence to an exact commit.
- [x] Implement stable consumer integration | Update the gitlink, CI and cleanup callers, and consumer refresh procedure.
- [x] Configure exact synchronization exemption | Allow only current same-repository `main` → `dev` synchronization commits to skip subject validation.
- [ ] Activate automatic pin updates | Re-enable the updater in a follow-up PR after the bootstrap migration merges to `dev`.
- [x] Correct task record formatting | Keep the administrative gate section properly formatted.
- [ ] Record bootstrap validation evidence | Capture exact fast and full CI run outcomes.
- [x] Refresh Harness submodule | Set the direct gitlink to the exact stable commit selected by the release channel.
- [x] Add stable merge-deleter caller | Add the small closed-PR cleanup caller with the same stable ref and protected branches.
- [x] Reconcile consumer instructions | Clarify per-consumer automatic pin updates versus manual onboarding of new repositories.
- [ ] Refresh open PRs | Update affected branches, rebuild work contexts, reread changed shared instructions and re-run exact-head checks.
- [ ] Merge validated feature work to dev | Merge only after full PR validation and release-table preparation.
- [ ] Synchronize main into dev | Revalidate and merge the existing synchronization PR.
- [ ] Promote dev to main | Prepare the exact merged-PR release table, validate and merge the promotion PR.
- [ ] Verify release and consumer automation | Confirm the stable tag/release and generated pin-update behavior without post-merge full CI.

## Administrative gate

The current `MainProtect` ruleset covers the default branch and `dev`, requires PRs and merge commits, and blocks deletion/non-fast-forward updates, but has no required status checks. The available GitHub connection can read rulesets but exposes no ruleset write action; do not merge stale-sensitive PRs until the exact `Harness freshness` check is required.\n\n## PR allocation

One focused consumer migration PR into `dev`. Reconcile existing Docs PRs #13–18 separately, preserving their original scopes and histories. Harness implementation is already merged to Harness `dev` and released to Harness `main`; do not duplicate it in this consumer PR.


## Verification

- [x] Fast PR validation passed: [run 51955167161](https://github.com/Aeonancefi/Docs/actions/runs/51955167161).
- [x] Full PR validation passed: [run 51955306809](https://github.com/Aeonancefi/Docs/actions/runs/51955306809). Harness freshness, commit subjects, workflow definitions, Harness baseline checks, fast repetition review, full target repetition inventory, work-context creation, evidence isolation and optional target checks all passed.
- [x] The bootstrap intentionally skipped pin-PR generation because the current `dev` base still has the pre-migration caller. The follow-up PR must enable `auto-update-pin: true` after this migration merges.
- [ ] Required-check administration: `MainProtect` in both Harness and Docs currently lacks required status checks. The available GitHub connection is read-only for rulesets; owner configuration is required before merge.
