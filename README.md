# CarePoint Clinic Management

**CET 322 Cloud Computing — One Service, Four Ways**

CarePoint is a teaching application for managing clinic workflows. Our cloud computing project deploys the same Flask web application in four different environments and documents operational differences using real measurements and screenshots.

> Educational demonstration only. Use synthetic data, not real patient records. CarePoint is not a medical product; its specialty suggestions and keyword flags are not diagnoses or emergency monitoring.

## Application overview

![CarePoint landing page](application/screanshots/Screenshot%202026-11-18%20at%206.23.21%E2%80%AFPM.png)

![Administrator operations dashboard](stage-1-vm/screenshots/09-administrator-dashboard.png)

| Role | Features |
|---|---|
| Patient | Register, sign in, manage profile, request appointments, submit intake and message assigned doctor |
| Doctor | View assigned appointments and update appointment status |
| Administrator | Manage doctors, specialties, patients, appointments and flagged communications |

The app uses Flask, Jinja, SQLAlchemy, Flask-Migrate/Alembic, PyMySQL, MySQL and Gunicorn. Authentication and authorization are enforced server-side; passwords are hashed. Tests use an independent SQLite database.

## Four deployment architectures

| Stage | Web application | Database | Access |
|---|---|---|---|
| 1: VM | Gunicorn + systemd on Ubuntu | MySQL on same VM | Nginx HTTP :80 |
| 2: Docker | `clinic-app:v1` container | MySQL 8.0 container + named volume | Published :8000 |
| 3: Kubernetes | Deployment with two Flask replicas | MySQL Deployment + 1 GiB PVC | NodePort Service |
| 4: Hybrid | Deployment with two Flask replicas on minikube | MySQL 8.4.13 on external Ubuntu VM | NodePort or lab port-forward |

![Hybrid architecture](stage-4-hybrid/screenshots/hybrid-architecture.png)

## Team contributions

| Responsibility | Work and artifacts |
|---|---|
| Coordinator / application baseline | Repository organization, application setup and documentation, overall integration and comparison |
| Member 1 — VM | Ubuntu VM, MySQL, migration, Gunicorn/systemd, Nginx, host-browser access, functional/persistence checks, measurements |
| Member 2 — Bilal Magdy Abdelmalk | Docker image, bridge network, MySQL volume, container launch, persistence measurements, image handoff |
| Member 3 — Kubernetes | minikube, two replicas, MySQL PVC and Service, Pod recreation, scaling, rollout measurements |
| Member 4 — Mahmoud Khateeb | Database VM network, MySQL bind/firewall/user access, remote DB checks; three local VM startup, disk and idle RAM readings |
| Member 5 — Hybrid integration | Load image into minikube, external DB Secret, Deployment and NodePort, TCP and migration checks, browser demo, Pod recreation and scaling |

See [team plan](docs/team/TEAM_WORK_PLAN.md) for role definitions and each stage README for actual evidence. Member 4's standalone VirtualBox test and Member 5's final VMware integration are separate environments.

## Repository structure

```text
app/                     Flask app, templates and static assets
migrations/              Database schema migrations
tests/                   Automated application tests
application/             Application guide and screenshots
stage-1-vm/               VM setup, configs, evidence, measurements
stage-2-docker/           Container setup and tests
stage-3-kubernetes/       Kubernetes manifests, evidence and measurements
stage-4-hybrid/           External DB VM and Kubernetes integration
docs/team/                Team plan and member responsibilities
measurements/             Consolidated comparison
Dockerfile                Shared container image
compose.yaml              Optional web-only local Compose setup
.env.example              Placeholder settings
```

## Run locally (development)

Prerequisites: Python 3.12 recommended, MySQL running, database `carepoint` and an authorized database user. Execute from repository root:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
cp .env.example .env      # Windows: Copy-Item .env.example .env
```

Edit the local .env with a random SECRET_KEY and your MySQL URL. URL-encode special characters in database credentials.

```bash
flask --app run.py db upgrade
flask --app run.py db current
python run.py
```

The app opens at http://127.0.0.1:5000/. Seed the first administrator by setting ADMIN_EMAIL and ADMIN_PASSWORD (minimum 12 characters), running `python seed_admin.py`, then removing the bootstrap variables. Admins can create doctors and specialties; public registration creates patients only.

```bash
python -m pytest -q
```

## Deploy by stage

1. [Stage 1: VM](stage-1-vm/README.md) — install Ubuntu dependencies, configure MySQL, apply migrations, run Gunicorn as a systemd service and proxy with Nginx. VM descriptors are reference metadata; disk images are not included. Create/import your own VM disk before following the guide.
2. [Stage 2: Docker](stage-2-docker/README.md) — build `docker build -t clinic-app:v1 .`, create the network and volume, prepare ignored env files, run MySQL then web, migrate and seed. Use the stage guide rather than the optional web-only root Compose file for the measured two-container setup.
3. [Stage 3: Kubernetes](stage-3-kubernetes/README.md) — start minikube, build/load the same image, prepare Secrets from the example, apply MySQL/PVC, deployment and service, migrate and seed. Open the address returned by `minikube service carepoint-service --url`.
4. [Stage 4: Hybrid](stage-4-hybrid/README.md) — configure MySQL on the external DB VM, allow the Kubernetes lab subnet only, inject the correct DB URL via an ignored Secret, deploy the app, verify connectivity and migration. Replace historical lab IPs with your own. Use `minikube service carepoint-hybrid-service --url` or a local port-forward.

## Measurements and results

[Full six-measure comparison, scope and sources](measurements/final-comparison.md).

| Stage | Selected observed result |
|---|---|
| VM | 1.02 s app startup with MySQL and Nginx already running |
| Docker | 11.83 s startup of both containers, 417.96 MiB idle container memory |
| Kubernetes | 1.23 s to scale from 2 to 4 replicas, 17.49 s average automatic recovery |
| Hybrid Member 4 | 89.59 s cold DB VM TCP readiness, 14.017 GiB host disk, 1699.67 MiB idle guest RAM |
| Hybrid Member 5 | 3 s Pod recreation and 2 s scaling (single-run observations) |

These are different hosts, methods and measurement boundaries. Hybrid end-to-end startup, application idle memory, rollout timings and repeated recovery/scale tests remain pending. Verify database rows after Pod deletion before claiming persistence. Single-node minikube and one DB VM are not highly available.

## Security and reproducibility

Do not commit .env files, real Kubernetes Secrets, database dumps, real patient data, private keys or VM disks. Use placeholder templates; rotate any credential exposed in prior evidence. Review all screenshots before public publication. The included screenshots document lab tests, not production deployment. The demo uses HTTP on a local network. Follow the stage-specific instructions, not historical addresses or obsolete example values.

## Attribution

The upstream CarePoint application is distributed under the [MIT License](LICENSE), copyright 2026 cypressworld. The student team reused the source for a cloud computing deployment study. The original upstream repository URL is not confirmed in supplied records. The team's repository is identified in the supplied Git configuration as `Salah-101/carepoint-clinic-management`.

## Documentation

- [Application guide](application/APPLICATION_GUIDE.md)
- [Application architecture](application/ARCHITECTURE.md)
- [Measurement comparison](measurements/final-comparison.md)
- Each stage includes README, configuration examples, measurement records and test evidence.
