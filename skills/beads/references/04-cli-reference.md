# 04 — CLI reference

Every top-level `bd` command, grouped by what you are trying to do, with the
flags that matter in practice. `bd help <command>` is always authoritative;
`bd help --all` prints the whole thing.

`bd --help` lists 121 commands on 1.4.0 (`bd help --list` prints the 120
besides `help` itself), and that is the complete set.

> **Testing whether a command exists.** Upstream's prose docs live on `main`,
> which can be ahead of the release. `bd help <unknown>` exits **0** while
> printing "Unknown help topic", so `bd help foo && echo ok` is not a valid
> existence test. Use `bd foo --help 2>&1 | head -1` and look for
> `Error: unknown command`.

> **Embedded vs server mode.** The default embedded engine does not run
> `bd doctor` (except `--check=artifacts|conventions|pollution` and
> `--check-health`), `bd sql`, `bd serve`, `bd dolt start`/`stop`/`test`, or
> `bd admin reset`. They refuse with a "not supported in embedded mode"
> error — except `bd doctor`, which prints the note and exits 0. Those
> entries are marked *server mode* below.

---

## Global flags (apply to every command)

| Flag | Effect |
|---|---|
| `--json` | JSON output. Use for anything you parse. |
| `-q, --quiet` | Errors only |
| `-v, --verbose` | Debug output |
| `--actor <name>` | Actor for the audit trail (default `$BEADS_ACTOR`, git `user.name`, `$USER`) |
| `--db <path>` | Override database path |
| `--database <name>` | Run against a different server database for this invocation (proxied-server only) |
| `-C, --directory <dir>` | Run as if from this directory (like `git -C`) |
| `--dolt-auto-commit off\|on\|batch` | Dolt commit policy for this invocation (default `on`; config key `dolt.auto-commit`). `batch` defers to `bd dolt commit` |
| `--global` | Use the shared-server global database (`beads_global`) |
| `--readonly` | Block writes — good for worker sandboxes |
| `--sandbox` | Sandbox mode: disables Dolt auto-push |
| `--ignore-schema-skew` | Proceed despite forward schema drift (some queries may fail) |
| `--no-color` | Disable color (also `NO_COLOR=1`, `CLICOLOR=0`) |
| `--cpu-profile` | Emit a CPU profile |
| `--mem-profile <file>` | Write a heap profile on exit |
| `-V, --version` | Print version |

---

## Creating and editing beads

### `bd create`

```bash
bd create "<title>" -t <type> -p <n> -d "<description>"
```

| Flag | Purpose |
|---|---|
| `--title <s>` | Title as a flag instead of positional |
| `-d, --description <s>` | Description |
| `--body-file <f>` / `--stdin` | Read the description from a file or stdin (`-` = stdin) |
| `--design <s>` / `--design-file <f>` | Design notes |
| `--acceptance <s>` | Acceptance criteria |
| `--notes <s>` / `--append-notes <s>` | Notes |
| `--context <s>` | Extra context |
| `-t, --type <s>` | `task` (default), `bug`, `feature`, `epic`, `chore`, `decision`, `spike`, `story`, `milestone`; custom types need `types.custom` |
| `-s, --status <s>` | Initial status |
| `-p, --priority <n>` | 0–4 or P0–P4 (default 2) |
| `-l, --labels a,b` | Labels |
| `-a, --assignee <s>` | Assignee |
| `-e, --estimate <min>` | Estimate in minutes |
| `--parent <id>` | Create as a hierarchical child |
| `--no-inherit-labels` | Do not copy the parent's labels |
| `--deps type:id,…` | Dependencies at creation (`discovered-from:bd-20,blocked-by:bd-15`). Bare `id`, `depends-on:id` and `blocked-by:id` make the new bead need `id`; `blocks:id` reverses it (`id` needs the new bead) |
| `--due <s>` / `--defer <s>` | `+6h`, `+1d`, `tomorrow`, `next monday`, `2026-01-15` |
| `--external-ref <s>` | `gh-9`, `jira-ABC`, Linear URL |
| `--metadata <json\|@file>` | Arbitrary metadata |
| `--id <s>` | Explicit ID (bypasses generation) |
| `--silent` | Print only the ID |
| `--json` | Structured result |
| `--dry-run` | Preview without creating |
| `--validate` | Check the description has the sections required for the type |
| `-f, --file <md>` | Batch-create from a markdown file |
| `--graph <json>` | Create a whole plan (beads + dependencies) from JSON |
| `--ephemeral` | Create as a wisp |
| `--no-history` | Skip Dolt commit history without becoming GC-eligible |
| `--storage-class versioned\|unversioned\|ephemeral` | Storage class (default: `storage-class.<type>` config, else versioned) |
| `--allow-empty-description` | Permit an empty description from stdin/file |
| `--waits-for <id>` / `--waits-for-gate all-children\|any-children` | Fan-in gate |
| `--repo <path>` | Override multi-repo routing |
| `--force` | Allow a prefix that does not match the database |
| `--spec-id`, `--skills`, `--mol-type`, `--wisp-type`, `--event-*` | Specialized fields |

### `bd q` — quick capture

```bash
ID=$(bd q "Fix login bug")            # prints ONLY the id
bd q "Task" -t bug -p 1 -l urgent
```

`bd q` accepts only `-t/--type`, `-p/--priority`, `-l/--labels` and
`--parent`. It rejects `-d/--description`, `--deps` and every other
`bd create` flag (`Error: unknown shorthand flag: 'd' in -d`). A bead captured
with `bd q` has no description, which breaks the "every bead gets a real
description" rule unless you follow up with `bd update <id> --description=…`.

To capture an ID **and** set a description in one call, use
`bd create --silent` (alias of `bd create`: `bd new`):

```bash
EPIC=$(bd create "Payments v2" -t epic -p 1 -d "…" --silent)
CHILD=$(bd create "Design schema" -p 1 --parent "$EPIC" -d "…" --silent)   # → $EPIC.1
```

### `bd update`

Accepts several IDs. **Always pass an ID**: the "last touched" fallback only
applies in an interactive terminal (or with `BD_LAST_TOUCHED_FALLBACK=1`);
an agent gets `Error: no issue ID provided`. The same holds for `bd close`.

| Flag | Purpose |
|---|---|
| `--claim` | Atomic: assignee = you, status = in_progress (idempotent for the holder; fails if someone else holds it). Arms a 5-minute lease — see `bd heartbeat` / `bd reclaim` below |
| `--if-assignee <a>` / `--if-status <s>` | Compare-and-swap: apply only if the current assignee/status matches (`--if-assignee ''` = unassigned); mismatch writes nothing and exits 13 |
| `--if-revision <n>` | Apply only if the `revision` from `bd show --json` still matches (one ID only) |
| `--force` | Override refusals: reassign over another actor's live claim, replace existing notes |
| `-s, --status <s>` | New status |
| `-p, --priority <n>` | New priority |
| `-t, --type <s>` | New type |
| `--title <s>` | New title |
| `-d, --description <s>` / `--body-file` / `--stdin` | Description |
| `--design <s>` / `--design-file <f>` / `--acceptance <s>` | Content fields |
| `--append-notes <s>` | Append to notes (preserves history) — the default choice |
| `--notes <s>` / `--clear-notes` | Replace notes (needs `--force` once notes exist; `--notes ""` is refused) / empty them |
| `-a, --assignee <s>` | Assign (`""` clears). Refused over another actor's live claim without `--force` |
| `-l, --add-label` / `--remove-label` / `--set-labels` | Label edits |
| `--set-metadata k=v` / `--unset-metadata k` / `--metadata <json>` | Metadata |
| `--parent <id>` | Reparent (`""` detaches) |
| `--due <s>` / `--defer <s>` | Scheduling (`""` clears) |
| `--ephemeral` / `--persistent` | Wisp ↔ persistent |
| `--no-history` / `--history` | Dolt history flag |
| `--await-id <s>` | Set a gate's await id |
| `-e, --estimate <min>`, `--external-ref`, `--spec-id`, `--session` | Misc |
| `--allow-empty-description` | Permit clearing the description from stdin/file |

### Shorthands

```bash
bd assign <id> <name> [--force]   # = bd update <id> --assignee <name>;  "" unassigns
bd priority <id> <n>         # = bd update <id> --priority <n>
bd tag <id> <label>          # = bd update <id> --add-label <label>
bd note <id> "text"          # = bd update <id> --append-notes "text"  (--file/--stdin)
bd comment <id> "text"       # = bd comments add                       (--file/--stdin)
bd link <a> <b> [-t type]    # = bd dep add <a> <b>
```

`bd assign` refuses to take a bead another actor holds `in_progress` unless
you pass `--force` (abandoned claims only).

### Labels and comments

```bash
bd label add <id...> <label[,label...]>
bd label remove <id...> <label[,label...]> | --prefix <p>
bd label list <id>
bd label list-all
bd label propagate <parent-id> <label>     # push a label down to direct children
bd label rename <old> <new>

bd comments <id> [--local-time]            # list
bd comments add <id> "text" [-f file] [-a author]
```

### Claims, leases, and release

```bash
bd unclaim <id...> [-r reason] [--if-assignee <a>] [--force]
bd heartbeat <id>                    # alias: bd hb
bd reclaim [--older-than 10m] [--id x] [-a assignee] [-l label] [--label-any a,b]
           [--exclude-label x] [--any-replica]
```

A claim (`bd update --claim`, `bd ready --claim`) arms a lease that expires
after 5 minutes (`lease_expires_at` in `bd show --json`); `bd heartbeat`
pushes it forward and only the holder may call it. Nothing reaps an expired
lease on its own: `bd reclaim` does, clearing the assignee and reverting
`in_progress` beads whose lease expired more than `--older-than` ago back to
open. It is meant for a supervisor on a timer, and it reverts every stale
lease in scope — scope it with `--id` if you run it by hand.

`bd unclaim` clears the assignee and sets status back to `open`. Only the
holder can release its own claim; `--force` releases someone else's, and
`--if-assignee <a>` releases only if `<a>` still holds it (exit 1 otherwise).

### Closing / reopening / deleting

```bash
bd close <id...> --reason "..."      # alias: bd done
bd close <id> --suggest-next         # print what this unblocked
bd close <id> --claim-next           # close and claim the next highest-priority ready bead
bd close <id> --continue [--no-auto] # auto-advance to the next molecule step
bd close <id> --force                # override: pinned, unsatisfied gate, open children, live blocker
bd close <id> --reason-file f        # reason from a file ("-" = stdin)
bd reopen <id...> --reason "..."
bd delete <id...> --force            # destructive; without --force it previews
bd delete <id> --cascade --force     # also delete parent-child descendants
bd delete --from-file ids.txt --dry-run
```

Closing multiple beads: one `--reason` applies to all, or repeat `--reason` once
per ID and they map positionally. `bd close` needs an explicit ID in a
non-interactive session. Without `--force` it refuses a bead with open
children (`close children first`), a bead with a live blocker, and a bead
another actor holds.

`bd delete` removes dependency links in both directions, rewrites text
references to `[deleted:ID]` in directly connected beads, and permanently
deletes the beads. It fails if a bead has dependents outside the deletion set
unless you pass `--force` (orphan them) or `--cascade`, which also deletes
parent-child descendants and still orphans every other dependent. Preview
with `--dry-run`: it lists what is deleted and what is orphaned.

### Never use interactively-blocking commands

`bd edit <id>` opens `$EDITOR`; `bd create-form` opens a TUI form. Both hang a
non-interactive agent. Use `bd update`, `bd note`, or `--body-file`.

---

## Finding work

```bash
bd ready [--json] [--claim] [--explain] [--priority n] [--type t]
         [--label a,b] [--label-any a,b] [--exclude-label x] [--exclude-type y]
         [--assignee a] [--unassigned] [--parent id] [--mol id] [--gated]
         [--sort priority|hybrid|oldest] [--limit n] [--plain|--flat|--pretty]
         [--include-deferred] [--include-ephemeral] [--brief] [--max-rows n]

bd blocked [--parent id] [--label a,b] [--label-any a,b] [--exclude-label x]
           [--flags] [--json]
bd list [flags]
bd search "<text>" [flags]
bd query "<expression>" [flags]
bd count [--by-status|--by-priority|--by-type|--by-assignee|--by-label]
bd show <id...> [--json] [--long] [--short] [--children] [--refs] [--thread]
                [--include-comments] [--include-dependents] [--brief-deps]
                [--comments-tail n] [--as-of <ref>] [--id <id>]
                [--current] [-w/--watch] [--local-time]      # alias: bd view
bd children <parent-id> [--pretty]
bd stale [--days 30] [--status s] [--limit n]
bd status            # alias: bd stats
bd types [--sections]        # valid issue types; --sections = what bd lint requires per type
bd statuses                  # valid statuses
bd versions <id>             # recorded versions; needs versioned-history.enabled=true
```

`bd ready` defaults to `--limit 100` (`0` = unlimited). `bd ready --claim`
claims the first match and prints it; with nothing claimable it prints `[]`
under `--json` and exits 0. `--brief` (on `ready` and `list`) drops the
free-form text fields and requires `--json`. `--as-of` takes a branch name or
a full commit hash from `bd history <id>`; `HEAD~N` is rejected.

### `bd list` filters worth remembering

Status/type/priority: `-s/--status open,in_progress` (comma-separated or
repeated), `-t/--type`, `-p/--priority`,
`--priority-min`, `--priority-max`, `--all` (include closed).

Labels: `-l/--label` (AND), `--label-any` (OR), `--exclude-label`,
`--label-pattern`, `--label-regex`, `--no-labels`.

Text: `--title`, `--title-contains`, `--desc-contains`, `--notes-contains`,
`--empty-description`.

Structure: `--parent <id>`, `--no-parent`, `--id a,b,c`, `--ready`,
`--include-gates`, `--include-infra`, `--include-templates`,
`--include-ephemeral`, `--pinned`/`--no-pinned`, `--mol-type`,
`--wisp-type`, `--spec`.

Assignment: `-a/--assignee`, `--no-assignee`.

Dates: `--created-after/-before`, `--updated-after/-before`,
`--closed-after/-before`, `--due-after/-before`, `--defer-after/-before`,
`--overdue`, `--deferred`.

Metadata: `--metadata-field k=v` (repeatable), `--has-metadata-key k`.

Output: `-n/--limit` (`0` = unlimited), `--sort <field>`,
`-r/--reverse`, `--long`, `--pretty`/`--tree` (default), `--flat`,
`--no-pager`, `--format digraph|dot|<go-template>`, `-w/--watch`,
`--deps[=scheduling|all]` (annotate the tree with dependency edges),
`--brief` and `--include-comments` (both `--json` only), `--max-rows`,
`--skip-labels` (faster when you do not need labels), `--offset`
(proxied-server only).

Limit precedence: an explicit `--limit` wins; otherwise `--all` is unlimited;
otherwise a configured `list.limit`; otherwise unlimited when piped, 20 in
agent mode at a terminal, else 50. The default tree view does not print the
assignee — use `--flat` or `--json` to see who holds a bead.

### `bd query` — the compound query language

```bash
bd query "status=open AND priority<=2 AND updated>7d"
bd query "(status=open OR status=blocked) AND priority<2"
bd query "type=bug AND label=urgent"
bd query "assignee=none AND type=task"
bd query "NOT status=closed"
bd query 'id="bd-*"'        # wildcards need the inner quotes
```

Operators `= != > >= < <=`, boolean `AND OR NOT` with parentheses.
Fields: `status`, `priority`, `type`, `assignee`, `owner`, `label`, `title`,
`description`, `notes`, `created`, `updated`, `started`, `closed`, `id`,
`spec`, `pinned`, `ephemeral`, `template`, `parent`, `mol_type`. Use `none` for
empty assignee/label/description. Dates accept `7d`, `24h`, `2w`,
`2026-01-15`, `tomorrow`, `"next monday"`. Flags: `-a/--all` (include closed),
`-n/--limit`, `--sort`, `-r/--reverse`, `--long`, `--parse-only` (show the AST).

### `bd search`

Searches title and ID across **all statuses, closed included**; narrow with
`--status open`. ID-like queries use fast prefix matching. Matches beyond
`--limit` (default 50) are dropped status-blind, so narrow or raise the limit
in a large database. Supports `bd list`'s label (`--label`, `--label-any`,
`--no-labels`), created/updated/closed date, priority-range and metadata
filters, plus `--desc-contains`, `--notes-contains`, `--external-contains`.

---

## Dependencies and structure

```bash
bd dep add <dependent> <blocker> [--type <t>] [--no-cycle-check]
bd dep add --file deps.jsonl        # bulk; '-' for stdin
bd dep remove <dependent> <blocker> # alias: bd dep rm
bd dep list <id...> [--direction down|up] [--type t]
bd dep tree <id> [--direction down|up|both] [--status s] [--max-depth n]
                 [--format mermaid] [--max-rows n]
bd dep cycles [--limit n] [--include-tracks]
bd dep relate <a> <b>               # bidirectional relates-to
bd dep unrelate <a> <b>
bd dep <blocker> --blocks <dependent>

bd graph [<id>] [--all] [--compact|--box|--dot|--html]
bd graph check                      # exit 0 clean, 1 problems

bd epic status [--eligible-only]
bd epic close-eligible [--dry-run] [-r reason]

bd duplicate <id> --of <canonical>
bd duplicates [--dry-run] [--auto-merge]
bd find-duplicates [--threshold 0.5] [--method mechanical|ai] [--limit n]
                   [-s status]           # alias: bd find-dups
bd supersede <old> --with <new>

bd swarm create <epic-id> [--coordinator addr] [--force]
bd swarm list
bd swarm status <epic-or-swarm-id>
bd swarm validate <epic-id> [--verbose]
```

`bd dep tree` defaults to `--direction down` (what the bead depends on), so on
an epic it prints only the epic. Use `--direction up` to see its children and
what they block, or `bd graph <epic> --compact`.

`bd swarm validate` checks dependency direction, orphaned roots, missing
edges, cycles, and disconnected subgraphs, then reports ready fronts (waves of
parallel work), estimated worker-sessions, and maximum parallelism. Run it
before handing an epic to a fleet.

---

## Workflows (formulas, molecules, gates)

Full treatment in `05-workflows.md`.

```bash
bd formula list [--type workflow|expansion|aspect|convoy]
bd formula show <name> [--json]
bd formula convert <name|path> [--all] [--delete] [--stdout]
bd formula schema                   # index of the formula schema structs

bd cook <formula-file> [--var k=v] [--mode compile|runtime] [--dry-run]
                       [--persist] [--force] [--prefix p] [--search-path p]

bd mol pour <proto-id> [--var k=v] [--assignee a] [--attach proto]
                       [--attach-type sequential|parallel|conditional] [--dry-run]
bd mol wisp <proto-id> [--var k=v] [--root-only] [--dry-run]
bd mol wisp list [--all] [--type t]
bd mol wisp gc [--age 1h] [--all] [--closed] [--exclude-type a,b] [-f/--force] [--dry-run]
bd mol show <id> [-p/--parallel]
bd mol current [<id>] [--for agent] [--limit n] [--range 100-150]
bd mol progress [<id>]
bd mol ready --gated
bd mol stale [--blocking] [--unassigned] [--all]
bd mol last-activity <id>
bd mol bond <A> <B> [--type sequential|parallel|conditional] [--pour|--ephemeral]
                    [--ref 'arm-{{name}}'] [--var k=v] [--as title] [--dry-run]
bd mol squash <id> [--summary "..."] [--keep-children] [--dry-run]
bd mol burn <id...> [--force] [--dry-run]
bd mol distill <epic-id> [formula-name] [--var k=v] [--output dir] [--dry-run]
bd mol seed <formula-name> [--var k=v]

bd gate create --blocks <id> [-t human|timer|gh:run|gh:pr] [--await-id x]
               [--timeout 2h] [-r reason]
bd gate list [-a/--all] [-n/--limit]
bd gate show <gate-id>
bd gate check [-t gh|gh:run|gh:pr|timer|bead|all] [--dry-run] [-e/--escalate] [-l/--limit]
bd gate resolve <gate-id> [-r reason]
bd gate discover [-b branch] [-n dry-run] [-l limit] [-a max-age]
bd gate add-waiter <gate-id> <agent-address>   # an agent to notify, not a bead

bd merge-slot create|check|acquire|release [--holder <who>] [--wait]

bd todo [list [--all]] | add "<title>" [-p n] [-d desc] | done <id...> [--reason r]
bd promote <wisp-id> [-r reason]
bd defer <id...> [--until <when>] [--reason r]
bd undefer <id...>
```

`bd gate create` prints human text; capture the gate ID with
`bd gate create … --json | jq -r .id`. `bd mol wisp gc` deletes wisps
abandoned for longer than `--age` (default 1h) without a digest; `--force`
only gates `--closed`, so preview with `--dry-run`.

---

## Memory, state, and human escalation

```bash
bd remember "<insight>" [--key <slug>] [--force]   # persistent memory, injected by bd prime
bd recall <key>
bd memories [<search>]
bd forget <key>

bd set-state <id> <dimension>=<value> [--reason r]
bd state <id> <dimension>
bd state list <id>

bd human                       # focused help for humans
bd human list [-s status]      # beads labelled 'human'
bd human respond <id> -r "<answer>"    # comments and closes
bd human dismiss <id> [--reason r]
bd human stats

bd kv set|get|clear|list       # small key/value store for flags and scratch state
```

`bd remember` stores the memory **content**; the key is auto-generated unless
you pass `--key`. As a convenience, `bd remember <existing-key>` recalls
instead of storing. Memories are excluded from `bd export` unless
`--include-memories` or `--all`.

---

## Sync, data, and version control

Detail in `08-sync-and-storage.md`.

```bash
bd sync [--remote <name>] [--attempts 3] [-y/--yes] [--no-adopt]
bd dolt push [<remote>] [--force] [--remote <name>] [-y/--yes] [--no-adopt]
bd dolt pull [<remote>] [--remote <name>] [--strategy ours|theirs]
bd dolt commit [-m msg]
bd dolt remote add <name> <url> [--allow-git-origin] | list | remove <name>
bd dolt remote reset-data <name> [-y/--yes]     # after a history squash
bd dolt start | stop [--force] | test           # server mode
bd dolt status | show | killall | clean-databases
bd dolt set <key> <value> [--update-config]     # database|host|port|user|data-dir

bd conflicts list
bd conflicts show [<id>] [--table t] [--all-fields]
bd conflicts resolve [<id...>] --ours|--theirs [--all] [--table t]
                     [--no-commit] [--conclude]

bd bootstrap [--dry-run] [--json] [-y/--yes]    # no-op when a database already exists
bd export [-o file] [--all] [--include-infra] [--include-memories] [--scrub]
          [--exclude-owner id]
bd import [file|-] [--dry-run] [--dedup] [--allow-stale] [-i file]
bd backup init <path> | sync | restore [path] [--force] | remove | status
bd restore <id> [--apply] [--json]      # un-compact a bead (different from backup restore)

bd branch [name]
bd vc status | commit [-m msg] [--stdin] | merge <branch> [--strategy ours|theirs]
bd history <id> [--limit n] [--events]  # the id is required
bd diff <from-ref> <to-ref>             # branch names or commit hashes; HEAD~N is rejected

bd events tail [--since <seq>] [--limit n] [--follow] | export [--limit n]
          | prune --before <seq>
bd provenance record --issue <id> --kind <k> --source <s> [--ref r] [--ref-kind k]
bd provenance log <id> [--kind k] | by-ref <ref>

bd federation add-peer <name> <endpoint> [--user u] [--password p]
bd federation list-peers | remove-peer <name>
bd federation sync [--peer p] [--strategy ours|theirs]
bd federation status [--peer p]

bd repo add <path> | list | remove <path> | sync [--verbose]
bd ship <capability> [--force] [--dry-run]

bd serve [--addr IP:PORT] [--auth-token-file f] [--allow-non-loopback]   # server mode
bd connect [url] [--expect-project-id id] [--ca-file f] [--clear] [--force]
bd worktree create <name> [--branch b] | list | info
            | remove <name> [--force] [--merged-into ref]
bd migrate-personal [-y/--yes]          # move your personal planning beads to ~/.beads-planning
```

`bd sync` is one full cycle against the Dolt remote: pull, check for merge
conflicts, recompute `is_blocked`, push (retrying a lost push race up to
`--attempts`). Exit codes: `0` synced or nothing to do, `1` error, `2` merge
conflict (halted, nothing pushed — inspect with `bd conflicts`), `3` retries
exhausted (transient), `4` stuck dirty working set (needs an operator). With
no remote configured it prints "No remote is configured — skipping." and
exits 0, as does `bd dolt push`.

**Git origin as Dolt remote.** `bd init` in a repo that already has a git
`origin` configures that origin as the Dolt remote (check with
`bd dolt remote list`). When the origin is added later, a non-interactive
`bd dolt push` / `bd sync` refuses with "bd will not adopt one without
consent"; `--yes` adopts it, pushes the entire issue history there, and
commits `.beads/config.yaml` (`sync.remote`) to git under your identity.
`--no-adopt` or `BD_NO_REMOTE_ADOPT=1` disables adoption. Treat `--yes` as a
push decision — ask first.

`bd events` reads the durable mutation journal, which is off until
`bd config set events-journal true`. `bd serve` exposes the HTTP API as a
long-lived process and `bd connect` points a workspace at one; neither is an
agent decision.

---

## Health, maintenance, and diagnostics

Detail in `11-troubleshooting.md`.

```bash
bd doctor [path] [--fix] [--dry-run] [-y/--yes] [-i/--interactive] [--deep]
          [--server] [--agent] [--json] [--check artifacts|conventions|pollution|validate]
          [--clean] [--perf] [-o out.json] [--migration pre|post] [--fix-child-parent]
          [--check-health] [-v/--verbose]      # server mode, except as noted below
bd ping [--json]
bd where [--json]                  # which .beads is actually active
bd context [--json]                # backend identity without opening the DB
bd info [--json] [--schema] [--whats-new] [--thanks]
bd version
bd status | bd stats [--no-activity] [--assigned] [--json]

bd lint [<id...>] [-s status] [-t type]
bd preflight [--check] [--fix] [--json] [--skip-lint]   # Go-repo PR checks (go test, golangci-lint, gofmt)
bd orphans [--details] [-f/--fix] [-l label] [--label-any a,b]
bd recompute-blocked [--json]
bd graph check

bd prune --older-than 30d [--pattern glob] [-f/--force] [--dry-run]
bd purge [--older-than 7d] [--pattern glob] [--limit n] [--wisps-plane]
         [-f/--force] [--dry-run]
bd compact [--days 30] [-f/--force] [--dry-run]     # squash old Dolt commits
bd flatten [-f/--force] [--dry-run]                 # squash ALL history (irreversible)
bd gc [--older-than 90] [--skip-decay] [--skip-dolt] [--full] [-f/--force] [--dry-run]
bd admin compact [--stats|--analyze|--apply|--auto|--dolt] [--id x] [--summary f]
bd admin cleanup [--older-than n] [--ephemeral] [--cascade] [-f/--force] [--dry-run]
bd admin reset [--force]                            # server mode

bd migrate [--inspect] [--dry-run] [--yes] [--json] [--update-repo-id]   # reconciles metadata only
bd migrate schema | hooks | issues | sync | legacy-sqlite
bd upgrade status | review | ack
bd rename <old-id> <new-id>
bd rename-prefix <new-prefix> [--dry-run] [--repair]

bd hooks install [--beads] [--shared] | list | uninstall | run <hook>
bd sql "<query>" [--csv] [--json]      # server mode only
bd batch [-f file] [-m msg] [--dry-run]
bd metrics [on|off|example]
bd audit record [...] | label <entry-id> --label good --reason "..."
bd schema                              # JSON Schema for --json / export records
bd rules audit | compact               # audit and merge Claude rules files
```

In embedded mode (the default) `bd doctor` — plain, `--fix`, `--dry-run`,
`--agent`, `--deep` — prints "not yet supported in embedded mode" and exits 0
without checking anything. Only `--check=artifacts`, `--check=conventions`
(lint, stale, orphans; advisory), `--check=pollution` and `--check-health`
run there. For embedded health use `bd where`, `bd ping`,
`bd context --json`, `bd status` and `bd recompute-blocked`.

`bd doctor --fix` never removes child→parent dependencies on its own; that
needs the opt-in `--fix-child-parent`.

`bd migrate schema` (or `BD_ALLOW_MIGRATE=1`) is the consent step that applies
pending schema migrations; bare `bd migrate` only reconciles metadata.
`bd migrate` also has experimental `from-…-to-…` subcommands for switching
between server, shared-server and proxied-server modes.

`bd admin cleanup --cascade`, like `bd delete --cascade`, extends only to
parent-child descendants. `bd hooks install --chain` and `--force` are
accepted no-ops. `bd audit record` writes nothing unless `audit.enabled=true`
or `BD_AUDIT_ENABLED=1`. `bd batch` runs `close`/`update`/`create`/`dep`
lines from stdin or a file in one transaction; any error rolls back the whole
batch.

---

## Setup, context, and help

```bash
bd init [-p prefix] [--non-interactive] [--stealth] [--server] [--remote url]
        [--role maintainer|contributor] [--init-if-missing] [-q]
bd config get <key> | set <key> <value> | set-many | unset <key> | list | show
          | validate | drift | apply
bd prime [--hook-json] [--memories-only] [--no-memories] [--max-memories n]
         [--max-memory-chars n] [--full] [--mcp] [--stealth] [--export]
bd onboard                       # ~10-line snippet for an agent instructions file
bd setup [recipe] [--list] [--check] [--remove] [--global] [--project]
         [--stealth] [--print] [-o path] [--add name path]
bd quickstart
bd help [command] [--all] [--list] [--doc <cmd>] [--docs-root <dir>]
bd completion bash|zsh|fish|powershell
bd init-safety                   # the bd init flag safety contract
bd mail [subcommand] [args...]   # delegates to the orchestrator's mail provider, if one is configured
```

---

## External tracker integrations

All follow the same shape: `sync` (bidirectional by default), plus `pull` /
`push` for specific IDs, `status`, and — except Jira — a discovery or setup
subcommand (`repos`, `projects`, `teams`, `init`/`connect`). Configure via
`bd config set <tracker>.*` or environment variables; every tracker records
`<tracker>.last_sync` for incremental syncs. See `09-configuration.md`.

```bash
bd github sync [--pull-only|--push-only] [--issues a,b] [--parent id]
               [--prefer-newer|--prefer-local|--prefer-github] [--dry-run]
bd github pull <refs...> | push <ids...> | repos | status

bd gitlab sync [--pull-only|--push-only] [--label l] [--milestone m]
               [--type t] [--exclude-type t] [--project id] [--assignee a]
bd gitlab pull | push | projects | status

bd jira sync [--pull|--push] [--create-only] [--project k]
             [--prefer-local|--prefer-jira] [--state open|closed|all]
bd jira pull | push | status

bd linear sync [--pull|--push|--pull-if-stale] [--threshold 20m] [--team ids]
               [--relations] [--milestones] [--type t] [--exclude-type t]
               [--include-ephemeral] [--parent id] [--prefer-local|--prefer-linear]
bd linear pull | push | teams | status

bd ado sync [--pull-only|--push-only] [--area-path p] [--iteration-path p]
            [--types t] [--states s] [--no-create] [--reconcile] [--bootstrap-match]
bd ado pull | push | projects | status

bd notion init --parent <page-id> | connect --url <url>
bd notion sync [--pull|--push] [--create-only] [--issues a,b] [--parent id]
bd notion pull | push | status
```

Migration idiom: configure credentials, then run the sync in the pull
direction (`bd github sync --pull-only`, `bd jira sync --pull`,
`bd linear sync --pull`). Export back out with the push direction, or
`bd export -o issues.jsonl` plus a conversion script for anything else.

---

## Commands you should not reach for as an agent

| Command | Why |
|---|---|
| `bd edit` | Opens `$EDITOR`; blocks forever |
| `bd create-form` | Interactive TUI |
| `bd flatten` | Irreversibly destroys all Dolt history |
| `bd admin reset --force` | Deletes the local workspace |
| `bd init --force` / `--reinit-local` / `--discard-remote` | Destructive re-init; the safety refusals exist for a reason |
| `bd dolt push --force` | Overwrites the team's remote history |
| `bd dolt push --yes` / `bd sync --yes` with no Dolt remote | Adopts the git origin as Dolt remote, publishes the whole issue history there, and commits `.beads/config.yaml` |
| `bd unclaim --force` / `bd assign --force` / `bd reclaim --any-replica` | Takes work from an actor whose claim may still be live |
| `bd serve` / `bd connect` | Starts a long-lived API server / rewires the workspace backend |
| `bd sql` with DML | Bypasses the storage layer and is not journaled |
| `bd metrics on/off` | A user preference, not an agent decision |

Ask the user before running any of these.
