# Stage 2 - Docker - Measurements

> **Status:** `Verified`. Every value below was measured directly on the Stage 2 Docker deployment with three real runs per measure and calculated averages.
> Owner: Member 2 (Container Engineer). Definitions follow `docs/team/members/member-02-docker.md` (Section 8) and `docs/team/TEAM_WORK_PLAN.md`.
> Purpose: these values feed the team's comparison table (PDF Table 7) in `measurements/final-comparison.md`.

## Environment

| Item | Value |
|---|---|
| Host computer (CPU / RAM / OS) | Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz (1.80 GHz) / 8 GB RAM / Windows 11 |
| Resources given to the guest (VM RAM/CPU/disk, Docker Desktop limits, minikube CPU/memory) | VMware Workstation VM (`cloud-server-01`): 2 vCPUs, 3.3 GB configured RAM (2.8 GiB usable in Linux + 3.9 GiB swap), 44 GB SCSI disk (40G root partition) |
| Operating system and version | Red Hat Enterprise Linux 10.1 (`rhel-10.1-x86_64`) |
| Relevant software versions | Docker Engine 29.9.0 (`build f415da8`), `python:3.12-slim` base image, `mysql:8.0` official image, Gunicorn (from `requirements.txt`) |
| Date and who measured | 2026-11-22 — Member 2 (Bilal Magdy Abdelmalk) |
| What "the service" includes in these measurements | CarePoint web application container (`carepoint-web` running `clinic-app:v1` on port 8000) + MySQL 8.0 container (`carepoint-mysql` with persistent volume `carepoint-mysql-data`) on user-defined bridge network `carepoint-net` |

## Summary for the comparison table (copy the averages here when all runs are done)

| Measure | Average | Units |
|---|---|---|
| 1. Time to start the service | 11.83 | seconds |
| 2. Disk space used | 1,573.98 MB (1.57 GB) runtime total: `clinic-app:v1` 266.4 MB + `mysql:8.0` 1,095 MB + containers 1.08 MB + volume 211.5 MB (plus 266.9 MB build cache) | MB / GB |
| 3. Memory used when idle | 417.96 MiB (438.26 MB) total (`carepoint-web` 47.06 MiB + `carepoint-mysql` 370.9 MiB) | MB |
| 4. Behaviour when the application is stopped | No automatic restart; 1 manual step (`docker start carepoint-web`); 6.10 s average manual recovery | observation + seconds |
| 5. Effort to run four copies of the application | 4 commands, 0 files edited, 0.25 min (14.83 s), 290.77 MiB (304.89 MB) total for 4 copies (~243.71 MiB / 255.55 MB extra over 1 idle copy) | steps, minutes, MB |
| 6. Effort to release a new version (supplementary, PDF Section 1) | 3 commands (`docker build`, `docker rm -f`, `docker run`), 0.23 min (14.01 s) total, 8.19 s downtime | steps, minutes, seconds |

## Measurements

### 1. Time to start the service

*Definition:* Seconds from issuing the start command(s), from a stopped state, until the first HTTP 200 from `/auth/login`. State whether the database was already running.

*Suggested method for this stage:* `docker start carepoint-mysql carepoint-web` (or Compose) until `/auth/login` answers.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | Stopped both containers (`docker stop carepoint-web carepoint-mysql`), then timed `docker start carepoint-mysql carepoint-web` using `date +%s.%N` until `curl -s -o /dev/null -w '%{http_code}' http://localhost:8000/auth/login` returned `200` (database was stopped at start of each run). |
| Run 1 | 18.44 |
| Run 2 | 10.35 |
| Run 3 | 6.69 |
| Average (calculated from the real runs) | 11.83 |
| Units | seconds |
| Notes and observations | Both containers were stopped before each run. Run 1 took longer due to cold filesystem cache; Runs 2 and 3 stabilized at 6.69–10.35 s. `/auth/login` responds as soon as Gunicorn binds port 8000. |
| Screenshot / evidence reference | `screenshots/09-measurement-evidence-02.png` |

### 2. Disk space used

*Definition:* Disk consumed because of this deployment; platform layer and application layer reported separately; say what is counted.

*Suggested method for this stage:* `docker images`, `docker system df -v`; app image and MySQL image separately.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `docker images` and `docker system df -v` after building `clinic-app:v1`, pulling `mysql:8.0`, running migrations, and seeding synthetic data. |
| Run 1 | App image (`clinic-app:v1`): 266.4 MB (63.7 MB content); DB image (`mysql:8.0`): 1,095 MB (249 MB content); Container writable layers: 1.08 MB (`carepoint-web` 1.07 MB + `carepoint-mysql` 12.3 kB); Volume (`carepoint-mysql-data`): 211.5 MB; Build cache: 266.9 MB. Runtime total (excluding build cache): 1,573.98 MB (1.57 GB). |
| Run 2 | Identical to Run 1 (deterministic storage footprint): 1,573.98 MB (1.57 GB) runtime total; 1,840.88 MB (1.84 GB) including build cache. |
| Run 3 | Identical to Run 1: 1,573.98 MB (1.57 GB) runtime total; 1,840.88 MB (1.84 GB) including build cache. |
| Average (calculated from the real runs) | 1,573.98 MB (1.57 GB) runtime total (app image 266.4 MB, MySQL image 1,095 MB, containers 1.08 MB, volume 211.5 MB); 266.9 MB build cache reported separately. |
| Units | MB / GB |
| Notes and observations | Platform/database layer (`mysql:8.0` image + `carepoint-mysql-data` volume = 1,306.5 MB) accounts for ~83% of runtime disk usage; the application image (`clinic-app:v1`) is compact at 266.4 MB thanks to `.dockerignore` and `python:3.12-slim`. |
| Screenshot / evidence reference | `screenshots/02-docker-images.png`, `screenshots/09-measurement-evidence-01.png` |

### 3. Memory used when idle

*Definition:* After at least 2 minutes with no requests; each component and the sum; say what is included.

*Suggested method for this stage:* `docker stats --no-stream` for both containers after 2 min idle.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `docker stats --no-stream carepoint-web carepoint-mysql` taken 3 times (10 s apart) after both containers had been idle with no HTTP requests for over 10 minutes. |
| Run 1 | `carepoint-web`: 47.06 MiB + `carepoint-mysql`: 370.9 MiB = 417.96 MiB (438.26 MB) |
| Run 2 | `carepoint-web`: 47.06 MiB + `carepoint-mysql`: 370.9 MiB = 417.96 MiB (438.26 MB) |
| Run 3 | `carepoint-web`: 47.06 MiB + `carepoint-mysql`: 370.9 MiB = 417.96 MiB (438.26 MB) |
| Average (calculated from the real runs) | 417.96 MiB (438.26 MB) total (`carepoint-web` 47.06 MiB / 49.35 MB + `carepoint-mysql` 370.9 MiB / 388.92 MB) |
| Units | MB (and MiB as reported by Docker) |
| Notes and observations | Includes only the two running containers (`carepoint-web` and `carepoint-mysql`), excluding the RHEL 10 guest OS and Docker daemon overhead. MySQL uses ~88.7% of container memory while the Flask/Gunicorn app uses only ~47 MiB idle. |
| Screenshot / evidence reference | `screenshots/09-measurement-evidence-01.png` |

### 4. Behaviour when the application is stopped

*Definition:* Stop only the application. Record: automatic restart? seconds until `/auth/login` answers again? manual steps?

*Suggested method for this stage:* `docker stop carepoint-web` and `docker kill carepoint-web`; time to answer after `docker start`.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | Run 1 used `docker stop carepoint-web`; Runs 2 and 3 used `docker kill carepoint-web`. Waited 5 seconds and checked `docker ps -a` to verify no automatic restart occurred, then timed manual `docker start carepoint-web` until HTTP 200 on `/auth/login`. |
| Run 1 | `docker stop`: Auto-restart = No (`Exited (0) 5 seconds ago`); 1 manual step (`docker start carepoint-web`); recovery = 5.54 s |
| Run 2 | `docker kill`: Auto-restart = No (`Exited (137) 5 seconds ago`); 1 manual step (`docker start carepoint-web`); recovery = 5.81 s |
| Run 3 | `docker kill`: Auto-restart = No (`Exited (137) 5 seconds ago`); 1 manual step (`docker start carepoint-web`); recovery = 6.94 s |
| Average (calculated from the real runs) | Auto-restart: No (default Docker `run` without restart policy); Manual steps: 1 (`docker start carepoint-web`); Manual recovery time: 6.10 s |
| Units | observation + seconds |
| Notes and observations | Plain Docker containers without a restart policy or orchestrator do not self-heal when stopped or killed. Manual restart is fast (~6.10 s) while `carepoint-mysql` remains unaffected. |
| Screenshot / evidence reference | `screenshots/09-measurement-evidence-02.png` |

### 5. Effort to run four copies of the application

*Definition:* Four instances of the application component (not the database) serving requests: steps/commands, files edited, time, extra memory.

*Suggested method for this stage:* Four app containers (ports 8001-8004) on `carepoint-net`; count the commands.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | Started 4 app containers (`carepoint-web-1` through `carepoint-web-4`) on ports `8001`–`8004` attached to `carepoint-net` sharing `stage-2-docker/config/.env.docker`, timed until all 4 returned HTTP 200 on `/auth/login`, measured memory with `docker stats --no-stream`, and removed the 4 test containers after each run. |
| Run 1 | 4 `docker run` commands, 0 files edited, 19.27 s; memory: 73.63 + 72.50 + 72.52 + 74.34 = 292.99 MiB (307.22 MB) |
| Run 2 | 4 `docker run` commands, 0 files edited, 13.80 s; memory: 72.43 + 72.12 + 72.44 + 72.54 = 289.53 MiB (303.59 MB) |
| Run 3 | 4 `docker run` commands, 0 files edited, 11.43 s; memory: 73.05 + 72.07 + 72.17 + 72.50 = 289.79 MiB (303.87 MB) |
| Average (calculated from the real runs) | 4 commands, 0 files edited, 14.83 s (0.25 min); total memory for 4 copies = 290.77 MiB (304.89 MB); extra memory over 1 idle copy (47.06 MiB) = 243.71 MiB (255.55 MB), or ~72.69 MiB per freshly started copy (~218.08 MiB / 228.67 MB for 3 extra copies) |
| Units | steps, minutes, MB |
| Notes and observations | All 4 copies reused `clinic-app:v1` and the same `.env.docker` (`SECRET_KEY` and `DATABASE_URL`) with zero file edits. However, plain Docker requires distinct host ports (`8001`–`8004`) and provides no built-in load balancer across copies. |
| Screenshot / evidence reference | `screenshots/09-measurement-evidence-03.png` |

### 6. Effort to release a new version (supplementary, PDF Section 1)

*Definition:* Harmless change in a scratch copy, never committed: steps, time, downtime. Revert it afterwards.

*Suggested method for this stage:* Scratch change -> `docker build -t clinic-app:v2 .` -> recreate the container.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | Created a temporary scratch file `RELEASE_TEST.txt` (never committed), built `clinic-app:v2` (`docker build -t clinic-app:v2 .`), removed and recreated `carepoint-web` (`docker rm -f carepoint-web` + `docker run ... clinic-app:v2`), timed total release duration and service downtime until HTTP 200 on `/auth/login`, then deleted `RELEASE_TEST.txt`, reverted `carepoint-web` to `clinic-app:v1`, and removed `clinic-app:v2`. |
| Run 1 | 3 commands (`build`, `rm -f`, `run`), total = 23.33 s, downtime = 12.07 s |
| Run 2 | 3 commands (`build`, `rm -f`, `run`), total = 9.46 s, downtime = 6.28 s |
| Run 3 | 3 commands (`build`, `rm -f`, `run`), total = 9.25 s, downtime = 6.22 s |
| Average (calculated from the real runs) | 3 commands, total = 14.01 s (0.23 min), downtime = 8.19 s |
| Units | steps, minutes, seconds |
| Notes and observations | Because `requirements.txt` did not change, Docker layer caching skipped `pip install` and only rebuilt the final `COPY . .` layer. Recreating a single container on port 8000 causes brief downtime (~8.19 s average) because plain Docker does not perform rolling zero-downtime updates automatically. |
| Screenshot / evidence reference | `screenshots/09-measurement-evidence-04.png` |
