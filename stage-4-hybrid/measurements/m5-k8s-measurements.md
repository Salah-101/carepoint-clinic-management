# Stage 4 Hybrid - Kubernetes / application side and combined Hybrid values - Measurements

> **Status:** Partially collected (single-run disk values recorded below; full 3-run averages remain `Pending Execution`).
> Owner: Member 5. Definitions follow `docs/team/members/member-05-hybrid-integration.md` (Section 8).

## Environment

| Item | Value |
|---|---|
| Host computer (CPU / RAM / OS) | Windows host running VMware Workstation (exact CPU/RAM/OS: `Pending Execution`) |
| Resources given to the guest | `cloud-server-01` (RHEL 10.1, minikube with 2 CPUs, 3072 MB RAM); `carepoint-db-vm` (Ubuntu 26.04.1 LTS, 2 vCPUs, 2 GB RAM, 25 GB virtual disk) |
| Operating system and version | Red Hat Enterprise Linux `10.1` (Kubernetes host) / Ubuntu `26.04.1 LTS` (DB VM) |
| Relevant software versions | `minikube v1.39.0`, Kubernetes `v1.37.0`, `containerd 2.3.4`, MySQL `8.4.13`, `clinic-app:v1` |
| Date and who measured | 2026-12-19 — Member 5 |
| What "the service" includes | 2 `carepoint-hybrid` Pods (`clinic-app:v1`) on `minikube` plus MySQL on `carepoint-db-vm` (`192.168.56.134:3306`) |

## Summary for the comparison table

| Measure | Average | Units |
|---|---|---|
| 1. Time to start the service | `Pending Execution` | seconds |
| 2. Disk space used | Single run: `267 MB` image (`63.7 MB` content) + `12 GB` minikube overlay used (VM disk from Member 4: `Pending Execution`) | MB / GB |
| 3. Memory used when idle | `Pending Execution` | MB |
| 4. Behaviour when the application is stopped | Auto-recreated; observed `3s` to `1/1 Running` on single run (3-run avg: `Pending Execution`) | observation + seconds |
| 5. Effort to run four copies of the application | 1 command (`kubectl scale deployment carepoint-hybrid --replicas=4`); new Pods ready in `2s` on single run (extra memory: `Pending Execution`) | steps, minutes, MB |
| 6. Effort to release a new version (supplementary) | `Pending Execution` | steps, minutes, seconds |

## Measurements

### 1. Time to start the service

| Field | Value |
|---|---|
| Measurement method | (a) VM+MySQL ready (`m4-vm-measurements.md`), (b) Pods Ready to HTTP 200 on `/auth/login`, (c) end-to-end from stopped |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average | `Pending Execution` |
| Units | seconds |
| Screenshot / evidence reference | `Pending Execution` |

### 2. Disk space used

| Field | Value |
|---|---|
| Measurement method | `docker images clinic-app:v1` and `minikube ssh -- df -h /` (VM disk from Member 4: `Pending Execution`) |
| Run 1 | `clinic-app:v1`: `267 MB` disk usage (`63.7 MB` content size); minikube `/` overlay: `12 GB` used of `23 GB` (`51%`) |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average | `Pending Execution` |
| Units | MB / GB |
| Notes and observations | Excludes host OS and tool binaries; VM disk to be added from `m4-vm-measurements.md` |
| Screenshot / evidence reference | `screenshots/m5-03-secret-keys-and-migration.png` |

### 3. Memory used when idle

| Field | Value |
|---|---|
| Measurement method | `minikube addons enable metrics-server` then `kubectl top pods -l app=carepoint-hybrid` after 2 min idle + VM idle memory |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average | `Pending Execution` |
| Units | MB |
| Screenshot / evidence reference | `Pending Execution` |

### 4. Behaviour when the application is stopped

| Field | Value |
|---|---|
| Measurement method | `kubectl delete pod -l app=carepoint-hybrid && kubectl wait --for=condition=ready pod -l app=carepoint-hybrid --timeout=120s` |
| Run 1 | Automatic recreation; both replacement Pods (`89gg6`, `kgnww`) reached `1/1 Running` in `3s` (0 manual steps) |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average | `Pending Execution` |
| Units | observation + seconds |
| Notes and observations | Database remained running on `carepoint-db-vm` |
| Screenshot / evidence reference | `screenshots/m5-08-pod-deleted-and-recreated.png` |

### 5. Effort to run four copies of the application

| Field | Value |
|---|---|
| Measurement method | `kubectl scale deployment carepoint-hybrid --replicas=4 && kubectl wait --for=condition=ready pod -l app=carepoint-hybrid --timeout=60s` |
| Run 1 | 1 command; 0 files edited; 2 new Pods (`4jj74`, `s2r4b`) reached `1/1 Running` in `2s` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average | `Pending Execution` |
| Units | steps, minutes, MB |
| Notes and observations | Database was not duplicated; all 4 Pods share `carepoint-db-vm` |
| Screenshot / evidence reference | `screenshots/m5-10-scaling-to-four.png` |

### 6. Effort to release a new version (supplementary)

| Field | Value |
|---|---|
| Measurement method | Scratch change -> build `v2` -> `minikube image load` -> `kubectl set image` -> `kubectl rollout status` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average | `Pending Execution` |
| Units | steps, minutes, seconds |
| Screenshot / evidence reference | `Pending Execution` |
**21 December update:** Member 4 has provided local VirtualBox VM-side measurements. They supplement this report but cannot be summed with the separate VMware integration as a controlled combined footprint. See `m4-vm-measurements.md`.
