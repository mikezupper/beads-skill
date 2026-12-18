# Upstream pin

The skill in `skills/beads/` is written and verified against the versions
recorded here. Regenerate this file with `scripts/update-beads.sh`.

| Field | Value |
|---|---|
| Upstream repo | https://github.com/gastownhall/beads |
| Submodule path | `beads/` |
| Submodule commit | `d021f43ba` |
| `git describe` | `v1.3.0-962-gd021f43ba` |
| Docs CLI pin (`docs/cli-docs.pin`) | `v1.4.0` |
| `bd` binary verified against | `1.4.0` (`98652e20e`) |
| Date written | 2026-12-18 |

## What "verified against" means

Command names, flags, and output shapes in the skill were taken from
`beads/docs/CLI_REFERENCE.md` at the submodule commit above, which upstream
generates from `bd help --all` at the `docs/cli-docs.pin` tag. Every `bd`
command and flag spelled in the skill was checked mechanically against that
reference, and behaviour was confirmed by running `bd 1.4.0` against disposable
workspaces.

The submodule tracks upstream `main`, which is ahead of the release (153
commits past `v1.4.0` at this pin). **The skill documents the 1.4.0 release.**
Things that exist only on `main` — for example a `--ttl` flag on claims — are
deliberately not documented.

## Limits of this verification

- Everything was exercised in **embedded mode**. Server-mode, shared-server and
  proxied-server behaviour (`bd doctor`, `bd sql`, `bd serve`, `bd connect`,
  `bd dolt start|stop`, `bd admin reset`, `bd sync` exit codes 2–4) was checked
  against `--help` and source only; no `dolt` binary was available.
- The schema-migration consent gate (`bd migrate schema`, `BD_ALLOW_MIGRATE=1`)
  and `bd init` exit code 15 come from help text and source, not a live
  upgrade.
- `gh:run` / `gh:pr` gate resolution was run against a stub `gh`, not GitHub.
- Tracker integrations, network install methods, and third-party harness
  behaviour were not exercised.

## Known upstream doc drift at this pin

These are places where upstream prose or help text disagrees with the shipping
binary. The skill follows the binary.

- `docs/core-concepts/issues.md` lists five issue types; `bd types` on 1.4.0
  reports nine built-in work types (adds `decision`, `spike`, `story`,
  `milestone`) plus four system types (`message`, `molecule`, `gate`, `event`).
- `docs/cli-reference/index.md` says 120 live top-level commands; `bd --help`
  lists 121 (the 120 plus `help`).
- `docs/getting-started/upgrading.md` still says the database "auto-migrates".
  `bd migrate schema --help` and the source say every command is refused on an
  unmigrated database until the operator consents.
- `docs/multi-agent/bucket-federation.md` says two replicas editing the same
  bead conflict. On 1.4.0 the pull auto-merges: different fields both survive,
  the same field resolves last-write-wins with a `Notice:` line.
- `docs/reference/configuration.md` and `docs/multi-agent/federation.md` give
  opposite meanings for sovereignty tiers T1–T4. The binary validates and
  stores the value and enforces nothing.
- `sync.require_confirmation_on_mass_delete` is a documented, validated config
  key that no code reads.
- `BD_DEBUG_RPC`, `BD_DEBUG_SYNC`, and `BD_DEBUG_FRESHNESS` are documented but
  unread; only `BD_DEBUG` and `BD_DEBUG_ROUTING` do anything.
- `docs/reference/advanced.md` names audit events `issue.created`,
  `dependency.added`, …; the stored types are `created`, `updated`, `claimed`,
  `closed`, `dependency_added`, ….
- `hierarchy.max-depth` (default 3) is documented as a limit; `bd create
  --parent` does not enforce it.
- `conditional-blocks` is documented as "runs only if the other side failed";
  readiness treats it like `blocks`.
- `bd prime` describes `bd preflight` as "Pre-PR checks (lint, stale,
  orphans)". `bd preflight --check` runs Go test / golangci-lint / gofmt
  checks; the lint/stale/orphans bundle is `bd doctor --check=conventions`.
- `bd prime --help` says MCP mode is ~50 tokens; the output is ~280.
- `bd diff --help` shows `bd diff HEAD~5 HEAD`; refs containing `~` are
  rejected.
- `bd batch --help` shows `bd list --status stale -q | awk …`; `stale` is not a
  status and column 1 of `bd list -q` is an icon, not the ID.
- `bd mol squash --help` describes promoting children; squash deletes them (or
  keeps them as wisps with `--keep-children`).
- `bd mol bond --dry-run` reports that bonding two formula names will work; the
  real run fails unless both were persisted with `bd cook --persist`.
- `bd setup junie` writes an MCP entry that runs `bd mcp`, which does not exist.
- `bd hooks uninstall --help` says `.git/hooks/`; hooks installed by `bd init`
  live in `.beads/hooks/` via `core.hooksPath`.
- Testing gotcha that produced a wrong answer once already: `bd help <unknown>`
  prints "Unknown help topic" and still **exits 0**, so
  `bd help foo && echo exists` is a false positive. Test with
  `bd foo --help 2>&1 | head -1` and look for `Error: unknown command`.
- Testing gotcha: some keys (`mail.delegate`, metrics settings) are user-global,
  so `bd config set` from a scratch workspace writes to the real
  `~/.config/bd/config.yaml`. Run verification under a throwaway `HOME` with
  `BD_DISABLE_METRICS=1`, since a fresh `HOME` drops any metrics opt-out.
