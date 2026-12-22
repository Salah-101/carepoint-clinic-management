# Cross-stage measurement summary

Source: the stage-specific measurement reports. Values were collected on different hosts and use different runtime boundaries. They are descriptive, not a controlled benchmark.

| Measure | Stage 1: VM | Stage 2: Docker | Stage 3: Kubernetes | Stage 4: Hybrid |
|---|---|---|---|---|
| Startup | 1.02 s (app only, DB/Nginx already running) | 11.83 s (both containers stopped) | 3.80 s (app startup in cluster) | M4: 89.59 s cold DB VM to TCP 3306, local VirtualBox; end-to-end pending |
| Disk | 84 MB project + 202 MB MySQL; 23.95 GB VMDK upper bound, parent chain unconfirmed | 1,573.98 MB runtime excluding cache | 228 MB system images + 298 MB app/DB images; 1 GiB requested PVC | M4: 14.017 GiB host disk files; M5: 267 MB app image, 12 GB used minikube overlay (single reading). Do not sum across hosts or overlapping storage. |
| Idle memory | 627 MB process RSS (reported unit) | 417.96 MiB (both containers) | 529 MiB (app + DB pods) | M4: 1699.67 MiB entire DB guest, including 513.96 MiB MySQL RSS; M5 app memory pending |
| Stop/recovery | manual stop requires restart, 1.09 s; SIGKILL systemd outage 0.41 s | 6.10 s manual restart, no policy | 17.49 s automatic, 3 runs | M5: 3 s automatic Pod recreation, one observation |
| Four app copies | 6 command blocks, 2 new files, 3 min 49 s | 4 commands, 14.83 s | 1 command, 1.23 s, +142 MiB | M5: scale 2 to 4, 2 s to new Pods ready, one observation |
| New version | 2 steps, 0.42 s release, 0.47 s downtime | 3 commands, 14.01 s release, 8.19 s downtime | 5 steps, 13.51 s, 1 failed request in monitored run | Pending |

M4 local VirtualBox readings are not from the final VMware integration. No combined Hybrid averages are claimed. Stage 4 confirmed network connectivity, migration, registration, scaling and Pod replacement; direct evidence of database-row persistence after Pod deletion remains pending.

## Raw reports

- [VM](../stage-1-vm/measurements/measurements-stage-1.md)
- [Docker](../stage-2-docker/measurements/measurements-stage-2.md)
- [Kubernetes](../stage-3-kubernetes/measurements/measurements-stage-3.md)
- [Hybrid database VM / M4](../stage-4-hybrid/measurements/m4-vm-measurements.md)
- [Hybrid Kubernetes / M5](../stage-4-hybrid/measurements/m5-k8s-measurements.md)
