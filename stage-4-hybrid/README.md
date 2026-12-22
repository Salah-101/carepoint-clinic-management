# Stage 4 - Hybrid Deployment (CarePoint Clinic Management)

> **Course:** CET 322 "One Service, Four Ways"  
> **Branch:** `feature/stage-4-hybrid-integration`  
> **Owners:** Member 4 (`stage-4-hybrid/vm-config/`, `m4-*`) and Member 5 (`stage-4-hybrid/kubernetes/`, `stage-4-hybrid/README.md`, `m5-*`, combined measurements)  
> **Status:** Core Hybrid integration, connectivity, migration check, browser verification, Pod deletion self-healing, and scaling (`2 → 4 → 2`) are `Verified`. Full 3-run combined measurements and final Member 4 review are `Pending Execution`.

## 1. Purpose and PDF Requirement

Deploy the **same** CarePoint Clinic Management Flask application without modifying application code across three technologies together:
- **Virtual machine (database):** MySQL `8.4.13` runs on the Stage 1 Ubuntu VM (`carepoint-db-vm`).
- **Containers (application):** CarePoint is packaged once as `clinic-app:v1` (built from the existing `Dockerfile`).
- **Kubernetes (orchestration):** Two replicas run in a `carepoint-hybrid` Deployment on `minikube` and connect to MySQL using the VM's IP address (`192.168.56.134:3306`).

## 2. Hybrid Architecture

![CarePoint Stage 4 Hybrid Architecture](screenshots/hybrid-architecture.png)

```mermaid
flowchart LR
    U[Host / Red Hat Browser] -->|HTTP :30915 NodePort| S[Service: carepoint-hybrid-service]
    S --> P1[Pod: carepoint-hybrid #1<br/>clinic-app:v1 :8000]
    S --> P2[Pod: carepoint-hybrid #2<br/>clinic-app:v1 :8000]
    SEC[Secret: carepoint-hybrid-env<br/>SECRET_KEY, DATABASE_URL] -.-> P1
    SEC -.-> P2
    P1 -->|TCP 3306 / MySQL| DB[(VM: carepoint-db-vm<br/>Ubuntu 26.04.1 LTS<br/>MySQL 8.4.13<br/>192.168.56.134:3306)]
    P2 -->|TCP 3306 / MySQL| DB
```

### Why each component is placed where it is
- **Database on a VM:** Clinic records are long-lived stateful data. Keeping MySQL on a dedicated virtual machine separates data durability from application restarts, updates, or Pod deletions.
- **Application in a container image (`clinic-app:v1`):** Packaging Flask and its dependencies once ensures the exact same runtime is deployed consistently across replicas without modifying application code.
- **Application orchestrated by Kubernetes:** Kubernetes runs multiple copies (`replicas: 2`), exposes them through a single Service (`carepoint-hybrid-service`), replaces deleted Pods automatically (self-healing), and scales to `4` replicas with one command while every replica shares the same VM database.

## 3. Part A - VM and Database Side (Member 4 / Local DB VM Verification)

| Item | Value |
|---|---|
| VM name | `carepoint-db-vm` (imported from Stage 1 export `cloud-server-01.ovf`) |
| Guest OS | Ubuntu 26.04.1 LTS (`cloud-server-01`), 2 vCPUs, 2 GB RAM (configured for local Hybrid run), 25 GB virtual disk |
| Network interface | `ens33` (VMware NAT), IP `192.168.56.134/24` |
| Disabled local services | `carepoint.service` and `nginx.service` disabled and stopped (application served from Kubernetes only) |
| Database engine | MySQL `8.4.13` listening on `127.0.0.1:3306` and `192.168.56.134:3306` |
| Firewall (UFW) | Inbound TCP `3306` allowed from `192.168.56.0/24` |
| Database / schema | `carepoint` — Alembic revision `b7ccfe31a1ae (head)` |
| Application DB user | `carepoint_hybrid@'192.168.56.%'` (privileges on `carepoint.*`; password stored locally only, never committed) |
| Observed client IP | `192.168.56.131` (seen by MySQL during authentication from the Kubernetes Pod) |

*Note:* Member 4's earlier VirtualBox documentation and notes are retained untouched in `stage-4-hybrid/vm-config/` (`VM_SIDE_NOTES.md`, `connection-details.md`, `mysql-access.md`).

## 4. Part B - Kubernetes and Application Side (Member 5)

| Item | Value |
|---|---|
| Kubernetes host VM | `cloud-server-01` (Red Hat Enterprise Linux 10.1, user `aldmrdash`) |
| Cluster / driver | `minikube v1.39.0`, Kubernetes `v1.37.0`, `--driver=docker --preload=false` |
| Container image | `clinic-app:v1` (`267 MB` disk usage, `63.7 MB` content size) loaded with `minikube image load clinic-app:v1` |
| Manifests (`stage-4-hybrid/kubernetes/`) | `deployment.yaml`, `service.yaml`, `secret.example.yaml` (placeholders only) |
| Deployment | `carepoint-hybrid` (label `app: carepoint-hybrid`, container `carepoint`, port `8000`, `replicas: 2`) |
| Service | `carepoint-hybrid-service` (`NodePort`, port `8000`, assigned URL `http://192.168.49.2:30915`) |
| Secret | `carepoint-hybrid-env` (created manually from ignored local `.env.hybrid`; keys: `DATABASE_URL` [85 B], `SECRET_KEY` [64 B], `SESSION_COOKIE_SECURE` [5 B]) |

### Key commands executed
```bash
# Build & load image, start cluster
docker build -t clinic-app:v1 .
minikube start --driver=docker --preload=false
minikube image load clinic-app:v1

# Create Secret locally (never commit .env.hybrid) & deploy
kubectl create secret generic carepoint-hybrid-env --from-env-file=stage-4-hybrid/kubernetes/.env.hybrid
kubectl apply -f stage-4-hybrid/kubernetes/deployment.yaml
kubectl apply -f stage-4-hybrid/kubernetes/service.yaml

# Connectivity & migration verification from inside a Pod
kubectl exec deploy/carepoint-hybrid -- python -c "import socket; s=socket.create_connection(('192.168.56.134',3306),5); print('TCP connection to VM DB OK'); s.close()"
kubectl exec deploy/carepoint-hybrid -- flask --app run.py db current

# Self-healing (Pod deletion) & scaling demo
kubectl delete pod -l app=carepoint-hybrid
kubectl wait --for=condition=ready pod -l app=carepoint-hybrid --timeout=120s
kubectl scale deployment carepoint-hybrid --replicas=4
kubectl wait --for=condition=ready pod -l app=carepoint-hybrid --timeout=60s
kubectl scale deployment carepoint-hybrid --replicas=2
```

## 5. Tests and Results

| # | Test | Result | Status |
|---|---|---|---|
| 1 | Hybrid Pods running from `clinic-app:v1` | 2/2 Pods `Running 1/1` (`0` restarts) | `Verified` |
| 2 | Pod-to-VM connectivity (`192.168.56.134:3306`) | `ping`: 0% packet loss (`0.774 ms` min / `1.235 ms` avg); Python TCP socket from inside Pod: `OK` | `Verified` |
| 3 | Migration / schema check from Pod | `flask --app run.py db current` returned `b7ccfe31a1ae (head)` | `Verified` |
| 4 | Application in browser | Loaded at `http://192.168.49.2:30915/patient/dashboard` | `Verified` |
| 5 | Write through the application | Synthetic patient account registered (`ahmed`) and logged in via Kubernetes app | `Verified` |
| 6 | Delete Pods; automatic recreation | Both Pods deleted (`5stfx`, `r8ztf`); replacements (`89gg6`, `kgnww`) became `1/1 Running` in `3s` | `Verified` |
| 7 | Data present after Pod deletion | Browser refresh confirmation screenshot & Member 4 MySQL row verification | `Pending Execution` |
| 8 | Scale `2 → 4` and restore to `2` | All 4 Pods (`4jj74`, `89gg6`, `kgnww`, `s2r4b`) reached `1/1 Running` (new Pods ready in `2s`); scaled back to `2` | `Verified` |

## 6. Evidence Index (`stage-4-hybrid/screenshots/`)

| File | What it proves | Status |
|---|---|---|
| `m5-01-cluster-and-deployment.png` | `minikube` running with `clinic-app:v1` loaded | `Verified` (screenshot captured; rename/place in folder) |
| `m5-02-pods-running.png` | 2 `carepoint-hybrid` Pods `1/1 Running` | `Verified` (screenshot captured; rename/place in folder) |
| `m5-03-secret-keys.png` | `kubectl describe secret carepoint-hybrid-env` (key names & sizes only, no values) | `Verified` (screenshot captured; rename/place in folder) |
| `m5-04-pod-to-vm-connection.png` | TCP connection to `192.168.56.134:3306` succeeding from inside a Pod | `Verified` (screenshot captured; rename/place in folder) |
| `m5-05-migration-output.png` | `db current` showing `b7ccfe31a1ae (head)` (clean screenshot without password) | `Verified` (screenshot captured; rename/place in folder) |
| `m5-06-application-in-browser.png` | CarePoint live in browser (`http://192.168.49.2:30915/patient/dashboard`) | `Verified` (screenshot captured; rename/place in folder) |
| `m5-07-write-test.png` | Synthetic data booking/write inside app | `Pending Execution` |
| `m5-08-pod-deleted-and-recreated.png` | Pods deleted and automatically replaced (`3s`) | `Verified` (screenshot captured; rename/place in folder) |
| `m5-09-data-still-present.png` | Same synthetic data visible in browser after Pod recreation | `Pending Execution` |
| `m5-10-scaling-to-four.png` | `kubectl scale` to 4 replicas, all 4 `1/1 Running` | `Verified` (screenshot captured; rename/place in folder) |
| `m5-11-external-browser-windows.png` | CarePoint live from Windows host browser outside VM (`http://192.168.56.131:8000`) | `Verified` |
| `m5-12-port-forward-live-traffic.jpg` | `kubectl port-forward --address 0.0.0.0 service/carepoint-hybrid-service 8000:8000` handling live requests | `Verified` |
| `hybrid-architecture.png` | Full Stage 4 Hybrid request flow diagram (Browser → Service → Pods → MySQL VM) | `Verified` |
| `m4-*` | VM-side screenshots (Member 4) | `Pending Execution` |

## 7. Measurements

See [measurements/m5-k8s-measurements.md](measurements/m5-k8s-measurements.md) and [measurements/m4-vm-measurements.md](measurements/m4-vm-measurements.md). Single-run values verified so far:
- Application image (`clinic-app:v1`): **`267 MB`** disk usage (`63.7 MB` content size).
- `minikube` overlay filesystem (`/`): **`12 GB` used** of `23 GB` (`51%`).
- Full 3-run averages (startup time, idle memory via `metrics-server`, self-healing time, scaling extra memory, v2 rollout): `Pending Execution`.

## 8. Week 11 Alternative

The alternative architecture (running Kubernetes inside the VM) requires teaching assistant approval. Status: `Pending Decision`. The primary Hybrid architecture (separate DB VM + Kubernetes cluster) was implemented and tested.

## 9. Troubleshooting and Known Limitations

- **Initial `minikube start` stalled downloading `preloaded-images`:** Resolved with `minikube start --driver=docker --preload=false`.
- **Transient `TLS handshake timeout` downloading `kubelet`:** Resolved by re-running `minikube start` using already-cached `kubeadm` and `kubectl`.
- **Access denied (1045) for `carepoint_hybrid@'192.168.56.131'`:** Resolved by resetting the password under `sudo mysql` and recreating `carepoint-hybrid-env` from the updated local `.env.hybrid`.
- **One-time 500 timeout on `/auth/register`:** Subsequent `ping` (`0%` loss, `0.774 ms`) and Pod-to-VM socket test succeeded; page loaded normally after refresh.
- **No direct password in repo:** `.env.hybrid` is ignored by `.gitignore` and must never be committed. Screenshots containing passwords must be retaken cleanly before commit.

## 10. AI Use Declaration

Gemini was used to guide troubleshooting (Docker group permissions, `minikube --preload=false`, VMware clipboard tools, MySQL user/authentication setup), draft Kubernetes manifests, and draft this README and measurement template. All commands, configurations, deployments, and tests were executed by Member 5 on the local machine and verified from real terminal and browser output.

## 11. Open-Source Software and Images Used

- Red Hat Enterprise Linux `10.1` (Kubernetes host VM)
- Ubuntu `26.04.1 LTS` (Database VM)
- MySQL Community Server `8.4.13`
- Docker Engine & `clinic-app:v1` (built from project `Dockerfile`)
- `minikube v1.39.0` (Kubernetes `v1.37.0`, `gcr.io/k8s-minikube/kicbase:v0.0.51`)
- `kubectl`
- Flask / Gunicorn / SQLAlchemy / PyMySQL (from repository `requirements.txt`)
- VMware Workstation & `open-vm-tools-desktop`

## 12. Status Summary

- Hybrid integration & Kubernetes manifests: `Verified`
- Pod-to-VM connectivity, migration check, live browser app, Pod deletion recovery, scaling `2 → 4 → 2`: `Verified`
- Post-deletion browser data screenshot (`m5-09`), booking write test (`m5-07`), 3-run combined measurements, backup video clip, and Member 4 PR review: `Pending Execution`
- Week 11 alternative approval: `Pending Decision`

## Measurement update (21 December 2026)

Member 4 completed three local VirtualBox measurements: 89.59 s cold VM to MySQL TCP readiness, 14.017 GiB host VM disk files and 1699.67 MiB idle guest RAM. See [updated Member 4 report](measurements/m4-vm-measurements.md). These are not measurements of the final VMware host. Member 5's combined/remaining results still require measurement.
