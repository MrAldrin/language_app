# Beads migration evidence: 6 November 2026

Status: reviewed migration integrated; canonical activation and combined checks
passed. Beads is the live queue. Coordination: `aw-3kd.2` in agent-workflows.
This file is evidence, not another task queue.

## Ownership and source

Conductor `01a1b145-c9cc-75bb-93f2-3606ddac42f2`, effective
`openai/gpt-6.1-sol`, reasoning `low`; Zellij `pc-home`, pane `119`.
Lead `01a1a6fd` created and owns native jj workspace `beads-migration`,
`/home/hsa/projects/language_app-beads-migration`. Preparation uses change
`ytuupvmw`, parent primary `yumroyum` / `d6949f0c`. Lead owns integration,
canonical activation and entry-workspace cleanup. No child editing workspace
was created. No implementation task was selected.

Primary source revision: change `yumroyumonylruwskzuvmppwmtmylzqm`, commit
`d6949f0c6a51fac386296321f703f38581fc26c1`.

| Source | SHA-256 |
| --- | --- |
| `plans/backlog.md` | `5d7395a1988cd107d8a114d7aa784a58086d3ac3cc720ef4f36b2755556dba87` |
| `plans/sentence_builder_cleanup_backlog.md` | `6996203074f3fa7c39f57631552c489b73487ef8dd926e73340252da7f9d6919` |
| Original `AGENTS.md` | `7f0f612316444109551d04f0634314db3f21ebc5b3df9131c389c8693732bdf6` |

No `.memory/`, prior Beads store or existing named native backup was found.
Primary was clean before preparation and after import, with no store or root
gate at those checks. Lead rechecked the frozen source before integration and
then installed the complete canonical store as recorded below.

## Source coverage and deduplication

All ten top-level source bullets retain their original wording, links, group,
order and tags. All are deferred, neutral P2 and unclaimed. Ready is empty;
there are no dependency edges. No numeric source priority was inferred.

| Group | Ordinal | Import ID | Subject |
| --- | --- | --- | --- |
| Later | 1 | `la-9im` | Meaning preservation and distractor-count follow-ups |
| Later | 2 | `la-5dm` | Retained audit evidence and historical plans |
| Ideas | 1 | `la-uny` | Question-review workflow |
| Ideas | 2 | `la-3pe` | Reviewed generation examples |
| Ideas | 3 | `la-vpi` | Extract exercise and validation logic |
| Ideas | 4 | `la-1fh` | Conditional stack/backend reconsideration |
| Ideas | 5 | `la-j5n` | Automated exercise tests |
| Ideas | 6 | `la-9tq` | Existing Ruff diagnostics and formatting |
| Ideas | 7 | `la-5xk` | Export-helper failure and stale assets |
| Ideas | 8 | `la-9so` | Disabled lexical heuristic reassessment |

The linked cleanup file explicitly provides detail, not another priority list.
Lead confirmed this mapping before import:

- Remaining work bullets 1–4 belong to `la-9im`: German question 33 across
  three pairs; Norwegian question 33 in `nl_no`; remaining accepted alternatives;
  and distractor-count compliance. Exact original text is in its description.
- The complete Related content follow-up paragraph also belongs to `la-9im`.
  Word-translation and cloze review remains unverified future work requiring
  separate approval. No dataset certification or execution approval was added.
- Remaining work bullet 5 maps to existing lexical Idea `la-9so`. The two records
  contain textual source cross-references, not dependency edges.
- The final unchecked progress item summarizes those same unfinished follow-ups.
  It is not an eleventh task. Completed checklist items and historical report
  checks were not imported as tasks.

Metadata preserves exact source Markdown, group context, source revision/hash,
ordinal, full linked Remaining work, Related content and progress sections,
coverage keys and the mapping decision. Stable external references combine
source group, ordinal and a wording-hash prefix. Full descriptions retain
approval limits and linked detail; original links are repository-relative and
may need the repository browser rather than a generic Beads viewer.

## Setup and verification

Beads 1.3.4, embedded mode, database/prefix `la`. No ambient Beads overrides
were found. The first init used explicit
`BEADS_DIR=/home/hsa/projects/language_app-beads-migration/.beads`, with
`--sandbox init --non-interactive --skip-hooks --skip-agents --prefix la`.
`where --json` confirmed the isolated path before any issue write. No primary
artifacts appeared. Init reported a failed Git commit attempt and left exactly
five expected setup/ignore paths in the underlying Git index. No manual Git
commit was used. jj manages the generated setup files; the index was not reset.

Init automatically added a task Dolt `origin` and `sync.remote` from the existing
Git remote. Both generated task settings were removed. Git remotes `origin`
and `dev-env` were unchanged; no task data or code was pushed. Task remote list
is empty. Only local native backup is configured. Automatic backup, backup Git
pushes and Dolt auto-push are false. Metrics are off. No server, service,
installation, hook or generated agent integration was added.

Mechanical verification compared all ten complete imported records against the
manifest: descriptions, metadata, titles, labels, stable references, P2,
deferred status, empty ownership/comments/dependencies and exact CLI sets.
Ready is empty; deferred is exactly all ten mapped IDs.

Native backup sync passed at
`/home/hsa/.local/share/beads-backups/language_app`. Disposable restore
`/tmp/la-beads-restore.dG0jo8/.beads` was separately initialized with its own
explicit path. `backup restore --force` replaced only that disposable database.
Restored `where` confirmed a separate embedded path without redirection.
All ten complete exports and full `la-9im` history matched exactly. This is
same-PC recovery, not disk-loss protection or remote recovery.

Retained local evidence: `/tmp/la-beads-migration-evidence/` contains original
source snapshots/hashes, `manifest.json`, import/verification scripts,
`export.jsonl`, `restored.jsonl`, both representative histories,
`verification.json`, `restore-verification.json` and `restore-path`.
The disposable restore and native backup remain retained. Preserve needed
artifacts before temporary-directory cleanup.

Prepared store inventory: tracked `.gitignore`, `README.md`, `config.yaml`,
`metadata.json`; ignored native `embeddeddolt/` including complete `.dolt`
history and working state, `embeddeddolt.gate.lock`, `.local_version`,
`dolt-backup.json`, `dolt-backup-state.json`, `backup/` (local automatic-backup
archive/state), `backup.lock`, and `last-touched`. Root `.beads.gate.lock` is
runtime-only. No lock should be removed to bypass access coordination.
The whole `.beads` directory is required for relocation, not just tracked files.

## Review and completed activation

Read-only mapping scout `9669797a-bd68-484a-bed6-88250a21903f` uses fresh
context; fleet metadata verified effective `openai/gpt-6-luna`, reasoning
`xhigh`. It completed and confirmed the ten-task mapping, with no edit workspace.
Its report is retained at
`/home/hsa/.pi/agent/sessions/--home-hsa-projects-language_app-beads-migration--/subagent-artifacts/outputs/9669797a-bd68-484a-bed6-88250a21903f/context.md`.

Fresh-context final file/content reviewer `5d077be6-c2a1-4fff-b4a2-b74f2bf0032d`
was fleet-verified as `openai/gpt-6-luna:xhigh`. It found no content, mapping or
setup defect. Its raw verdict was BLOCK because its file-only profile could
not run required live CLI checks. The raw review is retained at
`/home/hsa/.pi/agent/sessions/--home-hsa-projects-language_app-beads-migration--/subagent-artifacts/5d077be6-c2a1-4fff-b4a2-b74f2bf0032d_reviewer_output.md`.

A separate fresh-context command-capable audit
`3641c40b-57b7-4ba8-8780-1e312db816b5`, fleet-verified as
`claude-code/claude-haiku-5-5:max`, passed every required live check: explicit
path; complete export versus manifest, prepared and restored exports; empty
ready set; all ten deferred/P2/unclaimed records; no edges/comments/remotes;
representative history equality; exact jj base/change; unchanged primary source
hashes, clean primary and absent primary store/gate. It also checked the actual
pointer, instructions, guide and ignored native paths. It did not rerun mutating
backup/restore. Its raw verdict was BLOCK only on a generic empty-Git-index gate;
it also questioned the ignored execution root lock. Raw audit:
`/home/hsa/.pi/agent/sessions/--home-hsa-projects-language_app-beads-migration--/subagent-artifacts/3641c40b-57b7-4ba8-8780-1e312db816b5_worker_output.md`.

Lead adjudicated those extra gates on 6 November after inspecting the raw audit
and jj/index/ignore/primary state. The frozen brief and jj workflow do not require
an empty underlying Git index. All five staged paths are expected setup/ignore
files, not unrelated or runtime data. The ignored execution root gate is expected
coordination state. Neither index nor lock was altered. Thus content/file
inspection and every required live check passed; neither raw reviewer verdict
is represented as PASS. No further runtime audit was required by Lead.

Parent checks passed primary source hashes, new-document relative links and jj
added-line whitespace. No broad application checks were run for this local
store/documentation change. All three bounded children completed; none remains
a writer. No child editing workspace was created or removed.

Lead integrated reviewed change `ytuupvmwosltmssstxzpuxovwptxmztl` /
`4b43eba5d2ba95105abac34271e4e329678535d5` into primary, leaving clean empty
`qsowynwq` / `9d557b7b` before this factual closeout. Writers were stopped for
the handoff. The entire prepared store was copied; all 22 store-file checksums
and the root gate checksum matched. Canonical directory permissions are `700`.
The sole authoritative store is now `/home/hsa/projects/language_app/.beads`;
explicit canonical `where` confirmed the embedded `la` database there.

Lead verified all ten complete canonical exports equal preparation and a new
independent native restore at `/tmp/beads-la-canonical-restore.HFdbz9/.beads`.
Full `la-9im` history also matches exactly. Ready remains empty; all ten records
remain deferred, P2 and unclaimed, with no edges or comments. Native backup
synced at 14:51:37 UTC to
`/home/hsa/.local/share/beads-backups/language_app`. Task remotes remain absent;
automatic backup and auto-push remain false. Bookmarks were identical before
and after activation; no publication occurred. Primary was clean after checks.

Combined evidence and comparison outputs are retained at
`/tmp/beads-la-activation.V5ATQ1/`, including `verification.json`. Conductor read
that report and independently confirmed canonical `where`, empty ready output
and clean primary `qsowynwq` before this factual-only closeout. Only this evidence
file was authorized for the primary closeout write.

Original execution workspace/store remains frozen as a non-authoritative
preparation copy, retained for the interactive cwd. Both disposable restore
stores, local comparison evidence, native backup and full relocation manifest
`/tmp/la-beads-migration-evidence/store-file-manifest.json` remain retained.
No workspace, store, lock or index was removed or altered for cleanup. Lead owns
entry-workspace lifecycle; all bounded children completed. Combined checks and
artifact preservation passed, permitting the Conductor to close `aw-3kd.2`.

See [the operating guide](../beads.md).
