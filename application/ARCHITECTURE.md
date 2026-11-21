# CarePoint Clinic Management: Architecture

| | |
|---|---|
| **Document** | Architecture |
| **Project** | CarePoint Clinic Management (Cloud Computing university project) |
| **Version / date** | 1.0, 21 November 2026 |
| **Scope** | How the application and its local MySQL/Docker database are built and how the parts talk to each other. It is not a design of the four deployment stages. |
| **Companion document** | `APPLICATION_GUIDE.md` (features, setup steps, test results) |

## How to read this document

Every important statement carries a status label.

- **[VERIFIED]**: confirmed by a file, the source code, or command output collected for this project. The evidence code (E1 to E6) is shown next to it.
- **[INFERRED]**: a logical conclusion from verified facts. It was not tested directly.
- **[NOT VERIFIED]**: there is no evidence yet.

| Code | Evidence source |
|---|---|
| E1 | File-by-file comparison of the original ZIP and the modified ZIP |
| E2 | Reading the source code, configuration, migrations and tests of the modified project |
| E3 | Git history stored in the modified ZIP and the GitHub commit-list screenshot |
| E4 | Terminal output from the owner's MacBook: Docker version, containers, images, networks, volume |
| E5 | Terminal output from the owner's MacBook: the `.env` file checked with secrets hidden |
| E6 | Test run and route listing done in a clean Linux copy of the project (Python 3.12.3) |

> **Secrets rule:** no password, `SECRET_KEY` or other credential appears in this document.

## Contents

1. System overview
2. Folder structure
3. Flask application architecture
4. Blueprints and module responsibilities
5. Database tables and relationships
6. MySQL architecture and connection flow
7. Docker containers and volumes
8. Request flow
9. Authentication and user roles
10. Configuration files
11. Architecture limitations
12. Items still to be verified

---

## 1. System overview

CarePoint has **two main parts** **[VERIFIED, E2, E4]**:

1. **The web application**: a Flask program (Python) that shows HTML pages and handles forms.
2. **The database**: a MySQL 8.0 server running in a Docker container named `carepoint-db`. Its files are stored in the Docker volume `carepoint-data`.

Users only talk to the web application. The web application is the only part that talks to the database.

```mermaid
flowchart TB
    U["Browser<br/>patient / doctor / admin"] -- "HTTP, port 8000" --> F["Flask application<br/>run.py, create_app()"]
    E[".env file<br/>SECRET_KEY, DATABASE_URL"] -. "read by config.py" .-> F
    F -- "SQLAlchemy + PyMySQL<br/>127.0.0.1:3306" --> C[("Docker container<br/>carepoint-db, MySQL 8.0")]
    M["db upgrade<br/>Flask-Migrate"] -. "creates tables" .-> C
    S["seed_admin.py<br/>run once"] -. "inserts first admin" .-> C
    C --- V[("Docker volume<br/>carepoint-data")]
```

*Figure 1: System overview. Verified parts: the port, the container, the volume, and the settings in `.env`. That the Flask process runs on the Mac host and reaches the container through `127.0.0.1:3306` is the expected setup **[INFERRED]**. A complete start of the application has not been verified (Section 12).*

The application keeps no business data in its own process. The logged-in user is stored in a signed **session cookie**, and all clinic data is stored in MySQL **[VERIFIED, E2]**.

## 2. Folder structure

The project folder after our modifications **[VERIFIED, E1, E2]**. Items marked *(added)* are new compared with the original. Everything else is identical to the original.

```text
carepoint-clinic-management/
├── app/                      Flask application package
│   ├── __init__.py           create_app() factory, registers blueprints
│   ├── extensions.py         shared db, migrate, csrf objects
│   ├── database.py           commit_with_feedback() helper
│   ├── main/                 home page blueprint
│   ├── auth/                 register, login, logout, decorators, forms
│   ├── patient/              patient pages and forms
│   ├── doctor/               doctor pages
│   ├── admin/                administrator pages and forms
│   ├── communication/        intake, messaging, message review
│   ├── models/               7 database models
│   ├── templates/            20 Jinja2 HTML files
│   └── static/css/           style.css
├── migrations/               Alembic scripts (2 versions)
├── tests/                    pytest tests (7 test files + conftest.py)
├── notebook/                 learning notes
├── k8s/                      Kubernetes manifests (deployment, service)
├── application/   (added)    placeholder for application documents
├── docs/          (added)    placeholder
├── stage-1-vm/ ... stage-4-hybrid/ (added)   empty stage folders
├── config.py                 reads environment variables
├── run.py                    starts the app on port 8000
├── seed_admin.py             creates the first administrator
├── requirements.txt          Python dependencies
├── Dockerfile                image of the web application
├── compose.yaml              Docker Compose file (web service only)
├── vercel.json               hosting configuration (inherited)
├── .gitignore  (modified)    files Git must ignore
├── .gitattributes (added)    line-ending rule
└── .env  (local, not in Git) private settings
```

The `stage-*` folders contain only empty `.gitkeep` files, in `config/`, `measurements/` and `screenshots/` subfolders. The local `venv/` folder is not part of the repository. The root also has four inherited zero-byte files (`8000`, `kubectl`, `New Text Document.txt`, `flask --app run.py db init`).

## 3. Flask application architecture

CarePoint uses the **application factory** pattern **[VERIFIED, E2]**:

1. `run.py` calls `create_app()` from `app/__init__.py`.
2. `create_app()` loads the settings from `config.py`.
3. It initializes three shared extensions from `app/extensions.py`: `db` (Flask-SQLAlchemy), `migrate` (Flask-Migrate) and `csrf` (Flask-WTF).
4. It imports the models, so SQLAlchemy and Alembic know all tables.
5. It registers six blueprints.

```mermaid
flowchart TB
    R["run.py"] --> CA["create_app()<br/>app/__init__.py"]
    CFG["config.py"] --> CA
    CA --> X["Extensions<br/>db, migrate, csrf"]
    CA --> BP["6 Blueprints"]
    BP --> MAIN["main"]
    BP --> AUTH["auth"]
    BP --> PAT["patient"]
    BP --> DOC["doctor"]
    BP --> ADM["admin"]
    BP --> COM["communication"]
    PAT --> MOD["Models"]
    DOC --> MOD
    ADM --> MOD
    COM --> MOD
    AUTH --> MOD
    MOD --> X
    X --> DB[("MySQL")]
```

*Figure 2: Structure of the Flask application.*

Because a function builds the application, the tests can create separate app instances with their own configuration (in-memory SQLite) **[VERIFIED, E2]**.

## 4. Blueprints and module responsibilities

### 4.1 Blueprints

A blueprint is a group of related routes. The application has 25 routes in total (static files not counted) **[VERIFIED, E6]**.

| Blueprint | URL prefix | Routes | Responsibility | Allowed roles |
|---|---|---|---|---|
| `main` | none | 1 | Landing page `/` | everyone |
| `auth` | `/auth` | 3 | Register (patients only), login, logout (POST) | everyone |
| `patient` | `/patient` | 4 | Dashboard, profile, book appointment, appointment details | patient |
| `doctor` | `/doctor` | 2 | Dashboard, change status of own appointments | doctor |
| `admin` | `/admin` | 11 | Dashboard; doctors (list, create, edit, delete, suspend or restore); specialties (list or create, edit, delete); patients; appointments | admin |
| `communication` | `/communication` | 4 | Intake form (patient); appointment conversation (patient, assigned doctor, admin); flagged-message list and review (admin) | mixed, see Section 9 |

### 4.2 Other modules

| Module | Responsibility |
|---|---|
| `app/models/` | One class per table (`User`, `Patient`, `Doctor`, `Specialty`, `Appointment`, `Intake`, `Message`) |
| `app/*/forms.py`, `app/patient/intake_forms.py` | Form definitions and validation rules (Flask-WTF / WTForms) |
| `app/auth/decorators.py` | `login_required` and `role_required(...)`, which protect routes |
| `app/database.py` | `commit_with_feedback()`: saves; on a database error it rolls back, logs it, and shows a message to the user |
| `app/templates/` | HTML pages (Jinja2), with `base.html` as the shared layout |
| `app/static/css/style.css` | The only stylesheet |
| `config.py` | Reads `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE` and sets cookie options |
| `seed_admin.py` | Creates the first administrator from `ADMIN_EMAIL` and `ADMIN_PASSWORD` (password at least 12 characters) |
| `migrations/` | Two Alembic scripts that build the database schema |

**Business rules in the code** **[VERIFIED, E2]**:

- *Booking:* the date must be in the future. The doctor must not be suspended. The doctor and the patient must not already have a non-cancelled appointment at the same date and time. The checks use database row locks (`with_for_update`).
- *Doctor status:* a doctor can set only `scheduled`, `confirmed`, `completed` or `cancelled`, and only for his or her own appointments.
- *Intake:* if the patient picks a specialty, the first non-suspended doctor of that specialty (sorted by name) is suggested. It is a suggestion only.
- *Message flagging:* a message is checked against 8 keyword patterns (`sex`, `death`, `kill`, `adoption`, `drugs`, `weed`, `marijuana`, `cannabis`). Matches are stored in `flagged_terms` for administrator review.

## 5. Database tables and relationships

The 7 tables and their relationships come from `app/models/` **[VERIFIED, E2]**.

```mermaid
erDiagram
    users ||--o| patients : "has profile"
    users ||--o| doctors : "has profile"
    specialties ||--o{ doctors : "classifies"
    patients ||--o{ appointments : "books"
    doctors ||--o{ appointments : "attends"
    appointments ||--o{ messages : "has chat"
    users ||--o{ messages : "sends"
    users |o--o{ messages : "reviews"
    patients ||--o{ intakes : "submits"
    specialties |o--o{ intakes : "selected in"
    doctors |o--o{ intakes : "recommended in"
```

*Figure 3: Entity-relationship diagram. `||` means exactly one, `|o` means zero or one, `o{` means zero or many.*

| Table | Key columns | Notes |
|---|---|---|
| `users` | `id`, `email` (unique), `password_hash`, `role`, `created_at` | Login identity. Role defaults to `patient`. |
| `patients` | `id`, `user_id` (unique, foreign key), `name`, `phone` | One patient profile per user |
| `doctors` | `id`, `user_id` (unique, foreign key), `specialty_id` (optional), `name`, `phone`, `is_suspended` | One doctor profile per user |
| `specialties` | `id`, `name` (unique), `description` | Shared by many doctors |
| `appointments` | `id`, `patient_id`, `doctor_id`, `appointment_date`, `status` | Status defaults to `scheduled` |
| `intakes` | `id`, `patient_id`, `symptoms`, `symptom_duration`, `previous_illness`, `specialty_id`, `recommended_doctor_id`, `created_at` | Specialty and recommended doctor are optional |
| `messages` | `id`, `appointment_id`, `sender_id`, `body`, `flagged_terms`, `reviewed_at`, `reviewed_by_id`, `created_at` | `sender_id` and `reviewed_by_id` both point to `users` |

The schema is created by migration `3b4bf7b52342` (first five tables) and migration `b7ccfe31a1ae` (adds `is_suspended`, `intakes`, `messages`) **[VERIFIED, E2]**. Whether these tables exist in the Docker MySQL database now is **[NOT VERIFIED]**.

## 6. MySQL architecture and connection flow

### 6.1 Connection flow

```mermaid
sequenceDiagram
    participant App as Flask app
    participant Drv as SQLAlchemy<br/>+ PyMySQL
    participant Port as Mac port<br/>3306
    participant DB as Container<br/>carepoint-db
    participant Vol as Volume<br/>carepoint-data
    Note over App: DATABASE_URL from .env via config.py
    App->>Drv: run a query
    Drv->>Port: TCP to 127.0.0.1:3306
    Port->>DB: Docker forwards to 3306
    DB->>Vol: read / write /var/lib/mysql
    DB-->>App: query result
```

*Figure 4: Connection flow from the application to the stored data.*

| Layer | What it does | Evidence |
|---|---|---|
| `.env` and `config.py` | Provide `DATABASE_URL` (user `root`, host `127.0.0.1`, port `3306`, database `carepoint`, `charset=utf8mb4`, password hidden) | E2, E5 |
| Flask-SQLAlchemy and PyMySQL | Create the connection and run queries | E2 |
| Docker port publishing | Maps Mac port `3306` to container port `3306` | E4 |
| MySQL 8.0 in `carepoint-db` | Stores tables and data | E4 |
| Volume `carepoint-data` at `/var/lib/mysql` | Keeps the database files outside the container | E4 |

### 6.2 What is created where

- **Tables** are created by `flask --app run.py db upgrade`. The application does not create tables when it starts **[VERIFIED, E2]**.
- **The MySQL database itself** (`carepoint`) is not created by the application. The container's `MYSQL_DATABASE` setting exists, but its value was hidden, so whether it creates `carepoint` is **[NOT VERIFIED]**.
- **The first administrator** is created by `seed_admin.py` **[VERIFIED, E2]**.
- **Tests** never touch MySQL: they use an in-memory SQLite database **[VERIFIED, E2, E6]**.

## 7. Docker containers and volumes

### 7.1 Docker objects found on the owner's Mac

All of these come from the terminal output **[VERIFIED, E4]**.

| Object | Name | Details |
|---|---|---|
| Container | `carepoint-db` | Image `mysql:8.0`, port `3306` published, restart policy `no`, default `bridge` network, no Compose labels. Status when checked: "Up 2 seconds". |
| Volume | `carepoint-data` | Driver `local`, created 2026-11-18 16:05:13 UTC, mounted at `/var/lib/mysql` |
| Image | `mysql:8.0` | 1.09 GB |
| Image | `carepoint-clinic-management-main-web:latest` | 298 MB, built from the project |
| Networks | `bridge`, `host`, `none` | Only Docker's default networks. No custom network. |
| Web container | none | No container for the Flask app exists |

```mermaid
flowchart TB
    ENVF[".env"] -.-> APP["Flask app<br/>expected: python run.py<br/>port 8000"]
    APP -- "127.0.0.1:3306" --> CTR["Container carepoint-db<br/>mysql:8.0<br/>default bridge network"]
    CTR -- "/var/lib/mysql" --> VOL[("Volume<br/>carepoint-data")]
    IMG["Image carepoint-clinic-management-main-web<br/>no container runs from it"]
```

*Figure 5: Docker objects. The app box shows the expected run mode **[INFERRED]**. The container, volume, image and network are verified.*

### 7.2 Docker files stored in the repository

These files are identical to the original project **[VERIFIED, E1]**, so they are not part of our modifications:

| File | Content |
|---|---|
| `Dockerfile` | Base image `python:3.12-slim`; installs `requirements.txt`; copies the project; starts `gunicorn --bind 0.0.0.0:8000 run:app` |
| `compose.yaml` | One service, `web` (container name `carepoint-web`, port `8000:8000`, `env_file: .env`, restart `unless-stopped`). **No MySQL service and no volume.** |
| `k8s/deployment.yaml`, `k8s/service.yaml` | Kubernetes Deployment (1 replica, image `clinic-app:v1`, settings from Secret `carepoint-env`) and a ClusterIP Service on port 8000. They are not part of the local Docker database setup and were not verified. |

The MySQL container and its volume were therefore created outside these files. How the container was started is **[NOT VERIFIED]**.

## 8. Request flow

This is the flow of a logged-in patient booking an appointment (`POST /patient/appointments/new`). It follows the code **[VERIFIED, E2]**. Running it end to end against MySQL has not been verified.

```mermaid
sequenceDiagram
    participant P as Patient browser
    participant F as Flask route
    participant D as role_required
    participant DB as MySQL
    P->>F: POST form + cookie + CSRF token
    Note over F: check CSRF token
    F->>D: check access
    D->>DB: load user from session
    DB-->>D: user, role patient
    D-->>F: allowed
    Note over F: validate form
    F->>DB: lock doctor, check conflicts
    DB-->>F: no conflict
    F->>DB: insert appointment, commit
    F-->>P: redirect + flash message
```

*Figure 6: Request flow for booking an appointment.*

General order for any page **[VERIFIED, E2]**:

1. The browser sends the request with the session cookie.
2. For form submissions, Flask-WTF checks the CSRF token.
3. The `role_required` decorator reads `user_id` from the session, loads the user from the database, and checks the role. If not allowed, the user is redirected with a message.
4. The route validates the form and runs database queries through the models.
5. Changes are saved with `commit_with_feedback()`, which rolls back on error.
6. The route returns a Jinja2 page or a redirect.

## 9. Authentication and user roles

| Topic | How it works | Evidence |
|---|---|---|
| Registration | Public registration creates **patient** accounts only (password at least 8 characters) | E2 |
| First administrator | Created outside the website with `seed_admin.py` | E2 |
| Doctors | Created by an administrator on the Doctors page | E2 |
| Passwords | Stored only as hashes (Werkzeug `generate_password_hash`) | E2 |
| Login session | Signed cookie containing `user_id` and `role`. The session is cleared before a new login. | E2 |
| Cookie settings | `HttpOnly` on, `SameSite=Lax`, `Secure` only if `SESSION_COOKIE_SECURE=true` (it is `false` in the owner's `.env`) | E2, E5 |
| Role check | `role_required` re-reads the user and role from the database on every protected request, not only from the cookie | E2 |
| Suspended doctors | A doctor who is suspended (or has no profile) is logged out and cannot use protected pages | E2 |
| CSRF | All forms use CSRF tokens. Logout is a POST request. | E2 |

**Who can do what**

| Role | Can access |
|---|---|
| Public visitor | Landing page, register, login |
| `patient` | Own dashboard and profile, book appointments, view own appointment details, intake form, chat for own appointments |
| `doctor` | Own dashboard, change status of own appointments, chat for own appointments (if not suspended) |
| `admin` | Admin dashboard, manage doctors and specialties, view patients and appointments, review flagged messages, view any appointment chat |

A user who opens an appointment chat that belongs to someone else gets a 403 error **[VERIFIED, E2]**.

## 10. Configuration files

| File | Purpose | In Git? |
|---|---|---|
| `.env` | Local private settings: `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`. Exists on the owner's Mac (210 bytes). | No (ignored) |
| `config.py` | Reads the environment and sets Flask options. Defaults to local MySQL as `root` with an empty password. | Yes |
| `requirements.txt` | Python packages (most are pinned; `gunicorn` is not) | Yes |
| `migrations/` | Alembic configuration and the two schema versions | Yes |
| `Dockerfile` | Builds the web image (Python 3.12) | Yes |
| `compose.yaml` | Runs the web image only; reads `.env` | Yes |
| `.gitignore` | Ignores `.env`, `.env.*`, `venv/`, `__pycache__/`, `.DS_Store`, `*.log` | Yes |
| `.gitattributes` | Normalizes line endings (`* text=auto`) | Yes |
| `k8s/*.yaml`, `vercel.json` | Kubernetes and Vercel settings, inherited and unused in the local setup | Yes |

## 11. Architecture limitations

1. **The database setup is not reproducible from the repository.** The container, the volume and `.env` were created by hand on one Mac. `compose.yaml` has no MySQL service **[VERIFIED, E1, E4]**.
2. **Single database server, no backup process.** All data is in one volume on one computer. There is no backup or replication **[VERIFIED, E4]**.
3. **The application is not connected to the database by a Docker network.** The Flask image exists but no web container is running. `127.0.0.1` in `.env` works for an app running on the Mac, but not from inside a container **[INFERRED, E4, E5]**.
4. **The database port is open on all host addresses and the app uses the `root` account** **[VERIFIED, E4, E5]**.
5. **Tables are not created automatically.** The application fails until `db upgrade` has been run once **[VERIFIED, E2]**.
6. **No health-check page** for monitoring tools **[VERIFIED, E6]**.
7. **Sessions use a signed cookie with one `SECRET_KEY`.** Several copies of the app must share the same key and database. Not tested here **[INFERRED]**.
8. **Image build can include secrets.** `Dockerfile` uses `COPY . .` and there is no `.dockerignore` **[VERIFIED, E1, E2]**. `.env` and `venv/` would probably be copied into the image **[INFERRED]**.
9. **Local development server.** `python run.py` uses Flask's built-in server. The `Dockerfile` uses gunicorn **[VERIFIED, E2]**.
10. **Simple keyword flagging, no real-time features.** The chat works by page reloads and form posts **[VERIFIED, E2]**.
11. **Tests do not cover MySQL.** They use SQLite **[VERIFIED, E2, E6]**.
12. **Single stylesheet, server-rendered pages.** There is no separate API or JavaScript front end **[VERIFIED, E2]**.

## 12. Items still to be verified

| # | Item | Safe way to check |
|---|---|---|
| 1 | The container is running now and keeps its data | `docker ps` |
| 2 | Database name inside MySQL | `docker exec -it carepoint-db mysql -u root -p -e "SHOW DATABASES;"` (asks for the password) |
| 3 | Migration state | `flask --app run.py db current` |
| 4 | Tables exist in MySQL | `SHOW TABLES;` in the same MySQL prompt |
| 5 | The application starts and connects to MySQL | `python run.py`, then open `http://127.0.0.1:8000` |
| 6 | Tests pass on the owner's Mac | `python -m pytest -q` |
| 7 | Exact command that created the container | Terminal history or the person who ran it |
| 8 | Screenshots of the running application | Capture from the running app, with no secrets visible |

Only one screenshot has been supplied so far: the GitHub commit list. It shows Git history only, and it matches the four commits in the repository **[VERIFIED, E3]**.
