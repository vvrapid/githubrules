# 03 — Project Configuration Template (v4.0)
Copy/adapt as `.githubrules/PROJECT_CONFIG.md` in the **target app**. Fill from observed reality or established approval. `null`/`DETECT` does **not** grant permission or unlimited spending. Keep secrets out.

```yaml
application:
  name: TO_FILL
  repository: owner/repo
  architecture: DETECT
  existing_instructions: [AGENTS.md, CLAUDE.md]
  task_tracker: DETECT
policy:
  source: https://github.com/vvrapid/githubrules
  version: v4.0
  pinned_commit: PIN_IMMUTABLE_SHA
governance:
  controller: DETECT
  max_concurrent_workers: null
  worker_spawn_supported: null
  read_permission: DETECT
  edit_permission: DETECT
  merge_permission: DETECT
  deploy_permission: DETECT
  production_data_permission: DETECT
  approval_required_for: [unapproved_spend, irreversible_production_change, material_unmitigated_risk, required_release_approval]
delivery:
  auto_commit: true   # preference only; actual rights still required
  auto_merge_when_required_checks_pass: true
  auto_deploy_when_authorised: true
  hotfix_optional_checks_after_deploy: true
  branch_protection: DETECT
  merge_queue_enabled: null
  required_status_checks: [DETECT]
  deployment_owner: DETECT  # one owner per environment: Vercel Git OR GitHub Actions, etc.
  production_release_gate: DETECT
  rollback_procedure: DETECT
  production_smoke_command: DETECT
budgets:
  approved_ai_models: []
  ai_spend_limit: null
  github_actions_spend_limit: null
  external_api_spend_limit: null
  automatic_topups: false
ci:
  duplicate_push_pr_workflow_checked: false
  cancel_superseded_feature_pr_checks: true
  protect_main_and_deploy_runs: true
  cache_dependencies: true
  cache_playwright_browsers_when_used: true
  reuse_verified_build_artifacts_when_supported: true
  test_impact_selection: DETECT
  full_suite_schedule: DETECT
  metrics_source: DETECT
testing:
  fast_local_command: DETECT
  lint_typecheck_command: DETECT
  unit_command: DETECT
  integration_command: DETECT
  browser_command: DETECT
  release_verification: DETECT
  known_broken_tests_tracker: DETECT
exceptions: []
```

**Important:** These are policy preferences, not executable CI settings. Adapt to the actual stack, existing required checks and hosting provider. Do not turn `DETECT` into invented settings. Automatic merge/deploy applies only with established authority and satisfied mandatory gates.
