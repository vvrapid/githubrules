# githubrules — vvrapid Universal AI Development System
**Version:** 4.0 · **Updated:** 26 December 2026 · **Status:** canonical reference policy

This repository is the reusable **autonomous-delivery, cost-conscious, risk-based** standard for AI-assisted development (Claude Code, Codex and other developer agents). It provides instructions and adoption procedures—not a universal CI workflow to copy unchanged into every technology stack.

## Bottom line
- **Develop → test → merge → deploy → verify** without routine approvals, when the app's established permissions and mandatory gates allow it.
- **Minimise GitHub Actions minutes** with targeted tests, safe cancellation, versioned caches (including browser binaries), elimination of duplicate runs/builds/deploys and measured performance.
- **Preserve critical safeguards:** mandatory security/branch/release checks, data protection, spending limits, rollback and honest test/deployment reporting.

## Read in order

| File | Purpose |
| --- | --- |
| [01-UNIVERSAL-POLICY.md](01-UNIVERSAL-POLICY.md) | Canonical rules: autonomous releases, testing, GitHub efficiency, budgets, security |
| [02-CONTROLLER-RUNBOOK.md](02-CONTROLLER-RUNBOOK.md) | Exact controller/worker execution, CI optimisation and hotfix procedure |
| [03-PROJECT-CONFIG-TEMPLATE.md](03-PROJECT-CONFIG-TEMPLATE.md) | App-specific settings: permissions, merge/deploy gates, tests, costs |
| [04-ADOPTION-AND-CI.md](04-ADOPTION-AND-CI.md) | Safe integration into existing/new apps and CI validation checklist |
| [05-ONE-MESSAGE-PROMPT.md](05-ONE-MESSAGE-PROMPT.md) | One instruction to give an AI developer/controller |

## Install into any app
1. Send the developer the message in [05-ONE-MESSAGE-PROMPT.md](05-ONE-MESSAGE-PROMPT.md) and provide actual read access to this repo and write access to the target app.
2. Developer pins this policy's immutable commit, inspects existing app instructions, tests, protections, deployment ownership, permissions and limits.
3. Developer adds a short reference in existing `AGENTS.md` / `CLAUDE.md`, completes `.githubrules/PROJECT_CONFIG.md`, and records adoption SHA/exceptions in `.githubrules/ADOPTION.md`.
4. Developer optimises only applicable, measured CI bottlenecks and **continues actual product work**. Adoption should not become a prolonged documentation project.
5. Existing protected branches, required tests and release approvals remain effective until explicitly and properly changed.

## Operating model
```text
githubrules (canonical versioned reference)
  ├── 01 universal policy: speed, safety, cost, autonomous delivery
  ├── 02 controller runbook: workers, verification, hotfixes
  ├── 03 per-app configuration template
  ├── 04 adoption and CI safeguards
  └── 05 reusable one-message prompt
          ↓ pin immutable source commit
target application
  ├── AGENTS.md / CLAUDE.md (brief policy reference)
  ├── .githubrules/PROJECT_CONFIG.md (observed app-specific settings)
  ├── .githubrules/ADOPTION.md (source SHA, exceptions)
  └── existing code, tests, workflows and deployment configuration
```

## What the policy does and does not do
- **Does:** give standing preference for automatic merge/deploy *within existing authorisation*, accelerated hotfixes, minimal wasted CI minutes, risk-appropriate tests and full live verification.
- **Does not:** enable auto-merge in GitHub settings, change Vercel configuration, grant access, override branch protection, buy minutes, access production data or silently alter every app.
- **No auto-top-ups.** Hard spending caps require actual GitHub/provider billing controls; alerts alone are insufficient.
- **No test deletion or deceptive green checks.** Optional expensive suites may run after an urgent deployment only where essential gates are already satisfied.
- **No automatic policy pull:** each app pins a version and adopts changes after checking current safeguards.

The repository's visibility and access permissions are controlled by GitHub; do not infer them from this document.

**Goal:** fastest verified release, lowest practical total cost, minimum unnecessary interruptions.
