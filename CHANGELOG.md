# Changelog

All notable changes to this skill are documented here. Entries record both
skill changes and the upstream beads version they were verified against.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com).

## [Unreleased]

**Verified against:** beads submodule `d021f43ba` (upstream `main`), docs CLI
pin `v1.4.0`, binary `bd 1.4.0`.

### Changed

- Re-verified the whole skill against `bd 1.4.0` (previously 1.2.2) and moved
  the upstream pin. The skill documents the 1.4.0 release, not unreleased
  `main`.
- `bd sync`, `bd events`, `bd serve`, `bd reclaim`, `bd unclaim`, and
  `bd heartbeat` ship in 1.4.0: the "not in the binary" markers are gone and
  each is documented, along with `bd conflicts`, `bd connect`, `bd label`,
  `bd versions`, `bd schema`, and `bd worktree` in the CLI reference.
- Claim leases (fixed 5-minute TTL, `bd heartbeat`, `bd reclaim`) and
  `bd unclaim` replace the hand-rolled release recipe.
- The upgrade section is rewritten around the schema-migration consent gate
  (`bd migrate schema`).

### Fixed

- `bd doctor` is server-mode only; in embedded mode (the default) it prints a
  notice and exits 0. Every doctor recipe is labelled and given an embedded
  alternative. Likewise `bd sql`, `bd dolt start|stop`, and `bd admin reset`.
- `bd update` / `bd close` with no ID fail outside an interactive terminal.
- `bd update --notes` refuses to replace existing notes without `--force`.
- `bd q` accepts `--parent`; repeated `-s` flags combine; `bd search` includes
  closed beads; `--cascade` deletes only parent-child descendants.
- `--deps blocks:<id>` reverses direction; `conditional-blocks` is not
  failure-conditional; `hierarchy.max-depth` is not enforced.
- `dolt.auto-commit` defaults to `on` in both modes; `bd dolt pull`
  auto-commits; concurrent edits auto-merge; auto-backup is on by default in
  embedded mode with a git remote.
- `bd bootstrap` never replaces an existing database; `bd diff` rejects
  `HEAD~N`; git hooks live in `.beads/hooks/`.
- Workflows: wisp and gate ID capture needs `--json`; `bd mol squash` deletes
  children; poured and wisp roots auto-close; `bead` gates are auto-checked;
  `bd gate add-waiter` takes an agent address.
- `bd init` also installs the Cursor integration and commits what it generates;
  `bd setup codex --remove` keeps the stub skill until Cursor is removed too.
- Recipes that failed as written: the markdown import sample, the
  `bd query "id=bd-*"` wildcard, the stale-to-batch pipeline, the
  "issue already exists" import recovery, `bd admin compact --dry-run --all`,
  and the pre-upgrade export.
- Script examples that capture an ID now use `bd create … --silent` when the
  bead needs a description.

## [0.1.0] — 2026-08-15

Initial release.

**Verified against:** beads submodule `7505e173f` (`v1.2.1-9-g7505e173f`),
docs CLI pin `v1.2.2`, binary `bd 1.2.2`.

### Added

- `skills/beads/SKILL.md` — entry point: 12 hard rules, the session loop, the
  20 highest-value commands, dependency semantics, compaction recovery, an
  anti-pattern table, and a routing table.
- Twelve reference files covering installation and `bd init`, core concepts,
  dependencies and ready work, the full CLI, workflows (formulas, molecules,
  wisps, gates, swarms), the agent playbook, multi-agent and federation, sync
  and storage, configuration, harness integration, troubleshooting, and
  JSON/scripting.
- `scripts/update-beads.sh` — refresh the upstream submodule, apply the
  sparse-checkout, and regenerate `BEADS_VERSION.md`.
- `scripts/validate.sh` — structural validation, also run in CI.
- CI workflow: structure/shell validation plus a repo-wide relative-link check.
- `BEADS_VERSION.md` — the upstream pin and a record of known doc drift.

### Notes on upstream drift recorded at this pin

- `hash-ids.md` documents a minimum hash length of 4; the binary uses 3.
- `issues.md` lists five issue types; `bd types` reports nine built-ins.
- `cli-reference/index.md` says 108 commands; `bd --help` lists 109.
- `bd sync`, `bd events`, `bd serve`, `bd reclaim`, `bd unclaim`, and
  `bd heartbeat` are documented upstream and registered on `main`, but are not
  present in the 1.2.2 binary. Affected sections are marked rather than
  omitted.

[Unreleased]: https://github.com/mikezupper/beads-skill/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/mikezupper/beads-skill/releases/tag/v0.1.0
