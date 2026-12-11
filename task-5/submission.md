# Task 5 Submission — Health Checks, Zero-Downtime Releases & GitOps with Argo CD

## GitOps Repository

- **Repository:** [omar-shahieen/web-app-gitops](https://github.com/omar-shahieen/web-app-gitops)
- **Synced Revision:** [`24ac128`](https://github.com/omar-shahieen/web-app-gitops/commit/24ac128cec2eb455a85e9691ee73c74c7a275aa3) (`revert(gitops): restore task5 after rollback test`)
- **Rollback History (`main`):**
  - `24ac128` — `revert(gitops): restore task5 after rollback test`
  - `f7a8f40` — `revert(gitops): release webapp api task5`
  - `882bf28` — `feat(gitops): release webapp api task5`
  - `2fc6232` — `test(gitops): stage task3 baseline for release verification`

## Helm Chart & Manifests

- [Helm chart (`webapp-stack`)](./webapp-stack/)
- [App Deployment](./webapp-stack/templates/webapp-deployment.yaml)
- [MySQL Read Deployment](./webapp-stack/templates/mysql-read-deployment.yaml)
- [PodDisruptionBudget](./webapp-stack/templates/pdb.yaml)
- [Chart values](./webapp-stack/values.yaml)

## Verification Summary

| Check | Result |
| --- | --- |
| Argo CD pods (`argocd` namespace) | `7/7` `Running` |
| Argo CD Application (`webapp`) | `Synced`, `Healthy` at revision `24ac128` |
| Helm release in `webapp-stack` | Empty (Argo CD owns the cluster resources) |
| App probes (`webapp-api`) | Readiness: `/ready`, Liveness: `/health` |
| MySQL probes (`mysql-read`) | Startup (`mysqladmin ping`), Liveness (`mysqladmin ping`), Readiness (`SELECT 1`) |
| Rolling update strategy | `maxSurge: 1`, `maxUnavailable: 0` |
| Graceful shutdown (`preStop`) | `["sh", "-c", "sleep 5"]` |
| Ready endpoint (`localhost:8000/ready`) | `{"status":"ready"}` |
| API version (`/api/info`) | `"version": "task5"`, `"environment": "dev"` |
| PodDisruptionBudget (`webapp-api`) | `MIN AVAILABLE: 1`, `ALLOWED DISRUPTIONS: 1` |
| Cluster nodes | `minikube`, `minikube-m02`, `minikube-m03` all `Ready` |
| Persisted data (`/api/messages`) | 2 guestbook messages preserved |

## Screenshots & Evidence

### 1. Argo CD Status

> Note: Captured from Argo CD CLI/status evidence (`argocd-status-evidence.png`); native browser UI capture was skipped because Chrome remote debugging was unavailable.

![Argo CD status evidence](./images/argocd-status-evidence.png)

### 2. Task 5 API Version

![Task 5 API version](./images/task5-version.png)

### 3. Zero-Downtime Release Loop

Log file: [release-loop.log](./evidence/release-loop.log)

![Release loop evidence](./images/release-loop-log.png)

### 4. Argo CD Self-Heal

Log file: [self-heal.log](./evidence/self-heal.log)

![Self-heal evidence](./images/self-heal-evidence.png)

### 5. Node Drain with PDB

Log file: [drain-loop.log](./evidence/drain-loop.log)

![Drain evidence](./images/drain-evidence.png)
