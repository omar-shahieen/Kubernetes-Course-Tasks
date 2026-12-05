# Task 3 Submission

## What Was Implemented

- Packaged the app, MySQL source/read replicas, storage, Ingress, and NetworkPolicy in the `webapp-stack` Helm chart.
- Configured the app to write to `mysql-write` and read from `mysql-read`.
- Added namespace-scoped developer RBAC and cluster-scoped PV permissions.
- Ensured the MySQL init script is sourced by the official entrypoint by copying it with mode `0644`. Without this, the script ran as a subprocess and could not call the entrypoint helper functions.
- Kept runtime passwords out of chart defaults. Supply non-empty `mysql.auth.password`, `mysql.auth.appPassword`, and `mysql.auth.replicationPassword` through a local, untracked values file when installing.

## Verification

All 15 checks in the Task 3 verification table passed:

| Check | Result |
|---|---|
| Identity and RBAC | `dev-user`, group `webapp-devs`; namespace and PV permissions allowed; listing nodes forbidden |
| Helm release and resources | Release `webapp` deployed; all required Deployments, Services, PVC, Secret, ConfigMap, Ingress, and NetworkPolicy present |
| Replicas, images, and storage | App `2/2`, writer `1/1`, readers `2/2`; all use `task3`; PVC bound to `mysql-pv`; separate `write/` and per-reader data directories present |
| Replication | Both readers report `Replica_IO_Running=Yes` and `Replica_SQL_Running=Yes` |
| Read-only replicas | `read_only=1` and `super_read_only=1` on both readers; `CREATE DATABASE test` is rejected with MySQL error `1290` |
| App config and info | `MYSQL_WRITE_HOST=mysql-write`, `MYSQL_READ_HOST=mysql-read`, no `MYSQL_HOST`; `/api/info` reports version `task3`, writer `read_only=0`, reader `read_only=1` |
| Read/write flow | POST returned `201` from a `mysql-write` Pod; GET returned `200` from a `mysql-read` Pod and included the submitted message |
| Network access | App connected to `mysql-write:3306`; an unrelated BusyBox Pod timed out connecting to it |
| Helm values | App scaled to `3/3` with an override, then rollback restored `2/2` |
| Ingress | Minikube's Ingress addon was enabled because no Ingress controller was present; the app and API were verified through the Ingress |

Chart checks passed with temporary, non-secret test values:

```powershell
helm lint .\webapp-stack --set-string mysql.auth.password=lint-only --set-string mysql.auth.appPassword=lint-only --set-string mysql.auth.replicationPassword=lint-only
helm template webapp .\webapp-stack -n webapp-stack --set-string mysql.auth.password=lint-only --set-string mysql.auth.appPassword=lint-only --set-string mysql.auth.replicationPassword=lint-only
```

The Task 3 MySQL image built successfully, and the init script was verified as mode `0644` in the image.

## Screenshots

The app screenshot shows the Task 3 version, read-write source, read-only replica, and replicated guestbook entry.

![Task 3 app and replicated guestbook](images/verification-step-11-12.png)

The API response confirms that the writer is writable and the read server is read-only.

![Task 3 API database status](images/verification-api-info.png)
