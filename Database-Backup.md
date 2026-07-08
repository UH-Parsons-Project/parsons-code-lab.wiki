## Overview
 
Production database backups run automatically every night via an OpenShift `CronJob`, dumping the PostgreSQL database to a `PersistentVolumeClaim` (PVC) using `pg_dump`. Old backups are pruned automatically after 14 days.
 
This is separate from the [Continuous Deployment Pipeline](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Deployment-to-OpenShift) — it runs on its own independent nightly schedule and isn't tied to code pushes or releases.
 
## Schedule & Retention
 
| Setting | Value |
|---|---|
| Schedule | `0 3 * * *` (3:00 AM, cluster's timezone — typically UTC unless `timeZone` is set) |
| Retention | 14 days (older `.dump` files are auto-deleted) |
| Concurrency | `Forbid` — won't overlap if a previous run is still going |
| Retries | Up to 2 attempts per run (`backoffLimit: 2`) |
| Job history kept | Last 3 successful + 3 failed Job records |
 
## Where It Lives
 
| Item | Value |
|---|---|
| Manifests | `manifest/production/backup/cronjob-backup.yaml`, `manifest/production/backup/pvc-backup.yaml` |
| Namespace | `timed-parsons` |
| CronJob name | `parsons-db-nightly-backup` |
| PVC name | `parsons-db-backup-pvc` (20Gi, `thin-csi` storage class) |
| Backup file location | `/backups/parsons_<timestamp>.dump` inside the container (custom `pg_dump -F c` format, restorable with `pg_restore`) |
 
## How It Authenticates
 
The backup Job reuses the app's existing `database-credentials` Secret (the same one used by the Deployment and migration Job) rather than requiring its own separate secret.
 
> **Gotcha:** the app's `DATABASE_URL` is formatted for SQLAlchemy/asyncpg (e.g. `postgresql+asyncpg://user:pass@host:5432/db?ssl=require`), but `pg_dump`/libpq doesn't understand the `+asyncpg` driver suffix or the `ssl=` query param. The CronJob's script transforms the URL before use:
> 1. Strips `+asyncpg` (or any `+driver`) → `postgresql://...`
> 2. Renames the `ssl` query param → `sslmode` (`ssl=true` → `sslmode=require`, `ssl=false` → `sslmode=disable`, otherwise passed through as-is, e.g. `ssl=require` → `sslmode=require`)
>
> If the DB URL format ever changes, this transform in `cronjob-backup.yaml` may need revisiting.
 
## Manually Triggering a Backup
 
Useful for testing or getting an on-demand backup before a risky change:
 
```bash
oc create job --from=cronjob/parsons-db-nightly-backup manual-backup-<date> -n timed-parsons
oc logs -f job/manual-backup-<date> -n timed-parsons
```
 
Delete the one-off Job when done (it won't auto-clean unless it's a scheduled run):
 
```bash
oc delete job manual-backup-<date> -n timed-parsons
```
 
## TODO 

Add info about checking and accessing backups