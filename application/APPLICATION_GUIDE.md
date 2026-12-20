# CarePoint Clinic Management: Application Guide

| | |
|---|---|
| **Document** | Application Guide |
| **Project** | CarePoint Clinic Management (Cloud Computing university project) |
| **Version / date** | 1.0, 21 November 2026 |
| **Scope** | The application, its MySQL database, and the local Docker database setup. It does not describe the four deployment stages (VM, Docker, Kubernetes, Hybrid). |
| **Companion document** | `ARCHITECTURE.md` (how the system is built) |

## How to read this document

Every important statement carries a status label, so you can see how sure we are.

- **[VERIFIED]**: confirmed by a file, the source code, or command output collected for this project. The evidence code (E1 to E6) is shown next to it.
- **[INFERRED]**: a logical conclusion from verified facts. It was not tested directly.
- **[NOT VERIFIED]**: there is no evidence yet. The team must confirm it before relying on it.

| Code | Evidence source |
|---|---|
| E1 | File-by-file comparison of the original ZIP and the modified ZIP |
| E2 | Reading the source code, configuration, migrations and tests of the modified project |
| E3 | Git history stored in the modified ZIP (4 commits) and the GitHub commit-list screenshot |
| E4 | Terminal output from the owner's MacBook: Docker version, containers, images, networks, volume |
| E5 | Terminal output from the owner's MacBook: the `.env` file checked with secrets hidden |
| E6 | Test run and route listing done in a clean Linux copy of the project (Python 3.12.3), not on the owner's Mac |

> **Secrets rule:** this document never shows a password, a `SECRET_KEY`, or any other credential. Placeholders such as `<DB_ROOT_PASSWORD>` are used instead.

## Contents

1. Summary
2. What CarePoint is
3. Original project and actual modifications
4. Implemented features
5. Technologies and dependencies
6. Environment variables
7. Database: structure, MySQL container, volume and connection
8. How to configure and run the application
9. Original setup compared with the modified setup
10. Testing and verification results
11. Known limitations
12. Items still to be verified
13. Glossary

---

## 1. Summary

- **CarePoint** is a Flask web application for a small clinic with three kinds of users: patients, doctors and administrators.
- **The application code was not changed.** Every file in `app/`, `tests/`, `migrations/`, `config.py`, `run.py`, `seed_admin.py` and `requirements.txt` is identical to the original project **[VERIFIED, E1]**.
- **The real modifications are outside the Flask code:**
    - a new project folder structure for the course work, plus Git settings **[VERIFIED, E1, E3]**;
    - a **MySQL 8.0 Docker container** named `carepoint-db` with a **Docker volume** named `carepoint-data` for persistent data **[VERIFIED, E4]**;
    - a local `.env` file that points the application to that container at `127.0.0.1:3306`, database `carepoint` **[VERIFIED, E5]**.
- The container, the volume and the `.env` file are **not stored in the Git repository**, which is why a ZIP comparison shows no difference for them.
- **Tests:** 25 of 25 passed in a clean Linux copy. They use in-memory SQLite, so they do not prove that the application works with the Docker MySQL database **[VERIFIED, E6]**.
- **Not yet verified:** the application running against the Docker MySQL database, the migration status, the tables inside MySQL, the exact command used to create the container, and screenshots of the running application (Section 12).

## 2. What CarePoint is

CarePoint Clinic Management is a small web application written in Python with the Flask framework **[VERIFIED, E2]**. It lets a clinic manage:

- **Patients**, who register, book appointments, fill in a care intake form, and chat with their doctor about an appointment.
- **Doctors**, who see their appointments and change their status.
- **Administrators**, who manage doctors, specialties, patients, appointments and flagged messages.

The project README says this is a learning project, not a medical product, and that real patient data must never be stored in it **[VERIFIED, E2]**. Use only invented (synthetic) data.

## 3. Original project and actual modifications

### 3.1 The original open-source project

| Question | Answer |
|---|---|
| Name | CarePoint Clinic Management **[VERIFIED, E2]** |
| Original files | `carepoint-clinic-management-main.zip`, a GitHub download of the `main` branch. The ZIP comment records commit `30c82f7c11c647e56cbadad121167bfc0aa0a2df` **[VERIFIED, E1]** |
| License | MIT License, "Copyright (c) 2026 cypressworld" (file `LICENSE`, unchanged in the modified project) **[VERIFIED, E1]** |
| Original repository URL | **[NOT VERIFIED]** The ZIP does not contain the web address. Add the exact URL here before submission, because open-source software must be acknowledged. |
| Our repository | Remote `Salah-101/carepoint-clinic-management` on GitHub **[VERIFIED, E3]** |

### 3.2 Comparison of the two ZIP files

| Category | Result | Evidence |
|---|---|---|
| Flask application code (`app/`) | **Identical**: no file added, changed or deleted | E1 |
| Tests (`tests/`), migrations (`migrations/`) | **Identical** | E1 |
| `config.py`, `run.py`, `seed_admin.py`, `requirements.txt` | **Identical** | E1 |
| `Dockerfile`, `compose.yaml`, `k8s/*.yaml`, `vercel.json` | **Identical** | E1 |
| `README.md`, `LICENSE`, `notebook/` | **Identical** | E1 |
| Added | `application/`, `docs/`, `stage-1-vm/`, `stage-2-docker/`, `stage-3-kubernetes/`, `stage-4-hybrid/` (each stage has `config/`, `measurements/`, `screenshots/`). They contain only empty `.gitkeep` files. Also `.gitattributes`. | E1, E3 |
| Modified | `.gitignore` was rewritten (details in Section 3.3, item B) | E1 |
| Not present in the modified project | `.github/workflows/coinpoint-ci-cd.yaml`, `.dockerignore`, `.env.example`. They exist in the original, but they are absent from the first baseline commit of our repository. The reason is not stated anywhere. | E1, E3 |

### 3.3 Actual modifications

**Application code changes: none** **[VERIFIED, E1]**. The list below covers project organization, Git settings and the Docker/database setup.

| | Modification | What it does | Evidence |
|---|---|---|---|
| A | **Course folder structure**: `application/`, `docs/`, four `stage-*` folders | Prepares places for the application documents and for each deployment stage. The folder names suggest this purpose. The folders are empty placeholders. | **[VERIFIED]** E1, E3 |
| B | **Git settings**: new `.gitattributes` (`* text=auto`, normalizes line endings). `.gitignore` rewritten: it now also ignores `.DS_Store`, `.env.*`, `env/`, `*.log` and `*$py.class`. It no longer lists `*.db`, `instance/`, `.pytest_cache/`, `.coverage` and `htmlcov/`. | `.DS_Store` is a macOS file, which fits a Mac workflow. Side effect: because `.env.*` is ignored, a future `.env.example` would be ignored by Git too. | **[VERIFIED]** E1 |
| C | **MySQL 8.0 database container** `carepoint-db`, started from the image `mysql:8.0`, port `3306` published to the Mac | Gives the application a real MySQL server in Docker instead of a locally installed MySQL (the README used XAMPP on Windows). | **[VERIFIED]** E4 |
| D | **Docker volume** `carepoint-data`, mounted inside the container at `/var/lib/mysql` | Keeps the database files outside the container, so the data survives when the container is removed or recreated. | **[VERIFIED]** E4. The purpose follows from MySQL's data folder being `/var/lib/mysql` **[INFERRED]** |
| E | **`.env` configuration**: `DATABASE_URL` points to user `root`, host `127.0.0.1`, port `3306`, database `carepoint` | Connects the Flask application to the MySQL container through the published port. | **[VERIFIED]** E5 (password hidden) |
| F | **Flask image built** as `carepoint-clinic-management-main-web:latest` (298 MB) | A Docker image of the web application exists on the Mac. No web container exists now. | **[VERIFIED]** E4 |

**Why a ZIP comparison cannot show C, D, E and F.** A Docker container and a Docker volume live inside Docker, not in the project folder. The `.env` file is deliberately excluded from Git. The repository files `Dockerfile` and `compose.yaml` are the same as in the original, and `compose.yaml` contains only a `web` service, with no MySQL service and no volume. So these changes were made by commands on the Mac, and their evidence is the terminal output (E4, E5), not the ZIP.

**How the container was started** is **[NOT VERIFIED]**. The container has no Docker Compose labels, which suggests it was not started by Docker Compose **[INFERRED, E4]**. The exact `docker run` command was not recorded.

### 3.4 Other files that look unusual (all inherited)

The project root contains four **zero-byte files**: `8000`, `kubectl`, `New Text Document.txt` and `flask --app run.py db init`. They exist in the original project too **[VERIFIED, E1]**, so they are not part of our modifications. They look like accidental results of a command typed with `>` **[INFERRED]**.

## 4. Implemented features

Everything in this table was read from the code **[VERIFIED, E2]**. The application has **25 URL routes** (static files not counted) **[VERIFIED, E6]**.

| Area | Feature | Code location |
|---|---|---|
| Public | Landing page `/` | `app/main/` |
| Authentication | Patient self-registration (patients only), login, logout (POST with CSRF token), password hashes, role checks on the server | `app/auth/` |
| Patient | Dashboard, profile, request an appointment (past dates and double-booking of the doctor or the patient are rejected), view appointment details | `app/patient/` |
| Intake | Care intake form (symptoms, duration, previous illness). If the patient picks a specialty, the app suggests one doctor of that specialty who is not suspended. It is a suggestion, not a diagnosis. | `app/communication/` |
| Messaging | Chat between the patient and the assigned doctor for each appointment. Messages containing any of 8 listed keywords are flagged for administrator review. | `app/communication/` |
| Doctor | Dashboard and status change of own appointments (`scheduled`, `confirmed`, `completed`, `cancelled`) | `app/doctor/` |
| Admin | Dashboard; create, edit and delete doctors; suspend or restore doctors; manage specialties; list patients and appointments; review flagged messages | `app/admin/`, `app/communication/` |
| Safe saving | Database saves are wrapped: if a save fails, the change is rolled back and the user sees a message | `app/database.py` |
| Schema history | Two migrations: clinic tables, then intake, messaging and doctor suspension | `migrations/versions/` |
| Tests | 25 tests in 7 test files | `tests/` |

## 5. Technologies and dependencies

| Item | Detail | Evidence |
|---|---|---|
| Language | Python. The `Dockerfile` uses `python:3.12-slim`. The virtual environment included in the ZIP was created with Python **3.14.3**. Tests were run with 3.12.3. Which version the team uses day to day is **[NOT VERIFIED]**. | E2, E6 |
| Web framework | Flask 3.1.3, Jinja2 3.1.6 (HTML templates), Werkzeug 3.1.9 (password hashing) | E2, E6 |
| Database layer | Flask-SQLAlchemy 3.1.1, SQLAlchemy 2.1.3 | E2 |
| Migrations | Flask-Migrate 4.1.0, Alembic 1.20.0 | E2 |
| Forms and CSRF | Flask-WTF 1.3.0, WTForms 3.2.2, email-validator 2.3.0 | E2 |
| MySQL driver | PyMySQL 1.2.3 | E2 |
| Configuration | python-dotenv 1.2.4 (reads `.env`) | E2 |
| Production server | `gunicorn`, **not pinned** to a version (version 27.0.1 was installed in the clean copy at test time) | E2, E6 |
| Testing | pytest 9.1.1 | E2 |
| Database server | MySQL 8.0 in the Docker image `mysql:8.0` (1.09 GB image) | E4 |
| Docker | Docker version 29.9.3 on the owner's Mac | E4 |
| Front end | Server-rendered Jinja2 templates (20 HTML files) and one stylesheet, `app/static/css/style.css` | E2 |

## 6. Environment variables

The application reads its settings from environment variables. `config.py` loads a `.env` file automatically **[VERIFIED, E2]**.

| Variable | Purpose | Default in `config.py` | Owner's `.env` (E5) |
|---|---|---|---|
| `SECRET_KEY` | Signs the session cookie and CSRF tokens | An insecure development value | Present, value hidden |
| `DATABASE_URL` | Database connection string | `mysql+pymysql://root:@localhost:3306/carepoint?charset=utf8mb4` (root, empty password) | Present: user `root`, host `127.0.0.1`, port `3306`, database `carepoint`, `charset=utf8mb4`, password hidden |
| `SESSION_COOKIE_SECURE` | If `true`, the browser sends the cookie only over HTTPS | `false` | `false` (correct for plain HTTP) |
| `ADMIN_EMAIL` | Used only by `seed_admin.py` to create the first administrator | none | Present, value hidden |
| `ADMIN_PASSWORD` | Same as above. Must have at least 12 characters. | none | Present, value hidden |

Facts about the owner's `.env` file **[VERIFIED, E5]**: the file exists, is 210 bytes, was last changed on 18 Nov 2026 at 18:19, and contains exactly these five variable names.

**Variables of the MySQL container.** The container has `MYSQL_ROOT_PASSWORD` and `MYSQL_DATABASE` set (names only, values hidden) **[VERIFIED, E4]**. The database name set in the container must match the database name in `DATABASE_URL`. Whether they match is **[NOT VERIFIED]** because the container value was hidden.

**Two practical notes**

1. The README says `ADMIN_EMAIL` and `ADMIN_PASSWORD` are temporary and should be removed from `.env` after the first administrator is created. They are still in the owner's `.env` **[VERIFIED, E5]**. Removing them after the admin exists is recommended.
2. The original `.env.example` is not in the modified project. A placeholder-only template you can copy into a new `.env`:

```text
SECRET_KEY=<LONG_RANDOM_SECRET>
DATABASE_URL=mysql+pymysql://root:<DB_ROOT_PASSWORD>@127.0.0.1:3306/carepoint?charset=utf8mb4
SESSION_COOKIE_SECURE=false
# Only while creating the first administrator, then remove:
ADMIN_EMAIL=<ADMIN_EMAIL>
ADMIN_PASSWORD=<AT_LEAST_12_CHARACTERS>
```

If the password contains special characters (for example `@` or `/`), it must be URL-encoded inside `DATABASE_URL`.

## 7. Database: structure, MySQL container, volume and connection

### 7.1 Database structure

The models define **7 tables** **[VERIFIED, E2]**: `users`, `patients`, `doctors`, `specialties`, `appointments`, `intakes`, `messages`. They are created by two migrations: `3b4bf7b52342` (users, patients, doctors, specialties, appointments) and `b7ccfe31a1ae` (adds `is_suspended` to doctors, and the `intakes` and `messages` tables) **[VERIFIED, E2]**.

Tables are **not** created automatically when the application starts. You must run the migrations once. The relationships between tables are explained in `ARCHITECTURE.md`.

Whether these tables exist inside the Docker MySQL database right now is **[NOT VERIFIED]**.

### 7.2 The MySQL container (observed settings)

| Setting | Value | Evidence |
|---|---|---|
| Container name | `carepoint-db` | E4 |
| Image | `mysql:8.0` | E4 |
| Published port | Host `3306` to container `3306` (shown on all host addresses, IPv4 and IPv6) | E4 |
| Restart policy | `no`: it does **not** start again by itself after Docker or the Mac restarts | E4 |
| Network | Default `bridge` network only. No custom network exists. | E4 |
| Volume | `carepoint-data` mounted at `/var/lib/mysql` | E4 |
| Environment variable names | `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE` (values hidden) | E4 |
| Compose labels | None (labels were empty), so it was probably not started by Docker Compose | E4, **[INFERRED]** |
| Status when checked | "Up 2 seconds": it had just been started. Whether it is running **now** is **[NOT VERIFIED]**. | E4 |

### 7.3 The Docker volume and persistent storage

A Docker **volume** is a storage area managed by Docker, outside any container. Here the volume `carepoint-data` is mounted at `/var/lib/mysql`, the folder where MySQL keeps its database files **[VERIFIED, E4]**. The volume uses the `local` driver and was created on 2026-11-18 at 16:05:13 UTC **[VERIFIED, E4]**.

What this means for you **[INFERRED]**:

- Stopping or deleting the **container** does not delete the database. A new container that mounts the same volume sees the same data.
- Deleting the **volume** deletes the database. Never remove `carepoint-data` unless you want to lose all data.

### 7.4 How the application connects to MySQL

```mermaid
flowchart TB
    ENV[".env<br/>DATABASE_URL"] --> CFG["config.py<br/>SQLALCHEMY_DATABASE_URI"]
    CFG --> APP["Flask app<br/>SQLAlchemy + PyMySQL"]
    APP -- "TCP 127.0.0.1:3306" --> PORT["Mac port 3306<br/>published by Docker"]
    PORT --> DB[("Container carepoint-db<br/>MySQL 8.0")]
    DB --- VOL[("Volume carepoint-data<br/>/var/lib/mysql")]
```

*Figure 1: Connection path from the Flask application to MySQL. Verified parts: the `.env` settings, the published port, the container and the volume (E2, E4, E5).*

The steps are:

1. `config.py` reads `DATABASE_URL` from the environment or `.env` and stores it as `SQLALCHEMY_DATABASE_URI` **[VERIFIED, E2]**.
2. Flask-SQLAlchemy opens connections with the PyMySQL driver **[VERIFIED, E2]**.
3. The host in `.env` is `127.0.0.1`, which means "this computer" **[VERIFIED, E5]**. Docker forwards port `3306` of the Mac to the container **[VERIFIED, E4]**.
4. So an application **running directly on the Mac** (for example `python run.py`) can reach the database. That the application actually started and connected this way is **[NOT VERIFIED]**.

## 8. How to configure and run the application

These steps are built from the README, the code, and the verified Docker settings. The complete run on the owner's Mac has **not** been verified, so treat this as the intended procedure and confirm each step. Run commands in a terminal inside the project root folder.

```mermaid
flowchart TD
    A["1. Start MySQL container"] --> B["2. Activate venv, install requirements"]
    B --> C["3. Check .env"]
    C --> D["4. Create tables: db upgrade"]
    D --> E["5. Create first admin (once)"]
    E --> F["6. Start the app: python run.py"]
    F --> G["7. Open http://127.0.0.1:8000"]
```

*Figure 2: Order of the setup steps.*

**Step 1: Start the MySQL container.** It already exists, so start it. Because its restart policy is `no`, do this after every restart of Docker or the Mac.

```bash
docker start carepoint-db
docker ps
```

`docker ps` should list `carepoint-db` with port `3306`. Wait a few seconds so MySQL can finish starting.

If the container no longer exists, it can be created again. The original command was not recorded, so this is an **equivalent command rebuilt from the inspected settings**, not a copy of what was run. Use your own password, and use the same one in `DATABASE_URL`:

```bash
docker run -d --name carepoint-db \
  -e MYSQL_ROOT_PASSWORD=<DB_ROOT_PASSWORD> \
  -e MYSQL_DATABASE=carepoint \
  -p 3306:3306 \
  -v carepoint-data:/var/lib/mysql \
  mysql:8.0
```

**Step 2: Python environment.** The project already contains a `venv/` folder. Activate it, or create a new one:

```bash
python3 -m venv venv          # only if venv/ does not exist
source venv/bin/activate
pip install -r requirements.txt
```

**Step 3: Check `.env`.** Make sure the five variables from Section 6 exist, and that the password in `DATABASE_URL` matches the container's root password.

**Step 4: Create the tables.** This changes the database, so run it only against the database you intend to use. To see the current migration state first (read-only):

```bash
flask --app run.py db current
flask --app run.py db upgrade
```

**Step 5: Create the first administrator (once).** Make sure `ADMIN_EMAIL` and `ADMIN_PASSWORD` are in `.env`, then run:

```bash
python seed_admin.py
```

It prints "Administrator created." Afterwards remove the two `ADMIN_*` lines from `.env`.

**Step 6: Start the application.**

```bash
python run.py
```

**Step 7: Open the application.** Go to `http://127.0.0.1:8000`. The code listens on port **8000** **[VERIFIED, E2]**. The README says port 5000, which is out of date.

**Run the tests** (no MySQL needed, they use in-memory SQLite):

```bash
python -m pytest -q
```

**Stop everything.** Press `Ctrl+C` in the terminal running the app. To stop the database: `docker stop carepoint-db`. The data stays in the volume.

**Useful check (read-only).** This opens a MySQL prompt and asks for the password, so no password is typed in the command:

```bash
docker exec -it carepoint-db mysql -u root -p carepoint -e "SHOW TABLES;"
```

## 9. Original setup compared with the modified setup

| Topic | Original project | Modified setup | Evidence |
|---|---|---|---|
| Computer used | Windows with PowerShell (README) | MacBook with VS Code (stated by the owner) | E2 |
| MySQL server | XAMPP MySQL, database created in phpMyAdmin (README) | MySQL 8.0 Docker container `carepoint-db` | E2, E4 |
| Default login | `root`, no password, `localhost:3306` (`config.py`) | `root` with a password, `127.0.0.1:3306` (value hidden) | E2, E5 |
| Where data lives | In XAMPP's own data folder | In the Docker volume `carepoint-data` | E2, E4 |
| Repository files for the database | None: no MySQL service in `compose.yaml` | None: the setup is not in the repository (unchanged `compose.yaml`) | E1 |
| Flask code | Original | Identical | E1 |
| Project folders | Application only | Plus `application/`, `docs/` and four `stage-*` folders | E1 |

## 10. Testing and verification results

| Check | Result | Where it ran | Evidence |
|---|---|---|---|
| Install `requirements.txt` | Succeeded | Clean Linux copy, Python 3.12.3 | E6 |
| `python -m pytest -q` | **25 passed** in 6.81 s | Clean Linux copy, Python 3.12.3, in-memory SQLite | E6 |
| Application loads and registers routes | 25 routes listed: `main` 1, `auth` 3, `patient` 4, `doctor` 2, `admin` 11, `communication` 4 | Clean Linux copy, temporary SQLite URL | E6 |
| Docker installed | Docker version 29.9.3 | Owner's Mac | E4 |
| Database container exists | `carepoint-db`, `mysql:8.0`, port 3306, volume `carepoint-data` | Owner's Mac | E4 |
| `.env` file | Exists with 5 variable names, database URL points to `127.0.0.1:3306/carepoint` | Owner's Mac | E5 |

**Tests by file** (25 in total) **[VERIFIED, E6]**:

| File | Tests |
|---|---|
| `test_admin.py` | 3 |
| `test_appointments.py` | 6 |
| `test_auth.py` | 5 |
| `test_authorization.py` | 4 |
| `test_communication.py` | 5 |
| `test_database_feedback.py` | 1 |
| `test_pages.py` | 1 |

**What these results do not prove:**

- The tests use SQLite, so they say nothing about MySQL, Docker or the migrations on a real MySQL database.
- The test run was not done on the owner's Mac.
- The application was not started and no page was opened during this review.

**Screenshots.** The only screenshot supplied is the GitHub commit list. It shows four commits, which match the Git history in the ZIP **[VERIFIED, E3]**: `Initial commit`, `Initial commit - CarePoint application baseline`, `Add project documentation structure` and `add_application_and_docs_folder`. It is evidence of the Git history only. It does not show the running application or any deployment stage. No screenshots of the running application were supplied, so none are included here.

## 11. Known limitations

1. **The database setup is not in the repository.** The container, the volume and `.env` exist only on the owner's Mac. A teammate cannot recreate them from the repository alone **[VERIFIED, E1, E4]**.
2. **The command that created the container was not recorded** (Section 3.3).
3. **The container does not restart automatically** (restart policy `no`) **[VERIFIED, E4]**.
4. **Port 3306 is published on all host addresses** (`0.0.0.0` and `[::]`) **[VERIFIED, E4]**. For a local project it is safer to publish it to `127.0.0.1` only. This is a recommendation.
5. **The application connects as `root`** **[VERIFIED, E5]**. A separate database user with limited rights would be safer.
6. **The host `127.0.0.1` in `.env` works for an app running on the Mac, but not inside a Docker container**, where `127.0.0.1` means the container itself **[INFERRED]**. The Flask image `carepoint-clinic-management-main-web` exists, but no web container exists now. There is no evidence that the web container was tested with this database. There is no custom Docker network joining the two **[VERIFIED, E4]**.
7. **There is no `.dockerignore`, and the `Dockerfile` uses `COPY . .`** **[VERIFIED, E1, E2]**. A new image build would probably copy `.env` and the `venv/` folder into the image **[INFERRED]**. This can leak secrets and makes the image larger.
8. **`ADMIN_EMAIL` and `ADMIN_PASSWORD` are still in `.env`** **[VERIFIED, E5]**.
9. **The README is partly out of date.** It describes Windows and XAMPP, uses port 5000 instead of 8000, and links to `lesson2.text` at the project root, but the file is in `notebook/` **[VERIFIED, E2]**.
10. **`gunicorn` is not pinned**, so image rebuilds on different days can install different versions **[VERIFIED, E2]**.
11. **Different Python versions**: Docker uses 3.12, while the included `venv/` was made with 3.14.3 **[VERIFIED, E2]**.
12. **`.gitignore` blocks `.env.*`**, so a future `.env.example` would be ignored by Git unless forced **[VERIFIED, E1]**.
13. **No health-check URL.** The route list has no `/health` page **[VERIFIED, E6]**. Use an existing page such as `/` for checks.
14. **Simple keyword flagging.** Only 8 fixed words are matched, so it is a teaching feature, not clinical monitoring **[VERIFIED, E2]**.
15. **Learning project.** Use synthetic data only **[VERIFIED, E2]**.

## 12. Items still to be verified

| # | Item | Safe way to check | Status |
|---|---|---|---|
| 1 | Container is running now | `docker ps` | **[NOT VERIFIED]** |
| 2 | Database name set in the container matches `carepoint` | Open a MySQL prompt as in Section 8 and run `SHOW DATABASES;` | **[NOT VERIFIED]** |
| 3 | Migration state of the Docker database | `flask --app run.py db current` | **[NOT VERIFIED]** |
| 4 | Tables exist in MySQL | `SHOW TABLES;` | **[NOT VERIFIED]** |
| 5 | The application starts and connects to MySQL | `python run.py`, then open `http://127.0.0.1:8000` | **[NOT VERIFIED]** |
| 6 | Tests pass on the owner's Mac | `python -m pytest -q` | **[NOT VERIFIED]** |
| 7 | Exact command that created the container | Ask the person who ran it, or check the terminal history | **[NOT VERIFIED]** |
| 8 | Upstream repository URL | Copy it from the original GitHub page | **[NOT VERIFIED]** |
| 9 | Screenshots of the running application | Capture them from the running app, with no secrets visible | **[NOT VERIFIED]** |

## 13. Glossary

| Term | Meaning |
|---|---|
| Blueprint | A group of related Flask routes, for example all admin pages |
| Migration | A versioned script that creates or changes database tables |
| Container | A running, isolated program started from a Docker image |
| Image | A packaged template used to start containers |
| Volume | Docker-managed storage that outlives a container |
| Port publishing | Making a container port reachable on the host computer |
| CSRF token | A hidden form value that protects forms from forged requests |
| Synthetic data | Invented data that does not describe real people |
