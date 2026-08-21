# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Per-push CI moved from GitHub Actions to CircleCI to cut GitHub Actions
  minute spend (metered org-wide). The six jobs in
  `.github/workflows/test.yml` (removed) are consolidated into two CircleCI
  jobs in `.circleci/config.yml`: `tests-and-validation` (BATS, frontmatter,
  Codex parity, security scan, JSON validation) and `routing-evals`. Both
  run on the `small` resource class. Repos adopting the template now
  scaffold with the CircleCI config; the adoption checklist gains a step to
  add the new repo as a CircleCI project.
- The bats suite asserts `.circleci/config.yml` exists, alongside the
  existing release-artifacts and behavioral-evals workflow assertions.
- Still on GitHub Actions deliberately: `behavioral-evals.yml` (weekly
  schedule plus manual dispatch only) and `release-artifacts.yml`
  (per-release, uses the built-in `GITHUB_TOKEN`).

### Added

- Red-flag lists as a documented skill-content guardrail: the self-talk
  companion to anti-rationalization tables, citing CANT IDs.
  `example-skill` demonstrates the pattern.
- Behavioral eval cases can carry a `cant` field tagging the
  [CANT](https://github.com/kanopi/cant) technique IDs they exercise
  (Catalog of Agent Neutralization Techniques). The static check validates
  ID format and `--list` reports the repo's technique coverage.

## [1.1.0] - 2026-07-18

### Added

- Behavioral eval harness (`scripts/run-behavioral-evals.sh`): runs
  side-effect skills headlessly through the `claude` CLI inside disposable
  fixture repos and grades the `stream-json` trace against deterministic
  per-case expectations (`tool_called`/`tool_not_called`,
  `output_matches`/`output_not_matches`, `file_created`/`file_not_created`,
  `file_matches`). Cases in `evals/cases/*.json`, fixture blueprints in
  `evals/fixtures/`; skills load deterministically via slash-command
  invocation; safety is structural (read-only base allowlist, no
  gh/network/subagents/MCP, `--setting-sources ""` isolation); cost guards
  are static (haiku default, `max_turns ≤ 20` graded from the trace, hard
  per-case `--max-budget-usd`, smoke subset capped at 10, per-run tally).
- Two `example-skill` behavioral cases (`--smoke`, `--pressure`) that double
  as the harness self-test, plus the `plain-git-repo` fixture.
- Gated demo workflow in `example-skill` with the contractual
  `EXAMPLE DEMO READY FOR APPROVAL` header the cases grade against.
- Bats coverage: harness executable, static `--check` validation (no API
  calls), fixture `setup.sh` self-delete convention.
- `.github/workflows/behavioral-evals.yml` — runs the smoke subset on
  `workflow_dispatch` (with a full-suite option) and a weekly schedule,
  authenticated via the `ANTHROPIC_API_KEY` secret. Behavioral evals
  never run per-push; the fast quartet remains the per-push gate.

## [1.0.0] - 2026-07-16

### Added

- Initial template extracted from kanopi/cms-cultivator's plugin tooling
  as part of the 2026-07 repo split.
- `scripts/validate-frontmatter.sh` — frontmatter validation for skills,
  agents, and Codex openai.yaml policies (agent section skipped in
  agent-less repos).
- `scripts/run-evals.js` — TF-IDF trigger-routing eval with `--min-rank1`
  CI floor and description-collision detection at a configurable
  threshold (default 75%).
- `scripts/check-codex-parity.sh` — drift detection between
  `agents/*/AGENT.md` and `.codex/agents/*.toml` (bijection, name and
  description parity, required fields) plus openai.yaml policy checks.
- `scripts/package-plugin.sh` and `scripts/package-skills.sh` — packaging
  for Claude Desktop plugin and per-skill `.skill` uploads; plugin name
  derived from the manifest.
- `tests/test-plugin.bats` — generic scaffold with dynamic count parity
  (no hardcoded skill/agent counts) and foreign-namespace Task() gate.
- `.github/workflows/test.yml` — BATS, frontmatter validation, routing
  evals, codex parity, secret scan, JSON/YAML validation.
- `.github/workflows/release-artifacts.yml` — release artifact packaging.
- Example skill + agent pair so the template's own CI runs green
  end-to-end; downstream repos delete them.
