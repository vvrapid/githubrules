# 04 — Adoption and CI Optimisation (v4.0)

## Apply to an existing app — without derailing ongoing work
1. Read the central README, files 01–04 and usage prompt 05 from an **immutable** commit/tag; verify authorised GitHub access.
2. Inspect current application instructions, controller/task tracking, workflow triggers, branch protections/rulesets, merge queue, deployment owner, permissions and budgets.
3. Compare with v4.0. Preserve higher-priority safeguards and legal/security/privacy duties. Prefer approved automatic merge/deployment, but never interpret an unconfigured production release policy as consent.
4. Add a **compact** local reference in existing AGENTS.md/CLAUDE.md/controller guidance, not a second copied policy. Create/update `.githubrules/PROJECT_CONFIG.md` with observed values.
5. Record pinned central SHA, adoption date and material deviations in `.githubrules/ADOPTION.md`; never auto-update app authority from future central commits.
6. Optimise the **actual** stack and measured CI bottlenecks. Make narrow, tested workflow changes. Do not install a generic workflow unchanged.
7. Continue the app's existing development immediately. Adoption is not a sprawling independent project.
8. Report exact changed files, pin, tests, merge/deploy status, preserved gates, cost improvements and blockers.

## CI change checklist
- [ ] Required checks, branch protections, release approvals and merge queue remain effective.
- [ ] Required gate completes for relevant code/metadata/docs PRs; selective expensive jobs do not leave pending checks.
- [ ] `merge_group` handled if merge queue enabled.
- [ ] No duplicate full test/build/deploy for the same revision without an explicit requirement.
- [ ] Obsolete PR/branch runs cancelled safely, but active main/release/production jobs protected.
- [ ] Fast deterministic tests first; affected-test selection includes shared dependencies.
- [ ] Full suites remain available, run for high-risk/release needs and on a configured cadence.
- [ ] Cache keys account for runtime, lockfile, browser version; Playwright downloads reused where supported.
- [ ] Parallelism evaluated for wall-time and **total billed minutes**.
- [ ] Runners/timeouts/retries/artifact retention measured and controlled.
- [ ] Actions have least-privilege tokens, version-pinned dependencies and no privileged execution of untrusted PR code.
- [ ] One authoritative deployment system per environment, no duplicate Vercel/Actions deploy.
- [ ] Reusable immutable build artifacts when provider/architecture supports them.
- [ ] Production smoke verification, incident response and rollback available.
- [ ] Irreversible schema/data migrations separately authorised and appropriately protected.
- [ ] Real GitHub/org spending limit where available; no automatic top-ups.
- [ ] Actual YAML/scripts, event triggers and permission paths validated before rollout.

## Hotfix route
Implement a minimal change → targeted essential tests → satisfy **all mandatory** GitHub/security/release gates → merge/deploy automatically **where authorised** → production smoke test → run deferred **non-blocking** checks → address regressions immediately, including rollback when appropriate.

## New apps
Build a **minimal, consistently reportable** required check appropriate to the stack, configure a single deployment owner, fast feedback and risk-based expensive jobs. Do not over-engineer a large CI system before it is needed.

## Updating a previously adopted app
Diff central versions, inspect current app policy/permissions, reconcile changes, validate changed CI and update the pin. A central docs change alone does not alter an app's rights, spend caps or production deployment settings.
