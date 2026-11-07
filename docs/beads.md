# Local Beads task tracking

## Authority and workspace routing

Unfinished local task status uses the sole native Beads store at
`/home/hsa/projects/financial_dashboards/.beads`. It is intentionally local-only
and is not source code. Query this store for current task state. The
[verified migration closeout](background/beads-migration-2026-11-06.md)
records activation and recovery evidence. External preparation alone
does not establish canonical-store activation.

Every `jj` workspace for this same repository must explicitly select that one store
and the primary repository context. Do not let Beads discover a store from the
workspace directory, and do not create per-workspace queues. In fish, for example:

```fish
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly where
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly list
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly show fd-review
```

`where` confirms the selected store. Use `--readonly` for location checks and
queries; omit it only for a deliberately authorized issue update. Keep the explicit
`BEADS_DIR`, primary `-C`, and `--sandbox` on every command. `--sandbox` prevents
Dolt auto-push; it does not turn an intentional write into a read-only operation.
Do not configure task remotes, run task sync, move bookmarks, or infer integration
or deployment authority from task state.

Plans remain durable sources for decisions, evidence, and history. Their progress
notes are not another live queue. The review packet remains the substantive source
for the human decisions; Beads carries only the current tracking state.

## Import snapshot, not a second queue

This is the dated source-to-record import snapshot, not a live status table.
Query Beads rather than treating this table as current status.

| Snapshot date | Source agenda | Imported Bead | Snapshot status | Priority and graph |
| --- | --- | --- | --- | --- |
| 2026-11-07 | `plans/wealth_tax_human_review.md` | `fd-review` — Human review of the wealth-tax dashboard | Open; pending human acceptance at this snapshot | P2 administrative migration default; unassigned; no parent, dependency, or other edges |

The import maps one review agenda, not five tasks. The five decisions remain in
the review packet and the Bead description. The unresolved cold-disconnected
startup question is not accepted or waived by this migration. Human responsibility
does not automatically mean blocked, and no agent should close or block the review
by inference. A real human decision should be reflected in the live Bead; the table
above does not imply that review is pending forever.

Completed T0–T8 (including explicitly skipped work), completed cleanup, and historic
checks are history, not unfinished tasks. Optional ideas in the [plan index](../plans/README.md)
remain source-linked context, not a second execution backlog. P2 is the import
default, not a source numeric urgency. Do not invent due dates, owners, claims,
parentage, or dependencies.
No product work, human-acceptance waiver, integration, publishing, or deployment is
authorized by this tracking migration.

## Private runtime and configuration guard

For a migration or recovery operator starting a private Pi child, prepare the
private runtime and temporary directories first. Before starting Pi, set
`PI_SUBAGENTS_TEMP_ROOT=/home/hsa/.local/share/beads-migration-runtimes/financial_dashboards/runtime`,
`TMPDIR=/home/hsa/.local/share/beads-migration-runtimes/financial_dashboards/tmp`,
and `umask 077`; for example, in fish:

```fish
umask 077
env PI_SUBAGENTS_TEMP_ROOT=/home/hsa/.local/share/beads-migration-runtimes/financial_dashboards/runtime TMPDIR=/home/hsa/.local/share/beads-migration-runtimes/financial_dashboards/tmp pi
```

Before any private child reads private material, verify there is no symlink in the
private path ancestry, owned directories are UID 1000 and mode `700`, owned files
are mode `600`, and Pi artifacts have been audited. Run the Pi subagents doctor
and an explicit fresh Luna/xhigh synthetic canary with observed zero tool calls
before those reads. Do not install tools or change global/profile settings.

Before first native initialization, preseed the private local `.beads/config.yaml`
with exactly these seven keys and values:

```yaml
dolt.local-only: true
dolt.auto-push: false
backup.enabled: false
backup.git-push: false
export.auto: false
export.git-add: false
metrics.disabled: true
```

Use read-only `bd config get <key>` getters individually for these known keys,
with the explicit store and repository context above; use `--json` when checking
provenance. For example, query each key separately:

```fish
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get dolt.local-only
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get dolt.auto-push
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get backup.enabled
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get backup.git-push
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get export.auto
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get export.git-add
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly config get --json metrics.disabled
```

Do not use a full location-dependent config dump to claim effective settings.
**Never run `bd config set metrics.disabled` or a `config set-many` that
includes it:** that setter writes GLOBAL state even when a store is selected. The
preparation's read-only `bd config get --json metrics.disabled` returned `true`
with `GLOBAL` provenance at `/home/hsa/.config/bd/config.yaml`, meaning metrics are
disabled by that global setting in that environment. This is not portable to another
machine; the local YAML entry is not a privacy guarantee. Treat the effective
metrics source as environment-specific and do not change it here. Stop and report
an unexpected global write; do not attempt a repair or rollback.

## Native backup and recovery

The operational backup destination is
`/home/hsa/.local/share/beads-backups/financial_dashboards/native`. These are the
actual Beads backup verbs; run them only for an authorized operation, with the
canonical store explicitly selected:

```fish
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox backup init /home/hsa/.local/share/beads-backups/financial_dashboards/native
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox backup sync
env BEADS_DIR=/home/hsa/projects/financial_dashboards/.beads NO_COLOR=1 bd -C /home/hsa/projects/financial_dashboards --sandbox --readonly backup status
```

`backup.enabled: false` prevents automatic backup; it does not replace an
intentional, manually requested `backup sync`. Keep backups outside the removable
checkout. Keep original source snapshots and private migration evidence outside
the removable checkout as well. `bd export` JSONL is an issue interchange format,
not a full native recovery backup.

A clone or code push does **not** restore the ignored `.beads` database. An
independent clone needs its own private restore destination; never point its
`BEADS_DIR` back at the existing primary store. For recovery, first create a new,
separate, private native root with no existing native database. Preseed its config
with the seven settings above. This example uses `/private/new-native-root` as both
working directory and store context. For an independent clone, replace that root
with the clone's own primary directory and `.beads` path throughout; never reuse
the old primary override. With the intended new `BEADS_DIR` explicit and no `-C`
until initialization:

```fish
cd /private/new-native-root
env BEADS_DIR=/private/new-native-root/.beads bd --sandbox init --non-interactive --skip-hooks --skip-agents --prefix fd
```

After initialization, use an explicit `-C` for that same initialized root and verify
`where` resolves to the new root and `count` is zero before restoring. Only then,
with the same explicit `BEADS_DIR` and `-C`, use the full native backup path:

```fish
env BEADS_DIR=/private/new-native-root/.beads bd -C /private/new-native-root --sandbox --readonly where
env BEADS_DIR=/private/new-native-root/.beads bd -C /private/new-native-root --sandbox --readonly count
env BEADS_DIR=/private/new-native-root/.beads bd -C /private/new-native-root --sandbox backup restore --force /home/hsa/.local/share/beads-backups/financial_dashboards/native
```

`--force` replaces the selected destination with backup contents. Use it only for
the newly initialized, independently verified-empty restore destination; never use
it against an existing primary or any store containing data.

A recovery proof must compare the full relevant state, not only issue JSONL:
canonical issue fields and metadata, views, claims, priority, ownership and edges;
all available/unlimited issue histories, events, journal and provenance; relevant
tables, branches, remotes, and the complete recorded Dolt log. Record bounded
location-dependent skips and reasons. A same-machine restore proves only that
controlled same-machine recovery path, not off-machine durability. The completed
preparation/recovery comparison passed for its external stage and a separately
initialized zero-count restore root: 61 full captures per store, all 32 tables, and
unlimited history/events. Embedded `bd sql` was unsupported, so the authorized
writer used full SELECT/log captures and persisted owned-mode corrections after
every command. There is no `bd journal` subcommand; the captured
`bd_events_journal` and `provenance_events` tables were empty; `bd_events_seq`
and `events` each contained one row. Empty journal/provenance tables do not
independently prove an absence of mutations. These are preparation
mechanics/results, not canonical-store activation evidence; the later closeout must
establish activation separately.

The reviewer must not invoke standalone Dolt. If the authorized writer needs
SELECT/log access because Beads cannot expose a comparison, persist the owned-mode
corrections after every such command before any further assertion.
