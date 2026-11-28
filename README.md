# custom-skills

A collection of agent skills (SKILL.md + skill.yaml each) built from real recurring work. Drop a folder into your agent's skills directory and use it.

## The ponytail suite — do less, on purpose

A senior-dev persona that forces the laziest solution that actually works: question whether the task needs to exist at all (YAGNI), reach for the standard library before custom code, native platform features before dependencies, one line before fifty.

- `local-ponytail` — the main mode: minimal solutions for any coding task
- `local-ponytail-review` — code review that only hunts over-engineering
- `local-ponytail-audit` — whole-repo audit: a ranked list of what to delete
- `local-ponytail-debt` — harvest `ponytail:` comments into a tracked debt ledger
- `local-ponytail-gain` — scoreboard of measured savings (less code, less cost, more speed)
- `local-ponytail-help` — quick-reference card for all ponytail modes

## Ops & research skills

- `long_lived_collector_watchdog` — keep a long-lived collector alive: launch detached, check liveness on a schedule, restart when it dies silently
- `vps_deal_speed_check` — report a VPS deal only with speed measured from the buyer's own network through the vendor's official Looking Glass
- `ci_self_observability` — GitHub Actions workflows that publish their own failure logs and reports, for CI runs no agent can watch
- `a_share_backtest_rules` — gate any A-share backtest on the market rules that decide whether its trades are legal, before running it
- `kaggle_kernel_workflow` — Kaggle kernel discipline (versions, quotas, GPU use)
- `instabox_cli` — operate an InstaBox free cloud machine from the terminal
- `lightpanda_browser` — headless browsing with Lightpanda when full Chromium is too heavy

## Use

Each skill is self-contained: read its `SKILL.md` for the trigger phrases and the playbook. No secrets, no credentials, plain text throughout.
