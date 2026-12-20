# Member 3 - Kubernetes Engineer (Stage 3)

> **Branch:** `feature/stage-3-kubernetes`  |  **Main folder:** `stage-3-kubernetes/`  |  **Course:** CET 322 "One Service, Four Ways"
> This file is your complete execution guide. Read it from top to bottom. It does not claim that any work is done: everything starts as `Pending Execution`.
> **Revision note:** this version adds the facts from the Stage 2 (Docker) README and a few integration clarifications. The PDF requirements, your scope and your deliverables are unchanged. Anything marked "optional" is not required.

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

## Stage 2 hand-off facts (from `stage-2-docker/README.md`)

These facts come from Member 2's documentation. Treat every value as **reported by Member 2**, not independently verified, unless the last column says it was also checked in the repository.

| Item | Value | Basis |
|---|---|---|
| Image name and tag | `clinic-app:v1` | Stage 2 README + `k8s/deployment.yaml` (same name) |
| How it was built | the existing root `Dockerfile`, unchanged (`python:3.12-slim`); `docker build -t clinic-app:v1 .` from the repository root | Stage 2 README + `Dockerfile` in the repository |
| Reported size and ID | `266MB` disk usage, `63.7MB` content size, ID `1c8c5cf35869` (a rebuild may give a different ID) | Stage 2 README only |
| Port and startup | port `8000`; `gunicorn --bind 0.0.0.0:8000 run:app` | Stage 2 README + `Dockerfile` + `run.py` |
| Environment variables | `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE=false` (plus `ADMIN_EMAIL` / `ADMIN_PASSWORD` once, for `seed_admin.py`) | Stage 2 README + `config.py` |
| Database in Stage 2 | image `mysql:8.0`; database `carepoint`; user `carepoint_user`; host in `DATABASE_URL` = the container name `carepoint-mysql`; MySQL variables `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` supplied from an env file; port 3306 not published to the host | Stage 2 README |
| Persistence in Stage 2 | Docker **volume** `carepoint-mysql-data` mounted at `/var/lib/mysql`. This is a Docker concept; the Kubernetes counterpart is a PersistentVolumeClaim (strongly recommended in Stage 3, see Prerequisites) | Stage 2 README |
| Image content | `.dockerignore` keeps `.env`, `.env.*`, `venv/`, `.git`, `docs/`, `application/` and the stage folders out of the image | Stage 2 README (Section 5) |
| Schema migration | `flask --app run.py db upgrade`, then `db current`; reported head `b7ccfe31a1ae` | Stage 2 README + the file `migrations/versions/b7ccfe31a1ae_*.py` exists |
| Readiness endpoint | `GET /auth/login` returns `200` without querying the database | Stage 2 README + code (`login()` only renders the page on GET) |
| Administrator e-mail | use an ordinary domain such as `.com`. Member 2 found that the login form rejects `.test` domains | Stage 2 README. `seed_admin.py` does not validate the address, so an admin created with a `.test` address may be unable to log in (`LoginForm` uses `Email()`) |
| Reported idle memory | application ≈ `47 MiB`, MySQL ≈ `371 MiB` | Stage 2 README. Stage 2 environment: Docker Engine inside a VM (RHEL 10.1 on VMware, 2 vCPU, 3.3 GB). A 1.6 GiB VM was too small |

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

You own **Stage 3 - Kubernetes** (PDF Table 4: *Kubernetes engineer*: "Stage 3: cluster, Deployment and Service"; **4 of 20 marks**, the largest stage). Stage 4 depends on your cluster and manifests.

PDF requirements for Stage 3:
- Start a local cluster with **minikube**.
- Run the application as a **Deployment with two replicas** and expose it with a **Service**.
- Show **self-healing**: delete a Pod and observe that it is replaced.
- Show **scaling**: increase the replicas **from two to four with one command**.
- **Keep the YAML files in the repository.**

Full marks (PDF Table 8): Deployment with two replicas behind a Service; self-healing and scaling demonstrated.

**You also own the Stage 3 fallback** (see "Fallback" below): if no cluster can run on the available hardware, you submit the Stage 3 YAML files and a short design explanation, and Stage 3 is assessed at up to half its marks (up to 2 of 4, PDF Section 10.3).

Where your responsibility ends: when your Pull Request is merged and Member 5 has received the hand-off in Section 12.

## 2. Your branch and the files you own

**Branch:** `feature/stage-3-kubernetes` (it already exists on GitHub; do not create other branches; never push stage work to `main`).

### Files you own

| File or folder | What goes there |
|---|---|
| `stage-3-kubernetes/README.md` | **You create it** (no placeholder exists) |
| `stage-3-kubernetes/manifests/` | All your YAML files (the PDF says YAML must be kept in the repository) |
| `stage-3-kubernetes/screenshots/` | Your screenshots |
| `stage-3-kubernetes/measurements/measurements-stage-3.md` | Template (already created) - fill it in |

**Existing baseline - do not edit, copy it:** `k8s/deployment.yaml` (Deployment `carepoint`, label `app: carepoint`, **1 replica**, container `carepoint`, image `clinic-app:v1`, `imagePullPolicy: IfNotPresent`, port 8000, environment from Secret `carepoint-env`) and `k8s/service.yaml` (Service `carepoint-service`, type `ClusterIP`, selector `app: carepoint`, port 8000). Copy both into `stage-3-kubernetes/manifests/` and edit **your copies**. The root `k8s/` folder stays untouched.

## 3. Prerequisites and dependencies

- You have done **Branch -> Update from main**.
- minikube and kubectl installed; a container or VM driver for minikube (Docker, or VirtualBox); enough CPU and RAM. **If your computer cannot run minikube, tell the coordinator immediately** so a laboratory machine can be requested (PDF Section 3 and Week 9). Only if no cluster can run at all, use the fallback.
- **Cluster setup (`minikube start`) can start immediately.** To test the application you need from **Member 2**: the working image `clinic-app:v1`, the environment-variable list and port 8000. Until then you can prepare manifests.
- Image convention: `clinic-app:v1` (already in `k8s/deployment.yaml`; status `Verified`; Member 2's README confirms the same name and tag). Get the image onto your machine by building it from `main` with Member 2's command (`docker build -t clinic-app:v1 .`), then load it into minikube (Step 3). Alternative: if Member 2 gives you an archive made with `docker save clinic-app:v1 -o clinic-app-v1.tar` (an option described in Member 2's README), run `docker load -i clinic-app-v1.tar` instead of building; never commit the archive. You do not modify the image or the `Dockerfile` (the only other image is `clinic-app:v2` in Measure 6).
- **Database for Stage 3 - `Pending Decision`:** the PDF requires two communicating components but does not say where MySQL lives in Stage 3. **Default plan (use it unless the coordinator decides otherwise):** run MySQL in the cluster as a second Deployment with its own Service named `carepoint-mysql`. Everything below follows that default (`carepoint-mysql` is also the name Member 2 used for the database container, so `DATABASE_URL` keeps the same shape). If the coordinator chooses another approach, only Step 4 and the `DATABASE_URL` change.
- **Database persistence - strongly recommended (use a PVC):** the PDF's Stage 3 text does not list a PersistentVolumeClaim (PVC) or database persistence as a requirement, so a PVC is **not** an explicit PDF requirement. It is a strong engineering recommendation for this implementation, and this guide assumes you use it. The reason: the teaching assistant selects the Pod for the self-healing test without warning (PDF Section 10.3), so the TA may delete an **application Pod** or the **MySQL Pod**, and PDF Section 7.1 expects the service to keep responding "with its data intact". Keep two ideas apart:
  - **Self-healing:** Kubernetes recreates a deleted Pod (the Deployment's ReplicaSet does this). It does not by itself protect any data.
  - **Data persistence:** the database files survive independently of the Pod's lifecycle. If MySQL writes only to its container filesystem, a replacement MySQL Pod can start with an empty database. With a PVC mounted at `/var/lib/mysql`, the replacement Pod mounts the same storage and the existing data is still there. This is the Kubernetes counterpart of Member 2's Docker volume `carepoint-mysql-data`.
  A PVC does not remove the short downtime while the MySQL Pod is replaced. After deleting the MySQL Pod, wait until the new Pod is `Running` and MySQL reports it is ready (Step 4b) before you test the database connection and the login again.
- **Others depend on you:** Member 5 reuses your cluster, your manifests and your `kubectl` experience for Stage 4. The PDF asks the TA to confirm in Week 11 that the cluster can reach the VM; tell Members 4 and 5 which minikube driver you use as soon as you start it.

### What you receive from Member 2, and what you verify yourself

| Topic | You receive (documented in `stage-2-docker/README.md`) | You verify yourself |
|---|---|---|
| The image | name `clinic-app:v1` and, if provided, a `.tar` archive | `docker images clinic-app:v1` (Step 2) |
| Port and environment variables | port `8000`; `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE` | the Pods start with the values from the Secret (Steps 4-5) |
| Schema and administrator | the `db upgrade`, `db current` and `seed_admin.py` commands | run them with `kubectl exec` (Step 6); `db current` should report `b7ccfe31a1ae (head)` |
| Readiness | `GET /auth/login` returns `200` without the database | test it through the access method you chose (Step 7) |

You can run `minikube start` and prepare the manifests while you wait for the image.

## 4. Step-by-step plan

All commands are standard examples; record what you really ran.

**1. Start the cluster**
```bash
minikube start
minikube status
kubectl get nodes
```
Record versions (`minikube version`, `kubectl version --client`), the driver, and CPU/memory given to the cluster. Stage 2 saw MySQL use about 371 MiB when idle and a 1.6 GiB VM was too small, so give the cluster enough memory for MySQL plus up to four application Pods.

**2. Check the image on your machine:** `docker images clinic-app:v1` (build it from `main` if missing, from a clean folder - see Member 2's security warning: never build with `.env` or `venv/` in the folder; or `docker load` the archive if Member 2 gave you one).
Use the `.dockerignore` that is in `main` (after Branch -> Update from main). Before building, check that it is present (`ls -a`): it keeps `.env`, `.env.*`, `venv/`, `.git` and the documentation and stage folders out of the image (Member 2's README, Section 5). After building or loading you can repeat Member 2's quick check: `docker run --rm clinic-app:v1 ls -la /app` (there should be no `.env` and no `venv`).

**3. Load the image into the cluster**
```bash
minikube image load clinic-app:v1
minikube image ls
```
(The Deployment uses `imagePullPolicy: IfNotPresent`, so the image must already be inside minikube.)

**4. Database in the cluster (default plan)**
Create `stage-3-kubernetes/manifests/mysql.yaml` containing a Deployment named `carepoint-mysql` (image `mysql:8.0`, port 3306, environment from a Secret) and a ClusterIP Service named `carepoint-mysql` on port 3306. and a PersistentVolumeClaim (proposed name `carepoint-mysql-data`, the same name as Member 2's Docker volume) mounted in the MySQL container at `/var/lib/mysql`. The PVC is a strong engineering recommendation rather than a PDF requirement; see "Database persistence" in Section 3 for the reason. Notes:
- Use `replicas: 1` for MySQL.
- **PVC:** check that a StorageClass exists (`kubectl get storageclass`) and that `kubectl get pvc` shows `Bound` before you rely on it. The size is your choice; record it in your README. In Docker the volume is created with `docker volume create`; in Kubernetes the PVC is a request that the cluster fulfils, and it lives independently of the Pod.
- **Labels:** the application Deployment and Service use `app: carepoint`. Do **not** give the MySQL Pod the same label, otherwise `carepoint-service` would send requests to the MySQL Pod and `-l app=carepoint` commands would mix both. Use a different label (proposed: `app: carepoint-mysql`).
- MySQL variables come from the Secret `carepoint-mysql`, using the same names as Member 2: `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`. A placeholder-only template is in `stage-2-docker/config/carepoint.env.example` once Member 2's work is merged.
Local env files (never committed; names starting with `.env.` are ignored by Git):
```text
# stage-3-kubernetes/manifests/.env.mysql
MYSQL_ROOT_PASSWORD=<DB_ROOT_PASSWORD>
MYSQL_DATABASE=carepoint
MYSQL_USER=carepoint_user
MYSQL_PASSWORD=<DB_PASSWORD>

# stage-3-kubernetes/manifests/.env.k8s
SECRET_KEY=<LONG_RANDOM_SECRET>
DATABASE_URL=mysql+pymysql://carepoint_user:<DB_PASSWORD>@carepoint-mysql:3306/carepoint?charset=utf8mb4
SESSION_COOKIE_SECURE=false
```
```bash
kubectl create secret generic carepoint-mysql --from-env-file=stage-3-kubernetes/manifests/.env.mysql
kubectl create secret generic carepoint-env --from-env-file=stage-3-kubernetes/manifests/.env.k8s
kubectl apply -f stage-3-kubernetes/manifests/mysql.yaml
kubectl get pods
```
The Secret name `carepoint-env` is the one the existing Deployment already expects. **`SECRET_KEY` is one value in one Secret, so every replica uses the same key** (needed for logins to work across replicas).
Also create `stage-3-kubernetes/manifests/secret.example.yaml` (placeholders only), as listed in the table in Section 5.

**4b. Wait until MySQL is ready before the migrations (proposed commands)**
A Pod can show `Running` before MySQL accepts connections, and the baseline has no readiness probe. Member 2's README (Section 8) also waits until MySQL reports ready before running the migrations:
```bash
kubectl rollout status deployment/carepoint-mysql
kubectl logs deploy/carepoint-mysql
```
Repeat `kubectl logs` until MySQL reports that it is ready for connections.

**5. Application Deployment (2 replicas) and Service**
Copy `k8s/deployment.yaml` to `stage-3-kubernetes/manifests/deployment.yaml` and change **only** `replicas: 1` to `replicas: 2` (keep the name, labels, image and Secret reference). Copy `k8s/service.yaml` to `stage-3-kubernetes/manifests/service.yaml`. A `ClusterIP` Service cannot be opened from the host browser, so for Stage 3 either change your copy to `type: NodePort`, or keep `ClusterIP` and use port-forwarding. Write down which you chose.
```bash
kubectl apply -f stage-3-kubernetes/manifests/deployment.yaml
kubectl apply -f stage-3-kubernetes/manifests/service.yaml
kubectl get deployment carepoint
kubectl get pods -l app=carepoint
kubectl get service carepoint-service
```
Expected: deployment `2/2`, two Pods `Running`.

**6. Create the tables and the first administrator** (after Step 4b; this also proves the Pods reach the database)
```bash
kubectl wait --for=condition=ready pod -l app=carepoint --timeout=120s
kubectl exec deploy/carepoint -- flask --app run.py db upgrade
kubectl exec deploy/carepoint -- flask --app run.py db current
kubectl exec deploy/carepoint -- env ADMIN_EMAIL='<ADMIN_EMAIL>' ADMIN_PASSWORD='<AT_LEAST_12_CHARACTERS>' python seed_admin.py
```
Use an ordinary domain for `<ADMIN_EMAIL>` (for example `.com`), not `.test`. `db current` should report `b7ccfe31a1ae (head)`, the value recorded by Member 2, which matches the file in `migrations/versions/`.

**7. Open the application from the host**
```bash
minikube service carepoint-service --url        # if you used NodePort
kubectl port-forward service/carepoint-service 8000:8000   # if you kept ClusterIP
```
Open the address in the host browser. Log in as the administrator, add a specialty and a doctor, register a synthetic patient and book an appointment. Log in several times (this checks that the shared `SECRET_KEY` works across the replicas).

**8. Self-healing demo** (practise with **both** an application Pod **and** the MySQL Pod - the TA chooses the Pod without warning, PDF Section 10.3, and may delete either one)
Keep the two ideas apart: *self-healing* means Kubernetes recreates the deleted Pod; *data persistence* means the PVC keeps the database data independently of the Pod. The PVC does not remove the short downtime while a Pod is being replaced.

**8a. Delete an application Pod**
```bash
kubectl get pods -l app=carepoint
kubectl delete pod <POD_NAME>
kubectl get pods -l app=carepoint -w
```
Show that Kubernetes created a new Pod with a different name and a young age, and that the site still answers.

**8b. Delete the MySQL Pod** (use the label you gave the MySQL Pod; `app=carepoint-mysql` is the proposed one)
```bash
kubectl get pods -l app=carepoint-mysql
kubectl delete pod <MYSQL_POD_NAME>
kubectl get pods -l app=carepoint-mysql -w
kubectl get pvc
```
Show that Kubernetes created a new MySQL Pod (different name, young age) and that the PVC is still `Bound`. Then wait until the new Pod is `Running` and `kubectl logs deploy/carepoint-mysql` shows that MySQL is ready for connections (as in Step 4b). Until then database requests such as a login can fail, while a page that does not use the database (for example `GET /auth/login`) may still open. After MySQL is ready, verify:
- the data you created in Step 7 (specialty, doctor, patient, appointment) is still present;
- the application connects to MySQL and a login succeeds (the administrator and the synthetic patient).
You do not need to repeat Step 6 (the tables and the administrator are in the persistent storage).

**9. Scaling demo (ONE command)**
```bash
kubectl scale deployment carepoint --replicas=4
kubectl get pods -l app=carepoint
```
Show four Pods `Running`. Scale back to 2 afterwards: `kubectl scale deployment carepoint --replicas=2`.

**10. Measurements** (Section 8). **11. Backup-video clip** (~30-45 s: two Pods, deleting one, scaling to four). **12. README and submit.**

## Fallback (only if no cluster can run) - `Pending Decision` until the coordinator confirms it is needed

PDF Section 3: "Teams should first ask for a laboratory machine. If a cluster still cannot be run, the team submits its YAML files and a short explanation of the intended design, and Stages 3 and 4 are each assessed at up to half of their marks." Marking note (PDF Section 10.3): up to 2 of 4 marks for Stage 3 and up to 1.5 of 3 for Stage 4, only where the YAML files and a design explanation are submitted.
What **you** must prepare for Stage 3: (a) the YAML files in `stage-3-kubernetes/manifests/` (written and checked for syntax even if they cannot be applied), (b) a README section **"Fallback design explanation"** (half a page): what the Deployment, ReplicaSet, Pods and Service would do, how self-healing and scaling would work, and how the database would be reached. The coordinator asks the teaching assistant for a laboratory machine first. Do **not** invent screenshots or results for a cluster that did not run.

## 5. Configuration files and where they go

| File | Location | Notes |
|---|---|---|
| Application Deployment | `stage-3-kubernetes/manifests/deployment.yaml` | Copy of `k8s/deployment.yaml` with `replicas: 2` |
| Application Service | `stage-3-kubernetes/manifests/service.yaml` | Copy of `k8s/service.yaml` (type decided in Step 5) |
| MySQL Deployment + Service + PVC (default plan) | `stage-3-kubernetes/manifests/mysql.yaml` | No passwords inside; values come from the Secret; a label different from `app: carepoint` |
| Secret **example** | `stage-3-kubernetes/manifests/secret.example.yaml` | Placeholders only; real Secrets are created with `--from-env-file` and never committed |
| Local env files | `stage-3-kubernetes/manifests/.env.k8s`, `.env.mysql` | Local only, ignored by Git |
| Exact commands | in your README | including the single scale command |

## 6. Tests and checkpoint

**Professor's Week 11 checkpoint (PDF Table 10) - Checkpoint 2:** *two replicas are Running behind a Service, and a deleted Pod is replaced.* The TA asks one member: **"What replaced the deleted Pod?"** (the Deployment's ReplicaSet notices fewer Pods than desired and creates a new one) and **"What does the Service do?"** (gives the Pods one stable address and spreads requests across them). The TA selects the Pod and may choose an application Pod or the MySQL Pod. The checkpoint criterion itself is that the deleted Pod is replaced; the PVC is what lets the service keep its data when the MySQL Pod is the one deleted.

| # | Test | Pass condition | Status at start |
|---|---|---|---|
| 1 | Cluster | `minikube status` shows running | Pending Execution |
| 2 | Deployment | `2/2` ready | Pending Execution |
| 3 | Pods | two application Pods `Running` | Pending Execution |
| 4 | Service | exists; its endpoints list the Pods (`kubectl get endpoints carepoint-service`) | Pending Execution |
| 5 | Host browser | page opens; login works with synthetic data | Pending Execution |
| 6 | Self-healing (application Pod) | after deleting one application Pod a new Pod appears; site keeps answering | Pending Execution |
| 7 | Scaling | one command changes 2 to 4; four Pods `Running` | Pending Execution |
| 8 | Cluster reaches the VM (PDF Section 10.2, confirm in Week 11) | with Members 4/5: a connection from a Pod to the VM's MySQL port succeeds - Member 5 runs this test, you provide the cluster | Pending Execution |
| 9 | Self-healing and data persistence (MySQL Pod) | a new MySQL Pod appears and becomes ready; the PVC is still `Bound`; the data you created is still present; the application connects to MySQL and login succeeds | Pending Execution |

## 7. Screenshots

Save in `stage-3-kubernetes/screenshots/`:

| File name (example) | Must show |
|---|---|
| `01-minikube-status.png` | Cluster running (and versions) |
| `02-image-loaded.png` | `minikube image ls` with `clinic-app:v1` |
| `03-deployment-two-replicas.png` | Deployment `2/2` |
| `04-two-pods-running.png` | Two Pods `Running` |
| `05-service-and-endpoints.png` | The Service and its endpoints |
| `06-application-in-browser.png` | Browser showing the app (address bar visible) |
| `07-pod-deleted-before.png`, `08-pod-replaced-after.png` | Pod names before/after the deletion (a new name, a young age) |
| `09-scale-command.png` | The single `kubectl scale` command |
| `10-four-pods-running.png` | Four Pods `Running` |
| `11-measurement-evidence-NN.png` | Raw measurement output |
| `12-mysql-pvc-persistence.png` | `kubectl get pvc` showing `Bound`, the MySQL Pod before and after deletion (new name, young age), and the data and a successful login afterwards |

## Screenshot rules

- Screenshots must be **real**, taken by you from your own working implementation. Never reuse or invent one.
- Number them (`01-...png`, `02-...png`) with a descriptive name. Store them only in your stage's `screenshots/` folder (Stage 4 uses prefixes `m4-`, `m5-`, `joint-`).
- Show the whole window: the command you typed and its output; for the browser, include the address bar.
- Hide secrets. No passwords, tokens, `.env` contents, or connection strings with a password. Retake the shot if anything sensitive is visible.
- Use **synthetic data only** (invented names, e-mails and phone numbers). Do not type your real e-mail address or phone number into the application.
- In your README add a table: *file name -> what it proves*. A screenshot that is not explained is not evidence.

## 8. Measurements

Fill in `stage-3-kubernetes/measurements/measurements-stage-3.md`. Stage 3 specifics:
- "The service" = the application Pods **and** the MySQL Pod (default plan). Record each separately and the sum.
- Measure 1: from `minikube stop` / a scaled-to-zero Deployment until `/auth/login` answers; say what was already running (cluster, database). If the cluster itself is measured, record it separately. For comparability with Stage 2 (which stopped both the application and MySQL, started them again and timed the first `200`), you can scale both Deployments to `0`, scale them back and time until `/auth/login` answers; state which method you used.
- Measure 2: image size inside the cluster (`minikube image ls`) plus the cluster's disk (`minikube ssh -- df -h`); platform and application layers separately. Stage 2 reported the application image, the MySQL image and the volume separately; use a similar split and write down what is counted.
- Measure 3: `minikube addons enable metrics-server`, wait a few minutes, then `kubectl top pods` after 2 minutes idle. Stage 2 counted the containers only (not the guest OS or the Docker daemon); say what you include.
- Measure 4: `kubectl delete pod <POD_NAME>` (and, for the whole application, `kubectl scale deployment carepoint --replicas=0` then back to 2): record automatic recovery and seconds until the site answers.
- Measure 5: `kubectl scale deployment carepoint --replicas=4` - record the one command, the time until four Pods are Ready, and the extra memory. Stage 2 started four new containers with four commands, whereas here you start from two running replicas; state this so the comparison is read correctly.
- Measure 6: scratch change -> `docker build -t clinic-app:v2 .` -> `minikube image load clinic-app:v2` -> `kubectl set image deployment/carepoint carepoint=clinic-app:v2` -> `kubectl rollout status deployment/carepoint`; time and downtime. Do not commit the scratch change; restore `v1` afterwards. As in the common definition below, the change must be visible, and you must show that the new version is actually served (for example with `curl` and `grep`, or a browser screenshot), because a `200` from `/auth/login` does not distinguish v1 from v2.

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

Create `stage-3-kubernetes/README.md` (no placeholder exists). Required sections:
1. Purpose
2. Environment (minikube, kubectl versions, driver, CPU/memory)
3. How the image gets into the cluster
4. Database approach for Stage 3 (default plan or the coordinator's decision), including the PVC and why it is used
5. Apply the manifests (exact commands) and how to reach the application
6. Self-healing test for an application Pod and for the MySQL Pod (real output) and scaling test (real output)
7. Plain-language explanation of Deployment, ReplicaSet, Pod and Service
8. Tests and results; screenshots (table *file -> what it proves*)
9. Measurements summary
10. Troubleshooting, limitations
11. **Fallback design explanation** - only if the fallback is triggered (see above)
12. **AI use declaration** and **Open-source software and images used**
13. Status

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

- `Stage 3: add Deployment (2 replicas) and Service manifests`
- `Stage 3: document self-healing test with screenshots`
- `Stage 3: add scaling 2 to 4 evidence`
- `Stage 3: add measurements and troubleshooting notes`

## How to submit your work (GitHub Desktop, step by step)

**Branch vs folder.** A *branch* is your own line of work inside the repository. A *folder* is only a directory of files. Creating a branch does not create a folder, and `Pull` / `Update from main` does not turn a branch into a folder: it copies new commits from `main` into the branch you are on. Your branch `feature/stage-3-kubernetes` already exists on GitHub and is currently **behind `main`**, so you must update it first.

1. Open **GitHub Desktop**. Check that **Current Repository** is the CarePoint repository.
2. Click **Current Branch** and choose `feature/stage-3-kubernetes`.
3. Click **Fetch origin**.
4. Menu **Branch -> Update from main**. This brings in the folders, the `.dockerignore`, and the documents the coordinator added to `main`. If GitHub Desktop reports conflicts, stop and message the coordinator.
5. Confirm the **Current Branch** label still shows `feature/stage-3-kubernetes`.
6. Work only in the files you own (see "Files you own"). Do not edit anything else.
7. In the **Changes** tab review **every** file before committing. Never commit: `.env`, `.env.*`, passwords, tokens, keys, `venv/`, `__pycache__/`, VM disk files (`.vdi`, `.iso`), image archives (`.tar`), database dumps, or any file outside your folder. Screenshots must not show passwords.
8. Write a clear message in **Summary** (examples are listed below) and press **Commit to feature/stage-3-kubernetes**.
9. Press **Push origin**.
10. Press **Create Pull Request** (or on github.com: *Pull requests -> New pull request*). Set **base = `main`**, **compare = `feature/stage-3-kubernetes`**.
11. Title: `Stage 3: minikube Deployment (2 replicas), Service, self-healing, scaling`. In the description write: what you implemented; what you tested and the **real** result; which screenshots and measurement files are included; what is still `Pending Execution`; your hours for the week; and any change you needed outside your folder (there should be none).
12. Do **not** merge it yourself. The coordinator reviews and merges. If changes are requested, commit and push again on the same branch; the Pull Request updates automatically.
13. Never push your stage work directly to `main`.

## 12. Hand-off

**To Member 5** (message them and point to your README):
1. The cluster details: minikube version, **driver**, CPU/memory, and how to start it.
2. Names to reuse: Deployment `carepoint` (label `app: carepoint`, container `carepoint`), Service `carepoint-service`, Secret `carepoint-env` (key names `SECRET_KEY`, `DATABASE_URL`, `SESSION_COOKIE_SECURE` - never values), image `clinic-app:v1`, and how the image was loaded.
3. How you expose the application to the host browser.
4. Your `deployment.yaml` and `service.yaml` in `stage-3-kubernetes/manifests/` (Member 5 copies them into Stage 4). Note: `mysql.yaml` is for Stage 3 only; in Stage 4 the database runs on the virtual machine, so the host in `DATABASE_URL` becomes the VM's IP address.

**To the coordinator:** Pull Request **before the Week 11 checkpoint** (if Checkpoint 2 is missed, the PDF says to agree a same-day recovery plan, because Stage 4 depends on it), your video clip, and your hours.

**Evidence that the hand-off is complete:** your README shows two Pods Running behind the Service, deletion and scaling; Member 5 confirms they can apply your manifests on a cluster.

## 13. Definition of Done

- [ ] minikube cluster running; versions and driver recorded
- [ ] Deployment with **2 replicas** and a Service; YAML files in `stage-3-kubernetes/manifests/`
- [ ] Application opens in the host browser; login works across replicas
- [ ] Self-healing demonstrated with real output and screenshots, for an application Pod and for the MySQL Pod (data still present, login works)
- [ ] Scaling 2 to 4 with **one command** demonstrated
- [ ] No real secret committed (`secret.example.yaml` has placeholders only)
- [ ] Screenshots saved, explained; measurements real or `Not applicable` + reason
- [ ] README complete incl. fallback section (only if triggered), AI-use and open-source sections
- [ ] Video clip given to the coordinator
- [ ] Pull Request opened from `feature/stage-3-kubernetes` to `main`; Member 5 informed; hours sent

## 14. Risks and things you must NOT modify

- Image not found in the cluster (the image was not loaded with `minikube image load`, or the tag differs from `clinic-app:v1`).
- Pods start but the site errors: wrong `DATABASE_URL`, or migrations were not run.
- Users are logged out randomly: different `SECRET_KEY` values (use one Secret).
- `ClusterIP` Service is not reachable from the host (use NodePort or port-forward).
- Low memory makes minikube fail: ask early for a laboratory machine.
- Committing a real Secret or `.env.*` file.
- Giving the MySQL Pod the label `app: carepoint`: the application Service would send requests to MySQL.
- Running `db upgrade` before MySQL is ready (Step 4b).
- An administrator e-mail with a `.test` domain: it is created, but login rejects it.
- No PVC for MySQL: after the MySQL Pod is deleted, the replacement Pod can start with an empty database (the Pod is recreated, but the data is not preserved).
- Testing the database connection or the login before the replacement MySQL Pod is ready: a PVC does not remove the short downtime (Step 8b).
- An old PVC holding data created with different passwords (MySQL ignores the new `MYSQL_*` values); delete the PVC only in your test environment.
- Too little minikube memory (MySQL used about 371 MiB in Stage 2).
- Editing the root `k8s/` files instead of copies.

**Do not modify:** application source, root `k8s/`, `Dockerfile`, `compose.yaml`, `.dockerignore`, other stage folders, `docs/`, `application/`, root `README.md`.

## 15. PDF requirements covered by this file

| PDF requirement | Where it is covered here | Status |
|---|---|---|
| Stage 3: minikube cluster | Step 1, test 1 | `Pending Execution` |
| Stage 3: Deployment with 2 replicas + Service | Steps 5-7, tests 2-5 | `Pending Execution` |
| Stage 3: self-healing | Step 8 (application Pod and MySQL Pod), tests 6 and 9 | `Pending Execution` |
| Stage 3: scaling 2 to 4 with one command | Step 9, test 7 | `Pending Execution` |
| Stage 3: YAML kept in the repository | Configs table | `Pending Execution` |
| Stage 3 database location | Prerequisites (default plan) | `Pending Decision` |
| Kubernetes fallback (Stage 3 part) | Fallback section | `Pending Decision` |
| Week 11 Checkpoint 2 and cluster-to-VM check | Tests 1-8 | `Pending Execution` |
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
