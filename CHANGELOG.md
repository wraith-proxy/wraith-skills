# Changelog

## v0.8.6 (2026-12-23)

### Bug Fixes

- port gstack changes and restore the directory icon (#135)

## v0.8.5 (2026-12-23)

### Bug Fixes

- re-vet SP and pin 522986d (#134)

## v0.8.4 (2026-11-13)

### Bug Fixes

- sync upstream AA (#114)

## v0.8.3 (2026-11-09)

### Bug Fixes

- list the services skills contact in the listing README (#113)

## v0.8.2 (2026-11-09)

### Bug Fixes

- serve the plugin from plugin/ (#112)

## v0.8.1 (2026-11-09)

### Bug Fixes

- close companion gates, fix install commands, align AA source lines (#111)

## v0.8.0 (2026-11-09)

### Breaking Changes

- trim wraith to data and GCP skills, process skills become companions (#110)

## v0.7.1 (2026-11-09)

### Bug Fixes

- smoke-test Cloud Run through gcloud proxy instead of a bearer token (#109)

## v0.7.0 (2026-11-09)

### Breaking Changes

- remove the wizard skill (#108)

## v0.6.1 (2026-11-07)

### Bug Fixes

- move tooling to wraith-tooling so the directory accepts the plugin (#104)

## v0.6.0 (2026-11-06)

### Breaking Changes

- remove all command hooks and the guard

## v0.5.11 (2026-11-04)

### Bug Fixes

- wizard WIF example adds the workloadIdentityUser binding (#75)

## v0.5.10 (2026-11-04)

### Bug Fixes

- Claude directory review fixes (#47)

## v0.5.9 (2026-11-04)

### Bug Fixes

- sync upstream report only (#29)

## v0.5.8 (2026-11-03)

### Bug Fixes

- add plugin icon for the directory listing (#28)

## v0.5.7 (2026-11-03)

### Bug Fixes

- ignore HANDOVER.md (#27)

## v0.5.6 (2026-11-03)

### Bug Fixes

- bump GCP companion pin to 0c369ce (#26)

## v0.5.5 (2026-11-03)

### Bug Fixes

- use default-branch HEAD when newest tag is older than the pin (#25)

## v0.5.4 (2026-11-03)

### Bug Fixes

- sync PRs carry , ci merges on green (#24)
- sync upstream report only (#23)

## v0.5.3 (2026-11-02)

### Bug Fixes

- show in-session plugin install commands in README (#22)

## v0.5.2 (2026-11-02)

### Bug Fixes

- skip release when no files changed (#21)

## v0.5.1 (2026-11-02)

### Bug Fixes

- sync upstream report only (#18)

## v0.5.0 (2026-11-02)

### Features

- upstream sync and release automation (#17)
- add upstream sync engine
- print keys whose pins are safe to bump
- add release workflow
- add nightly upstream sync workflow

## v0.4.0 (2026-11-02)

### Bug Fixes

- let codespell accept disjointness
- guard asks on git branch -D only, not -d

### Features

- hooks, evals and README (#16)
- add session-start router and destructive-command guard
- add trigger and quality evals
- write README

## v0.3.0 (2026-11-02)

### Features

- sprint skills and agents (#15)
- add security-audit and careful
- add qa
- add deploy
- add core agents
- add specialist agents

## v0.2.0 (2026-11-02)

### Bug Fixes

- match ghost prefix in changelog patterns

### Features

- release workflow (#14)
- auto-merge only PRs titled [automerge]
- add release workflow

## v0.1.0 (2026-11-02)

### Bug Fixes

- backtick bigquery vendor skill names
- name Google alert skills in terraform-gcp
- isolate privacy scan test from hook git env
- tidy vendored leftovers
- inline AGENTS.md rules, drop PLAN.md pointer

### Features

- domain skills (#13)
- vet dbt companion
- vet google companion
- vet hashicorp companion
- add odcs-contracts
- add dbt-bigquery
- add bigquery
- add cloud-run
- add terraform-gcp
- add ontology-modeling and context-layer
- add plan-data-review and plan-infra-review
- auto squash merge PRs when CI passes
- core process skills (#12)
- vendor brainstorming and writing-plans
- add using-wraith router
- vendor tdd, debugging and verification
- add orchestrating-agents
- vendor handoff, knowledge-base and setup
- vendor grilling, wizard and writing-skills
- vendor review and ship
- scaffold and guardrails (#11)
- scaffold tooling and manifests
- add privacy scanner
- add skill and agent linter
- add manifest tests
- add copilot agent generator and upstream fetcher
- add skill and agent stubs
- add CI and activate hooks
- record dual-host tracer results
- add gitignore
