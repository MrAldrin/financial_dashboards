# Local Beads migration: verified closeout

Verified on **7 November 2026 (UTC)**. This is a dated migration record, not a
second live task queue. Query Beads for current task state.

## Delivered result

The canonical local store is active at
`/home/hsa/projects/financial_dashboards/.beads`, with prefix `fd`. All same-repository
jj workspaces must select that primary store explicitly. See the
[task-tracking guide](../beads.md) for routing, privacy and recovery commands.

The import and verification snapshot contains **one open task**, `fd-review`:
Human review of the wealth-tax dashboard. It is unassigned, with no parent or
edges. P2 is an administrative migration default, not a numeric source priority.
Human responsibility was not converted into blocked status.

The five review decisions remain together. The source reports cold-disconnected
startup as unsupported; whether it is required before deployment remains a human
decision. This migration does not accept or waive that gap. Human acceptance is
not integration, publication or deployment permission.

## Source reconciliation and preservation

- Four duplicate agenda spans were retained verbatim in task metadata, with their
  source paths and original hashes. They came from the root README, two plan-index
  locations and the review packet's final progress item.
- All five decision texts and the four retained-idea bullets were preserved.
  Optional ideas are review context, not another execution backlog.
- T0–T8 completion/skipping records, completed cleanup, tests and screenshots remain
  history. They were not imported as pending tasks or rerun during this migration.
- Unresolved legal detail, empirical population profiles and national ownership
  mapping remain evidence gaps or excluded ambitions. They were not marked done,
  certified, or authorized for implementation.
- Thirteen original source/document snapshots and hashes are retained outside the
  removable workspace. Eight of those source files stayed unchanged. The other
  five received only tracking/ignore/navigation changes; substantive review
  questions, evidence and limitations remain in their source documents.
- The known tracked `build.py` source symlink was left unchanged and not executed.
  Native/runtime artifact audits are separate from that source symlink.

## Review and native verification

| Gate | Observed result |
| --- | --- |
| First-start privacy | Private runtime and temporary roots, `umask 077`, UID 1000, owned directories `700`, files `600`, no native/runtime symlinks, and Pi artifact/ancestry audits |
| Child-read guard | Pi subagents doctor passed; fresh Luna/xhigh synthetic canary returned the marker with zero observed tool calls |
| Independent source reconciliation | Fresh Luna/xhigh review supported one human-review agenda and source-linked context |
| First final review | Luna/xhigh read the fixed helper and executed it once in memory; **FAIL**, caused by the validator's Boolean-to-text case comparison |
| Fresh escalated retry | Claude Haiku 5.5/max read the corrected helper and executed it once in memory; **PASS**, exit 0; original FAIL/helper/manifest retained |
| External preparation recovery | Full native backup and a new, separately initialized, verified-zero-count restore; 61 captures per store, including location checks |
| Lead canonical activation/recovery | Exact reviewed change and whole native store/root gate activated without overwrite; new canonical backup and new initialized-empty restore passed; 60 complete comparable outputs per store, with location checks separate |
| Direct independent Conductor check | Nine read-only native commands: canonical location, complete export and seven setting getters; all ten reviewed-file hashes matched, and the saved canonical/restore proof matched the frozen outputs |

A separate Lead check of saved receipts also passed exact exit-code and full-stderr
comparison for all 61 captures per canonical/restore store, including the separately
path-checked location receipt. It ran no new native query and did not replace the
60 complete comparable stdout-payload checks.

The native proof includes all 32 relevant tables, complete issue fields and
metadata, views, priority/ownership/edges, unlimited histories and events, journal,
provenance, branches, remotes and the complete recorded Dolt log. Embedded `bd sql`
was unsupported. The authorized writer captured full SELECT/log results; the
reviewer did not invoke standalone Dolt. Every native writer command had a retained
owned-mode correction receipt. The canonical phase recorded eight corrections.

The observed row counts were journal **0**, provenance **0**, sequence **1** and
events **1**. Empty tables are not independent proof that no mutation occurred.
The empty remotes receipt was exactly `{}`, with exit 0 and empty stderr.

The raw retry prose miscounted sources as 11/6 and repeated an empty-sequence/events
phrase. It is retained unchanged. The manifest, executed helper, guide and parent
reconciliation establish the actual **13/8** source counts and row counts above.
The retry changed only the validator's Boolean text normalization and diagnostic;
reviewed source and five proof inputs did not change.

The direct check also retained a small checker failure: `backup.enabled` returned
native JSON Boolean `false`, not a string. The checker reused its first five
receipts and ran only the four remaining getters. The total remained nine read-only
commands, with no replay, new restore, reimport or data repair.

## Configuration and recovery limits

All seven exact local privacy/automatic-action keys were preseeded before native
initialization and checked through known-key getters. No metrics setter was used.
Effective `metrics.disabled: true` has global provenance at
`/home/hsa/.config/bd/config.yaml`; the local literal is not a portable privacy
guarantee. The canonical activation and direct-check evidence show that global
file's hash, modification time and inode unchanged during those phases.

This proves the recorded **same-machine** native recovery paths, not independent
off-machine durability. JSONL alone is not a native backup. A clone or code push
does not restore the ignored database; an independent clone needs its own restore,
not an override back to this primary store.

Retained backup destinations:

- Operational: `/home/hsa/.local/share/beads-backups/financial_dashboards/native`
- New canonical proof backup:
  `/home/hsa/.local/share/beads-backups/financial_dashboards/canonical-activation-native`

## Changes and retained evidence

Reviewed tracking change:
`szomosoupxuttmrrqqzzsmlpypqrplrt` /
`2ed8ae4462bb81391dc6ef558a5a299e1f833a24`.

Lead advanced only the local checkout to its reviewed tracking child. No product
merge, bookmark move, push, deployment, application execution, source-data change,
financial/tax certification or human-acceptance waiver was performed by this
migration. `dev` and `main` remain user-managed and unchanged.

Protected evidence is retained under
`/home/hsa/.local/share/beads-migration-runtimes/financial_dashboards/preparation/`:

- `activation-packet.json`, whole-native and companion manifests, exact reviewed
  file copies, original sources and final import/proposal;
- complete stage/restore captures, command argv/exit/full stdout/stderr, mode
  receipts and failed receipts;
- `review-first-FAIL.md`, `review-retry-PASS.md`, full raw review sessions,
  original/corrected helpers and `parent-review-reconciliation.json`;
- `canonical-evidence/verification.json` and all canonical/recovery receipts;
- `lead-global-config-check.json`, `lead-stderr-comparison.json` and
  `direct-canonical-check/verification.json`.

Canonical proof SHA-256:
`87cc68bf1ccddfe8c014feb2c0b3caee8b040f8bb5c5178cca978977dccb7f22`.
Direct-check summary SHA-256:
`10a6c800ff7e51ee479f99f64f8257dd6c55b2e31a92ccf3a6f4eeba815a110c`.

All five bounded children reached observed terminal state. No child workspace was
created. Lead owns the entry workspace and migration-tab lifecycle. Native data,
backups, evidence, failed receipts and user resources are retained. This report does
not claim workspace/tab cleanup or central coordination closure before Lead has
completed those steps.
