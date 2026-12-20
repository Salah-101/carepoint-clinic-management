# Member 2 - Docker Engineer (Stage 2)

> **Branch:** `feature/stage-2-docker`  |  **Main folder:** `stage-2-docker/`  |  **Course:** CET 322 "One Service, Four Ways"
> This file is your complete execution guide. Read it from top to bottom. It does not claim that any work is done: everything starts as `Pending Execution`.

## Status words used in this documentation

Only these five words are used to describe the state of a requirement or task. Do not invent other status words.

| Status | Meaning |
|---|---|
| `Verified` | Clearly covered by the existing documentation or confirmed from the repository or the PDF. |
| `Needs Correction` | Present but incomplete or incorrect. It must be fixed. |
| `Missing` | Not covered yet. |
| `Pending Decision` | Needs a decision (from the coordinator, or from the teaching assistant). Work that can already be documented is still described. |
| `Pending Execution` | Documented, but nobody has done or tested it yet. This is the starting status of every implementation task and every measurement. |

A measurement that does not apply to a stage is written as `Not applicable` plus the reason. That is a result, not a status.

## Project overview

CarePoint Clinic Management is a Flask (Python) web application with a MySQL database. It is the **single service** of the course project **"One Service, Four Ways" (CET 322)**: the *same* application is deployed as (1) a virtual machine, (2) Docker containers, (3) Kubernetes (minikube) and (4) a hybrid of all three, and the four deployments are compared with **our own measurements**. The professor's PDF is the final authority. There are six people: the coordinator (team lead) and Members 1-5.

Facts about the application you need (checked in the code):

- The application listens on port **8000**. In container images it is started with `gunicorn --bind 0.0.0.0:8000 run:app` (existing `Dockerfile`). `python run.py` also uses port 8000.
- Configuration comes only from environment variables: `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE` (keep `false` while using plain HTTP), plus `ADMIN_EMAIL` and `ADMIN_PASSWORD` used **once** by `seed_admin.py` (password at least 12 characters). A `.env` file in the repository root is read automatically.
- `DATABASE_URL` format: `mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<HOST>:<PORT>/<DB_NAME>?charset=utf8mb4`. Only the host and the credentials change between stages. Special characters in the password must be URL-encoded.
- Tables are **not** created automatically. The MySQL database must exist (it is not created by the application), then run once: `flask --app run.py db upgrade`. Check the state with `flask --app run.py db current`.
- The first administrator is created with `python seed_admin.py`. Public registration creates **patients** only; doctors are created by an administrator.
- The login session is a signed cookie, so **every copy of the application must use the same `SECRET_KEY`** (otherwise users are logged out when requests reach another copy).
- No application code is changed in any stage. Use **synthetic data only** (PDF Sections 4 and 9).

## Repository map (checked against the real repository)

```text
carepoint-clinic-management/            <- repository root (GitHub: main)
├── app/                                actual application source code (Flask)  - NEVER modify
├── migrations/  tests/  notebook/      application support folders              - NEVER modify
├── run.py  config.py  seed_admin.py  requirements.txt                          - NEVER modify
├── Dockerfile  compose.yaml            existing baseline files (root)           - do not modify
├── k8s/deployment.yaml  k8s/service.yaml   existing baseline Kubernetes files   - do not modify (copy them, then edit your copy)
├── .dockerignore                       added by the coordinator (keeps secrets/venv out of the image)
├── .gitignore  .gitattributes          Git settings (.gitignore ignores .env and .env.*, venv/, __pycache__/)
├── application/                        DOCUMENTATION ONLY (not the application source)
│   ├── APPLICATION_GUIDE.md  ARCHITECTURE.md   protected - read only
│   ├── APPLICATION_GUIDE.pdf
│   └── screanshots/                    9 existing images (the folder name is spelled "screanshots" - do not rename)
├── stage-1-vm/        { config/  screenshots/  measurements/ }      owner: Member 1
├── stage-2-docker/    { config/  screenshots/  measurements/ }      owner: Member 2
├── stage-3-kubernetes/{ manifests/  screenshots/  measurements/ }   owner: Member 3
├── stage-4-hybrid/    { vm-config/  kubernetes/  screenshots/  measurements/ }   owners: Member 4 (vm-config/) and Member 5 (kubernetes/)
├── docs/team/         TEAM_WORK_PLAN.md  HOURS_LOG.md  members/member-0X-*.md
├── docs/report/       { diagrams/  presentation-video/  technical-report/ }   exists; filled later
├── measurements/      final-comparison.md is created later, after all stages are measured
└── README.md          root README: written LAST by the coordinator
```

Notes: there is **no** `.github/` folder (no CI workflow) in the repository. Four zero-byte files at the root (`8000`, `kubectl`, `New Text Document.txt`, `flask --app run.py db init`) are leftovers; ignore them and do not delete them.

## 1. Your role and objective

You own **Stage 2 - Containers** (PDF Table 4: *Container engineer*: "Stage 2: Dockerfile, images, network and volume"; 3 of 20 marks).

PDF requirements for Stage 2:
- Write a **Dockerfile** for the application and **build an image**.
- Run the application and the data store as **two containers on the same Docker network**.
- Keep the data in a **volume** so that it survives a container restart.
- Docker Compose may be used but is not required.

Full marks (PDF Table 8): working image, two containers communicating, and data kept in a volume.

Your image is reused: **Stage 3** runs it on Kubernetes and **Stage 4** "uses the image built in Stage 2" (PDF). Where your responsibility ends: when your Pull Request is merged and Members 3 and 5 have received the hand-off in Section 12.

## 2. Your branch and the files you own

**Branch:** `feature/stage-2-docker` (it already exists on GitHub; do not create other branches; never push stage work to `main`).

### Files you own

| File or folder | What goes there |
|---|---|
| `stage-2-docker/README.md` | **You create it** (no placeholder exists) |
| `stage-2-docker/config/` | Compose file (optional), environment **template**, helper notes. Real env files here are ignored by Git (`.env.*` / `.env`) - keep them local |
| `stage-2-docker/screenshots/` | Your screenshots |
| `stage-2-docker/measurements/measurements-stage-2.md` | Template (already created) - fill it in |

**Existing baseline files you must not change:** root `Dockerfile` (python:3.12-slim, installs `requirements.txt`, `COPY . .`, runs `gunicorn` on 8000) and root `compose.yaml` (one service `web`, container name `carepoint-web`, port 8000, `env_file: .env`, **no database, no volume**). That Compose file is not your Stage 2 deliverable: put your own Compose file in `stage-2-docker/config/`. The root `.dockerignore` is added by the coordinator; do not edit it. If you believe a change to a root file is needed, describe it in your Pull Request and the coordinator decides (`Pending Decision`).

## 3. Prerequisites and dependencies

- You have done **Branch -> Update from main**. Check that the file `.dockerignore` now exists in the repository root: `ls -a` (see the security warning below).
- Docker Engine or Docker Desktop installed (free for education). Note which one: Docker Desktop runs inside its own VM, which affects memory and disk numbers.
- **Starts independently**, in parallel with Member 1 (PDF Week 10).
- **Others depend on you:** Member 3 and Member 5 need the working image and the environment-variable list.
- Image name and tag convention: **`clinic-app:v1`**. This is the name already used by the repository's `k8s/deployment.yaml` (`image: clinic-app:v1`, `imagePullPolicy: IfNotPresent`), so Stages 3 and 4 can use it without changing that file. Status: `Verified` (from the repository).

## 4. Step-by-step plan

## SECURITY WARNING - read before you build anything

The root `Dockerfile` contains `COPY . .`. This copies **everything in the build folder** into the image. If your working folder contains a `.env` file or a `venv/` folder, they would be baked into the image, and **anyone who receives the image can read them** (an image is a stack of layers; deleting a file in a later layer does not remove it from the earlier layer). `venv/` would also make the image much larger and falsely inflate your disk measurement.

Rules:
1. The root `.dockerignore` (added by the coordinator) lists `.env`, `.env.*`, `venv/`, `.venv/`, `__pycache__/`, `.git` and the documentation folders so that they are **not** sent to the build. **Check it exists and still contains those lines before every build**: `cat .dockerignore`. Do not edit it; report problems to the coordinator.
2. Never put real passwords, keys or tokens in a `Dockerfile`, in `ENV`/`ARG` lines, or in files copied into the image (`docker history` shows them). Give secrets to the container **at run time** (`--env-file` or `-e`), never at build time.
3. Real env files stay on your computer. `.env`, `.env.docker` and similar names are ignored by Git, but **always** check the Changes tab before committing.
4. After building, prove the image is clean (Step 3 below) and take a screenshot.

## Steps (commands are standard examples; record what you really ran)

**1. Check the baseline** (from the repository root)
```bash
ls -a
cat .dockerignore
cat Dockerfile
```

**2. Build the image from the repository root**
```bash
docker build -t clinic-app:v1 .
docker images clinic-app:v1
```
Record the real build result, time and image size (including failures).

**3. Prove no secrets or venv are in the image**
```bash
docker run --rm clinic-app:v1 ls -a /app
docker history clinic-app:v1
```
The listing must show the application files and **no `.env`, no `venv`**. Screenshot it.

**4. Network and volume**
```bash
docker network create carepoint-net
docker volume create carepoint-mysql-data
```

**5. Local env file (never committed).** Create `stage-2-docker/config/.env.docker` with your own values:
```text
SECRET_KEY=<LONG_RANDOM_SECRET>
DATABASE_URL=mysql+pymysql://carepoint_user:<DB_PASSWORD>@carepoint-mysql:3306/carepoint?charset=utf8mb4
SESSION_COOKIE_SECURE=false
```
The host name in `DATABASE_URL` is the **database container's name** (`carepoint-mysql`), **not** `localhost`: inside a container `localhost` means the container itself.

**6. Start the database container**
```bash
docker run -d --name carepoint-mysql --network carepoint-net \
  -e MYSQL_ROOT_PASSWORD=<DB_ROOT_PASSWORD> -e MYSQL_DATABASE=carepoint \
  -e MYSQL_USER=carepoint_user -e MYSQL_PASSWORD=<DB_PASSWORD> \
  -v carepoint-mysql-data:/var/lib/mysql mysql:8.0
docker logs carepoint-mysql
```
Wait until the log says MySQL is ready for connections.

**7. Start the application container**
```bash
docker run -d --name carepoint-web --network carepoint-net \
  --env-file stage-2-docker/config/.env.docker -p 8000:8000 clinic-app:v1
```

**8. Create the tables and the first administrator (inside the container)**
```bash
docker exec carepoint-web flask --app run.py db upgrade
docker exec carepoint-web flask --app run.py db current
docker exec -e ADMIN_EMAIL='<ADMIN_EMAIL>' -e ADMIN_PASSWORD='<AT_LEAST_12_CHARACTERS>' carepoint-web python seed_admin.py
```

**9. Test in the host browser:** `http://localhost:8000/`. Register a synthetic patient, log in as the administrator, add a specialty and a doctor, log in as the patient and book an appointment.

**10. Persistence tests**
```bash
docker restart carepoint-mysql
docker rm -f carepoint-mysql
docker run -d --name carepoint-mysql --network carepoint-net -e MYSQL_ROOT_PASSWORD=<DB_ROOT_PASSWORD> -e MYSQL_DATABASE=carepoint -e MYSQL_USER=carepoint_user -e MYSQL_PASSWORD=<DB_PASSWORD> -v carepoint-mysql-data:/var/lib/mysql mysql:8.0
```
After each, log in again and check that the data is still there. **Never** run `docker volume rm carepoint-mysql-data` during the test (it deletes the data).

**11. Optional Docker Compose** - save as `stage-2-docker/config/docker-compose.yml`; variables are read from a local `.env` file next to it (ignored by Git):
```yaml
services:
  db:
    image: mysql:8.0
    container_name: carepoint-mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: carepoint
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - carepoint-mysql-data:/var/lib/mysql
    networks: [carepoint-net]
  web:
    build:
      context: ../..
      dockerfile: Dockerfile
    image: clinic-app:v1
    container_name: carepoint-web
    env_file: [.env.docker]
    ports: ["8000:8000"]
    depends_on: [db]
    networks: [carepoint-net]
volumes:
  carepoint-mysql-data:
networks:
  carepoint-net:
```
Run it with `docker compose up -d --build` from `stage-2-docker/config/`. Stop one way (plain commands **or** Compose) before using the other, because the container names are the same.

**12. Measurements** (Section 8). **13. Backup-video clip** (~30-45 s: containers running and the site in the browser). **14. README and submit.**

## 5. Configuration files and where they go

| File | Location | Notes |
|---|---|---|
| Compose file (optional) | `stage-2-docker/config/docker-compose.yml` | Build context `../..` (repository root) |
| Environment **template** | `stage-2-docker/config/carepoint.env.example` | Placeholders only (same three variables as Step 5, with `<...>` values) |
| Real env file | `stage-2-docker/config/.env.docker` (local only) | Ignored by Git and by `.dockerignore`; never commit it |
| Dockerfile | **Existing root `Dockerfile`** - unchanged | It satisfies the PDF's "Write a Dockerfile" once you have built and tested it; describe it in your README |

## 6. Tests and checkpoint

**Professor's Week 10 checkpoint (PDF Table 10) - Checkpoint 1:** *the two containers run and communicate, and data survives a restart.* The TA asks one member: **"What is the difference between an image and a container?"** (an image is the packaged, read-only template; a container is a running instance started from an image).

| # | Test | Pass condition | Status at start |
|---|---|---|---|
| 1 | Image build | `clinic-app:v1` is in `docker images` | Pending Execution |
| 2 | Image is clean | `ls -a /app` shows no `.env` and no `venv` | Pending Execution |
| 3 | Two containers running | `carepoint-web` and `carepoint-mysql` are `Up` | Pending Execution |
| 4 | Same network | `docker network inspect carepoint-net` lists both | Pending Execution |
| 5 | Application in host browser | Page opens on port 8000; login works (proves the app reaches the DB by name) | Pending Execution |
| 6 | Restart the containers | Data still present | Pending Execution |
| 7 | Remove and recreate the DB container (keep the volume) | Data still present | Pending Execution |

## 7. Screenshots

Save in `stage-2-docker/screenshots/`:

| File name (example) | Must show |
|---|---|
| `01-dockerignore-and-build.png` | `.dockerignore` content and the successful build |
| `02-docker-images.png` | `docker images` with `clinic-app:v1` and its size |
| `03-image-clean-check.png` | `ls -a /app` listing without `.env` / `venv` |
| `04-containers-running.png` | Both containers `Up`, with ports |
| `05-docker-network.png` | Network details showing both containers |
| `06-docker-volume.png` | The volume and its mount in the DB container |
| `07-application-running.png` | Browser on port 8000 |
| `08-persistence-test.png` | Data present after restart and after recreate |
| `09-measurement-evidence-NN.png` | Raw measurement output |

## Screenshot rules

- Screenshots must be **real**, taken by you from your own working implementation. Never reuse or invent one.
- Number them (`01-...png`, `02-...png`) with a descriptive name. Store them only in your stage's `screenshots/` folder (Stage 4 uses prefixes `m4-`, `m5-`, `joint-`).
- Show the whole window: the command you typed and its output; for the browser, include the address bar.
- Hide secrets. No passwords, tokens, `.env` contents, or connection strings with a password. Retake the shot if anything sensitive is visible.
- Use **synthetic data only** (invented names, e-mails and phone numbers). Do not type your real e-mail address or phone number into the application.
- In your README add a table: *file name -> what it proves*. A screenshot that is not explained is not evidence.

## 8. Measurements

Fill in `stage-2-docker/measurements/measurements-stage-2.md`. Stage 2 specifics:
- "The service" = the application container **and** the MySQL container. Record each separately and the sum.
- Measure 1: from stopped containers (`docker start carepoint-mysql carepoint-web` or `docker compose up -d`) until `/auth/login` answers. Say whether Docker Desktop was already running.
- Measure 2: image size (`docker images`) and volume size (`docker system df -v`). Report the application image and the MySQL image separately.
- Measure 3: `docker stats --no-stream` for both containers after 2 minutes idle. Say if you use Docker Desktop (its own VM memory is not included).
- Measure 4: `docker stop carepoint-web` (and, as a second try, `docker kill carepoint-web`). Record whether anything restarts it (a plain `docker run` does not, unless you add `--restart`) and the time to answer again after `docker start carepoint-web`.
- Measure 5: four application containers, for example `docker run` four times with different host ports (8001-8004) on the same network and the same `.env.docker`; count the commands. (With Compose: `docker compose up -d --scale web=4` needs the fixed `ports` mapping removed - record exactly what you did.)
- Measure 6: scratch change -> `docker build -t clinic-app:v2 .` -> `docker rm -f carepoint-web` -> run again; record steps, time and downtime. Do not commit the scratch change.

## Measurements (same definitions in every stage)

The PDF's comparison table (Table 7) needs five measures for VM, Containers, Kubernetes and Hybrid. The PDF's introduction also lists "the effort required to release a new version"; it is not a row of Table 7, so it is recorded as a sixth, supplementary measure. Use these definitions exactly, so the four stages can be compared fairly.

**Rules for everyone**
- Record the host computer (CPU, RAM, operating system) and the resources you gave the guest (VM RAM/CPU/disk, Docker Desktop limits, minikube CPU/memory) in the template.
- Close heavy programs before measuring. Do not change settings between runs.
- Do **three runs**. Write each run, then calculate the average yourself from the real numbers.
- Write the exact commands you used. The commands below are examples; record what you actually ran.
- Use real values only. If a measure does not apply write `Not applicable` and the reason. Uncollected cells stay `Pending Execution`.
- Readiness check: **a successful HTTP 200 from `/auth/login`**. (Verified from the code: `GET /` and `GET /auth/login` only render a page and do not query the database, so they prove the web process is up, not the database. A successful **login** with a synthetic account proves the database works.)

| # | Measure | Definition | Example tools (adapt and record) |
|---|---|---|---|
| 1 | Time to start the service | Seconds from issuing the start command(s), from a stopped state, until the first HTTP 200 from `/auth/login`. State whether the database was already running. | `time`, a `curl -s -o /dev/null -w "%{http_code}"` retry loop, or a stopwatch |
| 2 | Disk space used | Disk consumed because of this deployment. Report the platform layer and the application layer **separately** and say what is counted. Exclude the host OS and the tool binaries. | VM: size of the `.vdi` file on the host and `df -h` inside; Docker: `docker images`, `docker system df -v`; Kubernetes: `minikube ssh -- df -h`, image size |
| 3 | Memory used when idle | Memory used by the service after it has run for **at least 2 minutes with no requests**. Report each component and the sum, and say what is included. | `free -m`, `docker stats --no-stream`, `kubectl top pods` (needs `minikube addons enable metrics-server`) |
| 4 | Behaviour when the application is stopped | Stop **only the application** (not the database). Record: does anything restart it automatically, how many seconds until `/auth/login` answers again, and which manual steps were needed. | stop service / stop container / delete Pod |
| 5 | Effort to run four copies of the application | Get **four instances of the application component** (not the database) serving requests. Record the number of commands/steps, files created or edited, time taken, and extra memory used. | see your stage |
| 6 | Effort to release a new version (supplementary) | Make a harmless visible change (for example a text in a template) **in a scratch copy only - never commit it**. Record the steps, time and downtime until the new version is served. Revert the scratch change afterwards. | see your stage |

Template files are already prepared for you in the `measurements/` folder of your stage. Fill them in; do not rename them.

## 9. The README you write

Create `stage-2-docker/README.md` (no placeholder exists). Required sections:
1. Purpose
2. Environment (Docker version, Engine or Desktop, host)
3. Prerequisites
4. How the image is built (and a statement that the existing root `Dockerfile` is used; summarise what each line does)
5. **Security: what `.dockerignore` excludes and how you proved the image is clean**
6. Run steps (network, volume, containers or Compose) with the exact commands
7. **Environment-variable list and image name/tag** (`clinic-app:v1`) for Members 3 and 5
8. How the schema and administrator are created
9. Tests and results (table above)
10. Screenshots (table *file -> what it proves*)
11. Measurements summary
12. Troubleshooting, limitations
13. **AI use declaration** and **Open-source software and images used** (for example `python:3.12-slim`, `mysql:8.0`, Docker)
14. Status

## 10. Declarations and course duties

**AI-use declaration (PDF Section 9).** AI assistants are allowed, but their use must be declared in the report and you must be able to explain everything you submit. In your stage README add a section **"AI use declaration"** that lists: the tool, what you used it for, and what you checked or ran yourself. If you used none, write "No AI tools were used".

**Open-source acknowledgement (PDF Section 9).** In your stage README add **"Open-source software and images used"**: every tool, package and image you used, with its name and version as you actually installed it (for example Ubuntu Server, Nginx, MySQL, Docker image names, minikube, kubectl). The coordinator copies these into the report.

**Hours (PDF Section 5.1).** The target is about 4 hours per student per week. A team whose members regularly spend more than 6 hours each per week must tell the teaching assistant. Every week, send the coordinator your hours per task (or write them in your Pull Request description). The coordinator records them in `docs/team/HOURS_LOG.md`. You do not edit that file.

**D5 final demonstration (PDF Section 7.1).** Every member presents a segment or answers a question, and the teaching assistant asks at least one question to each member. Be able to explain **your stage and the whole system** in plain words. Which segment you present is `Pending Decision` (coordinator). The PDF's checkpoint questions for your stage are listed in "Tests and checkpoint" below.

**D6 backup video (PDF Table 5).** The ~3 minute video shows the service under each of the four models, and Stages 1 and 2 are evidenced by the video. Record a clean screen recording (about 30-45 seconds) of **your stage working**, keep the file on your computer (do not commit video files), and give it to the coordinator. Who assembles the final video is `Pending Decision`.

**D7 contribution statement (PDF Table 5).** Keep a short list of what you personally did (tasks, files, Pull Requests). Send it to the coordinator in Week 13 for the contribution table. Also send your own **confidential peer evaluation** of the other members to the coordinator privately, in the format the course team announces (the PDF says the submission channel is "to be announced"). Never put the peer evaluation in the repository. The file `CONTRIBUTIONS.md` is deliberately **not** created yet.

## 11. Commit, push and Pull Request

**What to commit:** only the files in "Files you own" plus your screenshots and measurement file. Nothing else.

**Commit message examples:**

- `Stage 2: add Docker Compose for app and MySQL`
- `Stage 2: document image security check and environment variables`
- `Stage 2: add network/volume screenshots`
- `Stage 2: add measurements and persistence test`

## How to submit your work (GitHub Desktop, step by step)

**Branch vs folder.** A *branch* is your own line of work inside the repository. A *folder* is only a directory of files. Creating a branch does not create a folder, and `Pull` / `Update from main` does not turn a branch into a folder: it copies new commits from `main` into the branch you are on. Your branch `feature/stage-2-docker` already exists on GitHub and is currently **behind `main`**, so you must update it first.

1. Open **GitHub Desktop**. Check that **Current Repository** is the CarePoint repository.
2. Click **Current Branch** and choose `feature/stage-2-docker`.
3. Click **Fetch origin**.
4. Menu **Branch -> Update from main**. This brings in the folders, the `.dockerignore`, and the documents the coordinator added to `main`. If GitHub Desktop reports conflicts, stop and message the coordinator.
5. Confirm the **Current Branch** label still shows `feature/stage-2-docker`.
6. Work only in the files you own (see "Files you own"). Do not edit anything else.
7. In the **Changes** tab review **every** file before committing. Never commit: `.env`, `.env.*`, passwords, tokens, keys, `venv/`, `__pycache__/`, VM disk files (`.vdi`, `.iso`), database dumps, or any file outside your folder. Screenshots must not show passwords.
8. Write a clear message in **Summary** (examples are listed below) and press **Commit to feature/stage-2-docker**.
9. Press **Push origin**.
10. Press **Create Pull Request** (or on github.com: *Pull requests -> New pull request*). Set **base = `main`**, **compare = `feature/stage-2-docker`**.
11. Title: `Stage 2: Docker image, two containers, network, volume, evidence and measurements`. In the description write: what you implemented; what you tested and the **real** result; which screenshots and measurement files are included; what is still `Pending Execution`; your hours for the week; and any change you needed outside your folder (there should be none).
12. Do **not** merge it yourself. The coordinator reviews and merges. If changes are requested, commit and push again on the same branch; the Pull Request updates automatically.
13. Never push your stage work directly to `main`.

## 12. Hand-off

**To Member 3 and Member 5** (message them and point to your README):
1. Image name and tag: `clinic-app:v1`, and how to get it onto their machine (build from `main` with the same `docker build -t clinic-app:v1 .`, or `docker save`/`docker load`; each machine needs its own copy, and for minikube Member 3 loads it into the cluster).
2. The environment variables the container needs (`SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE`) and the container port **8000**.
3. How the schema is created (`flask --app run.py db upgrade`) and the administrator (`python seed_admin.py`).
4. The security rule: build only from a clean checkout / with the `.dockerignore` in place.

**To the coordinator:** your Pull Request **before the Week 10 checkpoint**, your video clip and your hours.

**Evidence that the hand-off is complete:** your README shows the image running with only environment variables supplied; Member 3 confirms they can run the same image.

## 13. Definition of Done

- [ ] Image builds from the existing root `Dockerfile`; size recorded
- [ ] `.dockerignore` present; image proven free of `.env` and `venv`
- [ ] Two containers on one user-defined network, talking by container name
- [ ] Data kept in a Docker volume; persistence proven by restart and by recreate
- [ ] Application opens in the host browser; login works
- [ ] Environment-variable list and image name/tag documented for Members 3 and 5
- [ ] Screenshots saved, explained, no secrets
- [ ] `measurements-stage-2.md` filled with real values or `Not applicable` + reason
- [ ] README complete incl. AI-use and open-source sections; video clip given to the coordinator
- [ ] Pull Request opened from `feature/stage-2-docker` to `main`; Members 3 and 5 informed; hours sent

## 14. Risks and things you must NOT modify

- **Secrets in the image** (`COPY . .` + `.env` / `venv` in the build folder) - see the warning.
- Application container cannot reach MySQL: `localhost` used instead of the DB container name, or MySQL not ready yet.
- Pages fail because migrations were not run.
- Deleting the volume during a persistence test.
- Docker Desktop memory/disk figures include its own VM: say so.
- Using Compose and plain `docker run` together (name clashes).

**Do not modify:** application source, `Dockerfile`, `compose.yaml`, `k8s/`, `.dockerignore`, other stage folders, `docs/`, `application/`, root `README.md`.

## 15. PDF requirements covered by this file

| PDF requirement | Where it is covered here | Status |
|---|---|---|
| Stage 2: Dockerfile and image | Steps 1-3 (existing root Dockerfile, built and tested) | `Pending Execution` |
| Stage 2: two containers on the same network | Steps 4-8, test 4 | `Pending Execution` |
| Stage 2: data in a volume that survives a restart | Step 10, tests 6-7 | `Pending Execution` |
| Docker security (no secrets / venv in the image) | Security warning, test 2 | `Pending Execution` |
| Week 10 Checkpoint 1 | Tests section | `Pending Execution` |
| Table 7 measures + release effort | Measurements | `Pending Execution` |
| D5/D6/D7, AI and open-source declarations, hours | Declarations section | `Pending Execution` |

## Reusable instruction for an AI assistant

If you ask Claude (or another assistant) for help, paste this first and then give it **this file**:

> 1. Read this member task file completely first.
> 2. Inspect the actual repository files before suggesting any change. Do not assume that a file exists. (For example, there is no `.github/` folder.)
> 3. Work only inside my assigned branch and folder. Do not touch another member's files.
> 4. Never modify `app/`, `run.py`, `config.py`, `migrations/`, `tests/`, `Dockerfile`, `compose.yaml`, `k8s/`, or `application/APPLICATION_GUIDE.md` and `application/ARCHITECTURE.md`.
> 5. Never invent credentials, IP addresses, ports, commands, versions, screenshots, measurements, or test results. If something is unknown, write `Pending Execution` or `Pending Decision`.
> 6. Explain every command and configuration change in simple words before I run it, and tell me what output to expect.
> 7. Never put real passwords, tokens or `.env` contents into files, screenshots, commit messages or Pull Requests. Use placeholders such as `<DB_PASSWORD>` and `<VM_IP>`.
> 8. Do not say a step succeeded until I have run it and pasted the real output.
> 9. Use only these status words: Verified, Needs Correction, Missing, Pending Decision, Pending Execution.
