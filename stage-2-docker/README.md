# Stage 2 - Docker (CarePoint Clinic Management)

> **Owner:** Member 2 (Container Engineer — Bilal Magdy Abdelmalk)  
> **Branch:** `feature/stage-2-docker`  
> **Overall Status:** `Verified` (container build, deployment, persistence, screenshots, and measurements completed; backup video clip and PR review are `Pending Execution`).

---

## 1. Purpose

This stage containerizes the **CarePoint Clinic Management** Flask/Gunicorn application and runs it together with a **MySQL 8.0** database container on a user-defined Docker bridge network (`carepoint-net`) with persistent database storage (`carepoint-mysql-data`). It establishes a clean, reproducible container image (`clinic-app:v1`) and environment contract handed off to Stage 3 (Kubernetes) and Stage 4 (Hybrid), and records the six standardized performance and operational measurements for the team's cross-stage comparison.

---

## 2. Environment

| Component | Details |
|---|---|
| Host Machine | Windows 11, Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz (1.80 GHz), 8 GB RAM, 238 GB storage |
| Guest Virtual Machine | VMware Workstation VM (`cloud-server-01`): Red Hat Enterprise Linux 10.1 (`rhel-10.1-x86_64`), 2 vCPUs, 3.3 GB configured RAM (2.8 GiB usable + 3.9 GiB swap), 44 GB SCSI disk (40G root partition) |
| Container Runtime | Docker Engine `29.9.0` (`build f415da8`), running natively on Linux (not Docker Desktop) |
| Application Base Image | `python:3.12-slim` |
| Database Image | `mysql:8.0` (official Docker Hub image) |

---

## 3. Prerequisites

- Docker Engine installed and running (`docker --version` returns `29.9.0`), with the user permitted to run `docker` commands.
- Clean checkout of the CarePoint repository with `.dockerignore` in place at the repository root.
- Local-only environment files (`stage-2-docker/config/.env.docker` and `stage-2-docker/config/.env.mysql`) created from `stage-2-docker/config/carepoint.env.example` (never committed to Git).
- Host port `8000` available for the web container.

---

## 4. How the Image Is Built

The **existing root `Dockerfile`** is used **unchanged** (no root repository files were modified). Summary of each instruction in the root `Dockerfile`:

1. `FROM python:3.12-slim` — Uses the official lightweight Debian-based Python 3.12 runtime image.
2. `WORKDIR /app` — Sets `/app` as the working directory inside the container.
3. `COPY requirements.txt .` — Copies only dependency definitions first to maximize Docker layer caching.
4. `RUN pip install --no-cache-dir -r requirements.txt` — Installs Flask, Gunicorn, SQLAlchemy, PyMySQL, and other dependencies without keeping pip cache layers.
5. `COPY . .` — Copies the application source code into `/app`, filtered by `.dockerignore`.
6. `EXPOSE 8000` — Documents that Gunicorn listens on TCP port `8000`.
7. `CMD ["gunicorn", "--bind", "0.0.0.0:8000", "run:app"]` — Starts the production WSGI server listening on all interfaces inside the container on port `8000`.

**Build command (run from repository root):**

```bash
docker build -t clinic-app:v1 .
```

**Verified result:** Image `clinic-app:v1` (`1c8c5cf35869`) built cleanly in `126.9s` (initial pull) with disk usage `266MB` (`63.7MB` content size).

---

## 5. Security: `.dockerignore` and Image Cleanliness Proof

Because the root `Dockerfile` runs `COPY . .`, a working `.dockerignore` file is mandatory to prevent secrets, virtual environments, Git history, and stage documentation from leaking into the image.

- **Repository discrepancy noted:** On `main`, the ignore file was committed as `_.dockerignore` (leading underscore), which Docker does not read automatically. Without modifying any tracked root file, a local untracked copy `.dockerignore` was created (`cp _.dockerignore .dockerignore`) before building, and this naming issue is flagged for the coordinator to rename on `main`.
- **What `.dockerignore` excludes:** `.git`, `.gitignore`, `.gitattributes`, `.env`, `.env.*`, `venv/`, `.venv/`, `**/__pycache__`, `**/*.pyc`, `.pytest_cache/`, `.DS_Store`, `application/`, `docs/`, `measurements/`, `stage-1-vm/`, `stage-2-docker/`, `stage-3-kubernetes/`, and `stage-4-hybrid/`.
- **How cleanliness was proved:**
  1. `docker run --rm clinic-app:v1 ls -la /app` confirmed that **no `.env`**, **no `.env.*`**, **no `venv/`**, **no `.git/`**, and **no `docs/` or `stage-*` folders** exist inside `/app`.
  2. `docker history clinic-app:v1` confirmed that **no passwords, tokens, or secret environment variables** were baked into any image layer, and the final `COPY . .` layer was only `475kB`.
  3. All runtime secrets are injected at container start via local gitignored `--env-file` files (`chmod 600`) and never appear in terminal history, screenshots, or Git commits.

---

## 6. Run Steps (Exact Commands)

### Step 1 — Create the user-defined bridge network and persistent volume

```bash
docker network create carepoint-net
docker volume create carepoint-mysql-data
```

### Step 2 — Prepare local-only environment files (never committed)

Copy `stage-2-docker/config/carepoint.env.example` into two local gitignored files (`chmod 600`):
- `stage-2-docker/config/.env.docker` containing `SECRET_KEY`, `DATABASE_URL`, and `SESSION_COOKIE_SECURE=false`.
- `stage-2-docker/config/.env.mysql` containing `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE=carepoint`, `MYSQL_USER=carepoint_user`, and `MYSQL_PASSWORD`.

### Step 3 — Start the MySQL 8.0 container

```bash
docker run -d \
  --name carepoint-mysql \
  --network carepoint-net \
  --env-file stage-2-docker/config/.env.mysql \
  -v carepoint-mysql-data:/var/lib/mysql \
  mysql:8.0
```

MySQL port `3306` is intentionally **not** published to the host; it is reachable only inside `carepoint-net` by container DNS name `carepoint-mysql`.

### Step 4 — Start the CarePoint web container

```bash
docker run -d \
  --name carepoint-web \
  --network carepoint-net \
  --env-file stage-2-docker/config/.env.docker \
  -p 8000:8000 \
  clinic-app:v1
```

---

## 7. Hand-off Contract for Members 3 (Kubernetes) and 5 (Hybrid)

- **Image name and tag:** `clinic-app:v1`
  - **How to obtain it:** Build from a clean checkout of `main` with `.dockerignore` in place using `docker build -t clinic-app:v1 .` (or transfer via `docker save clinic-app:v1 -o clinic-app-v1.tar` and `docker load -i clinic-app-v1.tar`; for Minikube, load into the cluster with `minikube image load clinic-app:v1`).
- **Container port:** `8000/tcp` (Gunicorn binds `0.0.0.0:8000`).
- **Readiness / liveness probe endpoint:** `GET /auth/login` returns HTTP `200` (renders page without querying DB; authenticated login proves DB connectivity).
- **Required runtime environment variables:**

| Variable | Example / Format | Notes |
|---|---|---|
| `SECRET_KEY` | `<SECRET_KEY>` | Strong random hex string; **must be identical across all web replicas** so user sessions work across copies |
| `DATABASE_URL` | `mysql+pymysql://carepoint_user:<DB_PASSWORD>@carepoint-mysql:3306/carepoint?charset=utf8mb4` | Replace `carepoint-mysql` with the Kubernetes Service name or external DB host in Stages 3 & 4 |
| `SESSION_COOKIE_SECURE` | `false` | Set `false` for plain HTTP (`localhost:8000`); set `true` only behind HTTPS |

- **One-time admin seeding variables (not stored permanently in the container):** `ADMIN_EMAIL` (standard domain format such as `<ADMIN_EMAIL>`) and `ADMIN_PASSWORD` (minimum 12 characters).
- **Security rule:** Always build with `.dockerignore` active (no `.env` or `venv/` in the build context) and never bake secrets into the image.

---

## 8. Schema Migrations and Administrator Creation

After `carepoint-mysql` reports ready (`mysqladmin ping`), run database migrations and create the first administrator from inside `carepoint-web`:

```bash
docker exec carepoint-web flask --app run.py db upgrade
docker exec carepoint-web flask --app run.py db current
docker exec \
  -e ADMIN_EMAIL="<ADMIN_EMAIL>" \
  -e ADMIN_PASSWORD="<ADMIN_PASSWORD>" \
  carepoint-web python seed_admin.py
```

Verified migration head: `b7ccfe31a1ae (head)`. Synthetic test data only (1 doctor, 1 specialty, 1 patient, 1 appointment) was created through the web interface at `http://localhost:8000/`.

---

## 9. Tests and Results

| # | Test | Pass Condition | Status |
|---|---|---|---|
| 1 | Image build | `clinic-app:v1` appears in `docker images` (`266MB` disk usage) | `Verified` |
| 2 | Image is clean | `docker run --rm clinic-app:v1 ls -la /app` and `docker history` show no `.env`, no `venv`, no `.git`, no `docs/` or `stage-*` | `Verified` |
| 3 | Two containers running | `carepoint-web` (port `8000`) and `carepoint-mysql` (`3306/tcp` internal) are both `Up` | `Verified` |
| 4 | Same network | `docker network inspect carepoint-net` lists both `carepoint-mysql` (`172.18.0.2/16`) and `carepoint-web` (`172.18.0.3/16`) | `Verified` |
| 5 | Application in host browser | `http://localhost:8000/admin/dashboard` opens in Firefox; synthetic admin login, doctor/patient/specialty/appointment records work | `Verified` |
| 6 | Restart the DB container | `docker restart carepoint-mysql` completes and all synthetic records remain intact | `Verified` |
| 7 | Remove and recreate the DB container (keep volume) | `docker rm -f carepoint-mysql` + recreate attached to `carepoint-mysql-data` produces a new container ID (`10d5f53f3eb8`) with `Doctors: 1 \| Patients: 1 \| Specialties: 1 \| Appointments: 1` preserved | `Verified` |

---

## 10. Screenshots

All screenshots are stored in `stage-2-docker/screenshots/`, captured directly from the working Red Hat 10 environment with synthetic data only and no visible secrets:

| File | What It Proves |
|---|---|
| `screenshots/01-dockerignore-and-build.png` | `.dockerignore` exclusions and successful `docker build -t clinic-app:v1 .` |
| `screenshots/02-docker-images.png` | `docker images` showing `clinic-app:v1` (`266MB` disk usage, `63.7MB` content size) |
| `screenshots/03-image-clean-check.png` | `ls -la /app` inside `clinic-app:v1` and `docker history` proving no `.env`, `venv`, or secrets exist in the image |
| `screenshots/04-containers-running.png` | `docker ps` showing both `carepoint-web` (port `8000`) and `carepoint-mysql` running |
| `screenshots/05-docker-network.png` | `docker network inspect carepoint-net` listing both containers on the same bridge network |
| `screenshots/06-docker-volume.png` | `docker volume ls`, `docker volume inspect carepoint-mysql-data`, and active mount to `/var/lib/mysql` |
| `screenshots/07-application-running.png` | CarePoint Admin Dashboard open in Firefox at `http://localhost:8000/admin/dashboard` showing synthetic records (1 doctor, 1 patient, 1 specialty, 1 appointment) |
| `screenshots/08-persistence-test.png` | `docker restart` + `docker rm -f` + recreate of `carepoint-mysql` with a new container ID and all synthetic records preserved |
| `screenshots/09-measurement-evidence-01.png` | Raw output for Measure 2 (disk space: `docker images`, `docker system df -v`) and Measure 3 (3 idle memory runs via `docker stats`) |
| `screenshots/09-measurement-evidence-02.png` | Raw output for Measure 1 (3 service start-time runs) and Measure 4 (3 `stop`/`kill` + manual recovery runs) |
| `screenshots/09-measurement-evidence-03.png` | Raw output for Measure 5 (3 runs of starting 4 web copies on ports `8001`–`8004` with timing and memory stats) |
| `screenshots/09-measurement-evidence-04.png` | Raw output for Measure 6 (3 runs of `clinic-app:v2` rebuild + container replacement downtime, followed by clean revert to `clinic-app:v1`) |

---

## 11. Measurements Summary

Full methodology, environment table, and all three individual runs per measure are documented in `stage-2-docker/measurements/measurements-stage-2.md`:

| # | Measure | Average | Units |
|---|---|---|---|
| 1 | Time to start the service (both stopped -> HTTP 200) | `11.83` | seconds |
| 2 | Disk space used (runtime total: images + containers + volume) | `1,573.98 MB` (`1.57 GB`) runtime (`clinic-app:v1` `266.4 MB`, `mysql:8.0` `1,095 MB`, volume `211.5 MB`, containers `1.08 MB`; build cache `266.9 MB` separate) | MB / GB |
| 3 | Memory used when idle (>10 min idle) | `417.96 MiB` (`438.26 MB`) total (`carepoint-web` `47.06 MiB` + `carepoint-mysql` `370.9 MiB`) | MB |
| 4 | Behaviour when application is stopped (`stop` / `kill`) | No automatic restart; `1` manual command (`docker start carepoint-web`); `6.10` s average recovery | observation + seconds |
| 5 | Effort to run 4 copies of the application | `4` commands, `0` files edited, `14.83` s (`0.25` min), `290.77 MiB` (`304.89 MB`) total for 4 copies | steps, minutes, MB |
| 6 | Effort to release a new version (`v2`, supplementary) | `3` commands (`build`, `rm -f`, `run`), `14.01` s (`0.23` min) total, `8.19` s downtime | steps, minutes, seconds |

---

## 12. Troubleshooting and Limitations

- **`.dockerignore` filename on `main`:** Committed as `_.dockerignore`; must be copied/renamed to `.dockerignore` before building so Docker excludes `.env*`, `.git`, and docs.
- **VM memory sizing:** Initially the RHEL 10 VM had `1.6 GiB` RAM (`390 MiB` available), which was too tight for MySQL 8.0 (`~371 MiB` idle) plus Firefox. Increasing the VM to `3.3 GB` RAM and `2` vCPUs resolved memory pressure.
- **Email validation on login:** The application's form validator rejects reserved `.test` domains (e.g., `admin@clinic.test`); using a synthetic `.com` domain (`admin@carepoint-demo.com`) passed validation.
- **Plain Docker operational limitations (motivating Stage 3 Kubernetes):**
  - No built-in self-healing when a container crashes or is killed without external restart supervision.
  - Scaling to 4 copies requires separate host ports (`8001`–`8004`) and lacks an integrated load balancer.
  - Updating to a new image version (`v2`) causes brief service downtime (`~8.19 s` average) during container replacement.

---

## 13. AI Use Declaration and Open-Source Software Used

### AI Use Declaration
- **Tool used:** Google Gemini.
- **What it was used for:** Step-by-step guidance through Docker commands, troubleshooting the `_.dockerignore` filename and email domain validator, designing measurement timing loops, and structuring this README and measurements report according to the course checklist.
- **What I verified and ran myself:** I personally configured the VMware Red Hat 10 VM resources, executed every Docker build, network, volume, migration, persistence test, and measurement command on my own machine, verified the live CarePoint web application in Firefox with synthetic data, captured every screenshot, and reviewed all recorded outputs.

### Open-Source Software and Images Used
- **Docker Engine** `29.9.0` (`build f415da8`) — Apache License 2.0
- **Python Official Image** (`python:3.12-slim`, Python `3.12.16` on Debian) — PSF License / Debian Free Software Guidelines
- **MySQL Official Image** (`mysql:8.0`) — GPL v2
- **CarePoint Application Stack** (from `requirements.txt`): Flask, Gunicorn, Flask-SQLAlchemy, Flask-Migrate, Alembic, PyMySQL, WTForms
- **System Utilities:** Red Hat Enterprise Linux `10.1`, `curl`, `OpenSSL`, `bash`

---

## 14. Status

| Deliverable | Status |
|---|---|
| Docker image build (`clinic-app:v1`) & security cleanliness check | `Verified` |
| Two-container deployment on `carepoint-net` with `carepoint-mysql-data` | `Verified` |
| Persistence tests (restart + remove/recreate DB container) | `Verified` |
| All 12 screenshots (`01`–`09-measurement-evidence-04`) | `Verified` |
| Measurements file (`stage-2-docker/measurements/measurements-stage-2.md`) | `Verified` |
| Stage 2 documentation (`stage-2-docker/README.md`) & env template (`carepoint.env.example`) | `Verified` |
| D6 backup video clip (30–45 s, stored locally and sent to coordinator) | `Pending Execution` |
| Pull Request from `feature/stage-2-docker` to `main` & coordinator merge | `Pending Execution` |
| D5 final demonstration segment assignment | `Pending Decision` |
