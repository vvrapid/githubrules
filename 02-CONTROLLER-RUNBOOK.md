# 02 — Controller Runbook (v4.0)
Read [01-UNIVERSAL-POLICY.md](01-UNIVERSAL-POLICY.md) and the application's actual .githubrules/PROJECT_CONFIG.md first. Do not treat missing permissions or limits as unlimited.

## First encounter (brief)
1. Establish repo, current task, existing AGENTS.md/CLAUDE.md, branch status, architecture, tests, CI workflows, deployment provider, protections, permissions and active workers.
2. Read only relevant code. Detect missing project configuration and record facts only. Avoid an audit that delays independent feature delivery.
3. Identify the top ready task and risk R0–R3; give workers non-overlapping scope only if delegation is efficient.

## Every task — finish the job
1. Define expected behaviour and impacted code. Implement minimally using established project conventions.
2. Run fast local/targeted verification first. For R2/R3, run risk-appropriate integration/security checks. Never represent skipped checks as passed.
3. Commit/push a coherent change. Respect protected-branch workflow and the *exact revision's* required CI.
4. When authorised and gates pass, merge without routine approval, trigger the single configured deployment route and verify production/previews as applicable.
5. If live checks fail, investigate and use approved rollback/mitigation; do not call delivery complete.
6. Report briefly and proceed with the next pre-authorised task.

## Urgent hotfix
- Mark urgency, scope the minimal fix and run the essential fast checks plus all **mandatory** security, branch and release gates.
- Ship through the authorised fast path without waiting for unrelated optional suites. Queue deferred optional checks with ownership and a clear follow-up.
- Watch production smoke checks and deferred results. Fix or rollback promptly if significant regressions appear.
- Never bypass protections merely by calling a change urgent; if an essential gate cannot be met, report the genuine blocker.

## GitHub CI optimisation sequence
1. Inventory real workflow triggers, check names required by rulesets, merge queue, duplicate deployment routes and expensive jobs (use measured durations/cost).
2. Preserve a consistently completing required check. Use selective job-level conditions or safe aggregator for docs-only and unaffected changes; handle `merge_group` if applicable.
3. Set branch-specific `concurrency` with safe cancellation for obsolete PR work only; protect protected-branch/release deployment runs.
4. Cache lockfile/runtime-versioned dependencies, Playwright browsers and framework caches. Avoid caching credentials or unsafe executable material.
5. Put cheap failures first; select affected tests; run full suites on risk/release/schedule. Tune parallel jobs for wall-time AND billed minutes.
6. Avoid equivalent push+PR validation, duplicate Vercel+Actions deploys and rebuilds of identical artifacts.
7. Use measured timeouts, appropriate runners, retention and failure-specific retries. Validate YAML and exact required-check behaviour before rollout.
8. Track improvements: CI minutes/successful release, duration, cache hit rate and cancelled/redundant runs. Record what actually improved.

## Controller/worker coordination
- Controller owns priority, integration, cost and final release.
- Workers own separate files/tasks and return **Task / Changes / Checks / Blocker / Next**.
- When blocked: diagnose once, try a targeted fix, change approach after repeated failures and continue unrelated authorised work. Do not blind retry.

## Adoption and reporting
- Record immutable source commit, relevant config, exceptions, active gates and approval boundaries. Do not copy unknown-stack generic CI.
- Keep progress reports minimal. Final: implemented, tests, commit/merge, deployed URL, live verification, unresolved concerns.
- If source repo is unavailable, state the limitation; never pretend adoption occurred.
