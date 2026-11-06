# Beads task tracking

Beads is the project work queue. [The backlog entry point](../plans/backlog.md)
is not a second status list. Plans and evidence remain in Markdown. A queue
entry or `ready` output does not approve implementation.

## Select the store

Canonical store after Lead activation:
`/home/hsa/projects/language_app/.beads`. Prefix/database: `la`; embedded mode.
No server is needed. During preparation only, use
`/home/hsa/projects/language_app-beads-migration/.beads`.

Always set `BEADS_DIR` for each command, including the first init, configuration,
backup and restore. A native jj workspace can resolve the Git common primary
root. Cwd and `-C` alone are not safe selectors. Do not set this path globally.
Clear inherited Beads database/server overrides. Check `where` before writes.
Use the canonical store from all code workspaces; do not initialize one per
workspace.

After activation, these commands work in Fish:

```text
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox where --json
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox list --all --limit 0
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox list --status deferred --limit 0
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox ready
```

Source groups are preserved by `later` and `idea` labels, with original tags.
All imported work is deferred, P2, unclaimed and not approved for execution.
Source order, wording, links and linked follow-ups remain in descriptions and
metadata. No task dependencies were invented.

For specifically approved work, replace `SESSION` and `TASK-ID`:

```text
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox --actor SESSION update TASK-ID --claim
```

If the claim fails, stop and inspect ownership. The same actor closes the task
with a reason and evidence link. Embedded mode permits one writer at a time.
Wait and retry on lock errors. Never remove or bypass locks.

## Backup and recovery

Native local backup: `/home/hsa/.local/share/beads-backups/language_app`.
After activation:

```text
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox backup sync
env BEADS_DIR=/home/hsa/projects/language_app/.beads bd --sandbox backup status
```

This is same-PC recovery, not protection against machine or disk loss. JSONL is
an interchange format, not a full backup. Native backup preserves database
history and working state. Automatic backup, backup Git pushes and Dolt
auto-push are off; metrics are off. No task publication is approved or tested.

For a restore test, create and enter a new disposable directory. Set `BEADS_DIR`
to its own `.beads` path for every command. Initialize with `bd --sandbox init
--non-interactive --skip-hooks --skip-agents --prefix la`. Verify `where`, then
run `bd --sandbox backup restore --force
/home/hsa/.local/share/beads-backups/language_app` with that explicit override.
Restore replaces the destination database. Never test it on the working store.
Compare complete exports and representative `bd history TASK-ID --json`; verify
that the restored store has a separate path and no redirect.

## Files and activation

Track `.beads/config.yaml`, `metadata.json`, `.gitignore` and `README.md`.
Do not track native `embeddeddolt/`, credentials, locks, `.local_version`, local
backup configuration/state or JSONL sidecars. A jj code change does not preserve
the ignored live database.

Lead owns integration and canonical activation. Recheck the primary source and
stop queue writers before activation. Preserve the entire prepared `.beads`
directory, including ignored native history and backup configuration. Do not
overwrite existing canonical data. Check canonical path, all complete records,
history, ready/deferred sets, backup destination and a new disposable restore.
Keep central coordination task `aw-3kd.2` open until combined checks pass.

Initialization automatically configured a task Dolt `origin` from the existing
Git remote. That generated task remote and `sync.remote` setting were removed.
Git remotes were not changed. No task data was pushed. Only native local backup
is configured. Hooks and generated agent integrations were skipped.

See [migration evidence](background/beads-migration-2026-11-06.md).
