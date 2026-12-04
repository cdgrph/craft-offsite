# Restore & Disaster Recovery

## Everyday restore (same environment)

1. Find the run you want:

   ```bash
   php craft offsite/list
   ```

2. **Dry-run first** (default — nothing is touched):

   ```bash
   php craft offsite/restore/db 20260712-030000-Ab3dEf
   ```

   This prints the restore plan and the preflight checks:

   | Check | Meaning of a MISMATCH |
   |---|---|
   | site UID matches | The backup came from a *different Craft install* |
   | Craft version matches | Version drift since the backup was taken |
   | schema version matches | Migrations ran since the backup — plan to run `craft migrate/all` after restoring |
   | DB driver matches | Backup is mysql but this env is pgsql (or vice versa) — do not force this one |

   Restoring also refuses to start when the *currently configured* `backupCommandFormat` is `tar`/`directory` (or `custom` on Craft < 5.2): the pre-restore rollback dump would then be taken in a format the automatic rollback cannot dispatch, so Offsite aborts before touching anything. Before the dry-run report, Offsite likewise refuses when `backupCommand` or `restoreCommand` is disabled (`false`), or when a `restoreCommand` override would break the pg_restore dispatch for the backup or the predicted rollback dump. Other overrides (such as a plain-output `backupCommand` string) only surface at execute time, after the rollback dump's content check — a red line in dry-run therefore means the restore cannot run in this environment at all.

3. Execute:

   ```bash
   php craft offsite/restore/db 20260712-030000-Ab3dEf --execute
   ```

   What happens, in order: the archive is downloaded and its **SHA-256 verified against the catalog**, the zip's CRC is checked, the dump is sanity-checked against its recorded format (plain SQL or pg_dump custom archive) — only after all of that does anything destructive begin. Maintenance mode is enabled, a **pre-restore dump** of the current database is taken as a rollback point and checked the same way as a backup run's dump (for plain SQL, including the completion marker — see [Dump content checks](setup.md#dump-content-checks)), the import runs (via `pg_restore` for custom-format backups), caches are flushed, and the schema version is compared against the catalog entry.

   > **Required**: block external traffic at the web-server/load-balancer level while restoring. Craft stores the maintenance flag in the database itself, so the flag is briefly overwritten by the imported data during the import (the same limitation applies to Craft's own `db/restore`). Offsite re-enables the flag immediately after the import, but external blocking is the only complete guarantee against serving a partially-imported database.

   Flags: `--force` skips the confirmation and preflight-mismatch stop (non-interactive use); `--skip-queue-check` proceeds without the queue check: stop your queue workers first. The check stops a restore while queue jobs are reserved, and also when the configured queue driver cannot report reserved jobs (for example, a Redis queue).

## Rollback

If the import itself fails, Offsite automatically restores the pre-restore dump, dispatching `pg_restore` or `psql` according to the rollback file's actual content. If you need to roll back *after* a successful restore, the pre-restore dump path was printed at the end of the run (kept under `storage/runtime/offsite/work/`). The file is named after the *configured* format at restore time (`.sql` / `.dump`), but a `backupCommand` override can diverge the actual content from that name. Offsite's own rollback dispatch always sniffs the content; Craft's `db/restore` command does not reliably do so (its MIME sniff falls back to the file extension for `application/octet-stream` data, which is exactly what a custom archive sniffs as) — if the extension looks wrong for the content, pass the format explicitly:

```bash
php craft db/restore --format=custom storage/runtime/offsite/work/pre-restore-20260712143000.sql
```

(The `--format` flag requires Craft 5.2+. On Craft 5.0/5.1 this mismatch can only arise from a `backupCommand` override (string or Closure), and those versions have no restore-format control at all — run `pg_restore` against the file directly.)

## Disaster recovery runbook (new server, nothing local)

Offsite backs up your **database**. A full recovery also needs your codebase (Git), `composer.lock`, project config (`config/project/`), and `.env` values — keep those in your repo / secret manager.

1. Provision the server (PHP, DB engine, web server) and deploy the codebase from Git.
2. `composer install` — this installs Craft *and* Offsite at the locked versions.
3. Restore your `.env` (DB credentials, `OFFSITE_*` variables) from your secret store.
4. Create the (empty) database and run `php craft install` **or** import any local seed — the restore will overwrite it entirely.
5. Install the plugin so the console commands exist: `php craft plugin/install offsite`.
6. Point Offsite at the same bucket with the same `config/offsite.php`. The remote catalog is the source of truth, so:

   ```bash
   php craft offsite/list                      # reads the remote catalog — your backups are all here
   php craft offsite/restore/db <runId>        # dry-run: expect a site-UID MISMATCH (new install)
   php craft offsite/restore/db <runId> --execute --force
   php craft migrate/all && php craft up       # if schema versions differed
   ```

7. Verify the site, then run one fresh backup to confirm the pipeline works end-to-end: `php craft offsite/backup/db`.

Practice this runbook before you need it. A backup you have never restored is a hope, not a backup.
