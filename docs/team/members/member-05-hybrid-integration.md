# Member 5 - Hybrid Kubernetes Integration Engineer (Stage 4, Kubernetes side)

> **Branch:** `feature/stage-4-hybrid-integration`  |  **Main folder:** `stage-4-hybrid/kubernetes/`  |  **Course:** CET 322 "One Service, Four Ways"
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

## Stage 4 ownership and file naming (shared by Members 4 and 5)

**Hybrid evidence file names (so that Members 4 and 5 never overwrite each other):** Member 4 uses `m4-NN-<what-it-shows>.png` and `m4-vm-measurements.md`; Member 5 uses `m5-NN-<what-it-shows>.png` and `m5-k8s-measurements.md`. Both folders are shared, but each file name belongs to exactly one member.

**Hybrid names (so Stage 4 does not collide with Stage 3 in the same cluster):** Deployment `carepoint-hybrid` (label `app: carepoint-hybrid`, container `carepoint`), Service `carepoint-hybrid-service`, Secret `carepoint-hybrid-env`. Image `clinic-app:v1`.

**Who does what in Stage 4 (agreed ownership):**

| Task | Does it | Supplies / verifies |
|---|---|---|
| VM, MySQL, remote access, VM IP, VM network mode | **Member 4** | - |
| Hybrid manifests, Secret, deployment on the Stage 3 cluster | **Member 5** | uses Member 4's connection details |
| Database schema migration and first administrator (`flask --app run.py db upgrade`, `seed_admin.py`, run **inside an application Pod**) | **Member 5** | Member 4 confirms the tables/admin row in MySQL (`SHOW TABLES;`, `SELECT ... FROM users`) and gives the database user the needed rights |
| **Pod-to-VM connectivity test** | **Member 5** | Member 4 gives the exact target (VM IP, port) and shows the connection arriving on the VM side (client address in `information_schema.processlist`) |
| Read/write test through the application | **Member 5** | Member 4 verifies the new rows in MySQL on the VM |
| Pod-deletion persistence test | **Member 5** | Member 4 verifies the same rows are still in MySQL afterwards |
| **Combined Hybrid measurements** (the Hybrid column of Table 7) | **Member 5** | Member 4 supplies the VM-side values in `m4-vm-measurements.md` |
| **Complete `stage-4-hybrid/README.md`** (incl. the one diagram and the placement explanation) | **Member 5** | Member 4 supplies `vm-config/VM_SIDE_NOTES.md` and **reviews** the finished README (GitHub Pull Request review) and supplies corrections |
| Stage 4 fallback (YAML + design explanation) | **Member 5** | Member 4 provides the VM-side contribution in `VM_SIDE_NOTES.md` |
| Week 11 alternative / TA approval | **Coordinator** contacts the TA | `Pending Decision` until approval is actually obtained |

## 1. Your role and objective

You own the **Kubernetes / integration side of Stage 4 - Hybrid** and the **complete Hybrid README** (PDF Table 4: *Integration and measurement lead*: "Stage 4 and the comparison table" for the Stage 4 part). Stage 4 is worth 3 of 20 marks.

PDF requirements for Stage 4:
- **Virtual machine:** the database runs on the VM from Stage 1. (Member 4)
- **Containers:** the application uses the image built in Stage 2 (`clinic-app:v1`). <- you
- **Kubernetes:** the application runs as a Deployment on the Stage 3 cluster and **connects to the database using the IP address of the virtual machine.** <- you
- Draw **one diagram** of the design and explain in a few sentences why each component is placed where it is. <- you write it
- Show that **the data is still present after the application Pods are deleted.** <- you run the test
- No new application code.
- **Accepted alternative** (Kubernetes cluster and containers *inside* the VM) needs the teaching assistant's agreement in **Week 11**. Status: `Pending Decision`; the coordinator contacts the TA; approval has **not** been obtained. Build the primary design until it is approved.

What the final integrated Hybrid environment must demonstrate (PDF Section 7.1 and Table 10): the application on Kubernetes **reads and writes** the database on the VM; **scaling from two to four replicas**; a Pod chosen by the TA is deleted and **the service continues to respond with its data intact**.

The Week 12 checkpoint question: **"Why is the database on a virtual machine? How does the application find it?"** (the application finds it by the VM's IP address in `DATABASE_URL`).

**Your agreed responsibilities beyond the manifests:** you run the **database migration**, you run the **Pod-to-VM connectivity test**, you collect the **combined Hybrid measurements**, you write the **complete `stage-4-hybrid/README.md`**, and you prepare the **Stage 4 fallback** (YAML + design explanation). Member 4 supplies the VM connection details and VM-side measurements, verifies the MySQL-side evidence, and reviews your README.

## 2. Your branch and the files you own

**Branch:** `feature/stage-4-hybrid-integration` (it already exists on GitHub; do not create other branches; never push stage work to `main`).

### Files you own

| File or folder | What goes there |
|---|---|
| `stage-4-hybrid/kubernetes/` | Hybrid manifests (`deployment.yaml`, `service.yaml`, `secret.example.yaml`) |
| `stage-4-hybrid/README.md` | **You create it** - the one complete Hybrid README (no placeholder exists) |
| `stage-4-hybrid/screenshots/m5-NN-*.png` | Your screenshots (prefix `m5-`) |
| `stage-4-hybrid/measurements/m5-k8s-measurements.md` | Template (already created) - fill it in, including the combined Hybrid values |

**Not yours:** `stage-4-hybrid/vm-config/` and `m4-*` files (Member 4), other stage folders, application source, root `k8s/`, `Dockerfile`, `compose.yaml`, `.dockerignore`, `docs/`, `application/`. Do not create a second Hybrid README.

## 3. Prerequisites and dependencies

- You have done **Branch -> Update from main**.
- **From Member 2:** image `clinic-app:v1`, the environment-variable list, port 8000.
- **From Member 3:** the minikube cluster (and its driver), `stage-3-kubernetes/manifests/deployment.yaml` and `service.yaml`, how the image is loaded into minikube.
- **From Member 4:** everything in "What you receive" (Section 12): VM IP, port, database name, user name, password (privately), schema status.
- Manifest drafting can start as soon as Member 3's manifests exist; the connection work starts as soon as Member 4's VM is reachable. The PDF (Section 10.2) asks for the cluster-to-VM reachability check **in Week 11**, so do the first Pod-to-VM test early.
- Tell Member 4 which minikube driver you use and (after the first test) which client address the VM sees.

## 4. Step-by-step plan

All commands are standard examples; record what you really ran. Placeholders: `<VM_IP>`, `<DB_USER>`, `<DB_PASSWORD>`.

**1. Start the cluster and load the image** (same as Stage 3)
```bash
minikube start
minikube image load clinic-app:v1
minikube image ls
```

**2. Prepare the Hybrid manifests** in `stage-4-hybrid/kubernetes/`
- Copy `stage-3-kubernetes/manifests/deployment.yaml` to `deployment.yaml` and change: Deployment name `carepoint-hybrid`, label `app: carepoint-hybrid` (in `matchLabels` **and** the Pod template), `replicas: 2`, and the Secret reference to `carepoint-hybrid-env`. Keep image `clinic-app:v1`, container name `carepoint`, port 8000.
- Copy `service.yaml`: name `carepoint-hybrid-service`, selector `app: carepoint-hybrid`, same type as Stage 3.
- `secret.example.yaml`: placeholders only (`SECRET_KEY: <LONG_RANDOM_SECRET>`, `DATABASE_URL: mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<VM_IP>:3306/carepoint?charset=utf8mb4`, `SESSION_COOKIE_SECURE: "false"`).

**3. Create the real Secret by hand** (the file is local only; `.env.*` is ignored by Git)
```text
# stage-4-hybrid/kubernetes/.env.hybrid
SECRET_KEY=<LONG_RANDOM_SECRET>
DATABASE_URL=mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<VM_IP>:3306/carepoint?charset=utf8mb4
SESSION_COOKIE_SECURE=false
```
```bash
kubectl create secret generic carepoint-hybrid-env --from-env-file=stage-4-hybrid/kubernetes/.env.hybrid
kubectl describe secret carepoint-hybrid-env
```
`describe` shows key names and sizes only, which is safe to screenshot. The VM IP is a **number you receive from Member 4** - never guess it.

**4. Deploy**
```bash
kubectl apply -f stage-4-hybrid/kubernetes/deployment.yaml
kubectl apply -f stage-4-hybrid/kubernetes/service.yaml
kubectl wait --for=condition=ready pod -l app=carepoint-hybrid --timeout=120s
kubectl get pods -l app=carepoint-hybrid
```

**5. Pod-to-VM connectivity test (YOUR task)** - run from **inside** an application Pod, not from your host:
```bash
kubectl exec deploy/carepoint-hybrid -- python -c "import socket; s=socket.create_connection(('<VM_IP>',3306),5); print('TCP connection to the VM database port OK'); s.close()"
```
Tell Member 4 when you run it so they can capture the client address on the VM. If it fails, record the real error and work with Member 4 (network mode, MySQL bind address, firewall, user host) before going on.

**6. Database migration and first administrator (YOUR task)** - inside a Pod, which also proves the application can log in to MySQL:
```bash
kubectl exec deploy/carepoint-hybrid -- flask --app run.py db current
kubectl exec deploy/carepoint-hybrid -- flask --app run.py db upgrade
kubectl exec deploy/carepoint-hybrid -- env ADMIN_EMAIL='<ADMIN_EMAIL>' ADMIN_PASSWORD='<AT_LEAST_12_CHARACTERS>' python seed_admin.py
```
If Stage 1 already created the tables and an administrator, `db upgrade` changes nothing and `seed_admin.py` prints "Administrator already exists."; that is fine. Ask Member 4 to confirm the tables on the VM.

**7. Open the application and run the read/write test**
```bash
minikube service carepoint-hybrid-service --url        # if the Service is NodePort
kubectl port-forward service/carepoint-hybrid-service 8000:8000   # if ClusterIP
```
Write down the exact time. Log in as the administrator, add a specialty and a doctor; register a synthetic patient; book an appointment. Tell Member 4 so they can verify the rows on the VM.

**8. Pod-deletion persistence test (YOUR task)** - the TA will choose the Pod in the demonstration, so practise with any Pod:
```bash
kubectl get pods -l app=carepoint-hybrid
kubectl delete pod -l app=carepoint-hybrid
kubectl get pods -l app=carepoint-hybrid -w
```
Wait for new Pods, log in again, and show the **same** patient, doctor and appointment. Tell Member 4 to run the same MySQL queries again.

**9. Scaling demo (PDF Section 7.1)**
```bash
kubectl scale deployment carepoint-hybrid --replicas=4
kubectl get pods -l app=carepoint-hybrid
```
Scale back with `--replicas=2`.

**10. Combined Hybrid measurements (YOUR task)** - Section 8. **11. Backup-video clip** (~30-45 s: Pods, the app reading/writing, a Pod deleted, data intact).

**12. Write the complete `stage-4-hybrid/README.md`** (structure in Section 9). Copy the VM-side text from Member 4's `vm-config/VM_SIDE_NOTES.md`. Include **one diagram** (a Mermaid diagram is fine) and **a few sentences explaining why each component is placed where it is**: the database is long-lived data kept on a dedicated VM; the application is packaged once as a container image (Stage 2); Kubernetes runs and repairs several copies of the application (Stage 3). Draw only what you actually built and tested.

**13. Ask Member 4 to review the README** on your Pull Request, fix their comments, then submit.

## Fallback (only if no cluster can run) - `Pending Decision` until the coordinator confirms it is needed

PDF: "If a cluster still cannot be run, the team submits its YAML files and a short explanation of the intended design, and Stages 3 and 4 are each assessed at up to half of their marks" (up to 1.5 of 3 for Stage 4, PDF Section 10.3). **You** prepare the Stage 4 part: the Hybrid YAML in `stage-4-hybrid/kubernetes/` (syntax-checked even if it cannot be applied) and a README section **"Fallback design explanation"** (half a page) that includes Member 4's **"Fallback VM-side contribution"** paragraph. Do not invent results for a cluster that did not run.

## 5. Configuration files and where they go

| File | Location | Notes |
|---|---|---|
| Hybrid Deployment | `stage-4-hybrid/kubernetes/deployment.yaml` | Name `carepoint-hybrid`, 2 replicas, image `clinic-app:v1`, Secret `carepoint-hybrid-env` |
| Hybrid Service | `stage-4-hybrid/kubernetes/service.yaml` | Name `carepoint-hybrid-service` |
| Secret **example** | `stage-4-hybrid/kubernetes/secret.example.yaml` | Placeholders only |
| Real env file | `stage-4-hybrid/kubernetes/.env.hybrid` | Local only; ignored by Git; never committed |
| Hybrid README | `stage-4-hybrid/README.md` | Complete, written by you |

## 6. Tests and checkpoint

**Professor's Week 12 checkpoint (PDF Table 10) - Checkpoint 3:** *the application on Kubernetes reads and writes the database on the virtual machine; data remains after the Pods are deleted.*

| # | Test | Who | Pass condition | Status at start |
|---|---|---|---|---|
| 1 | Hybrid Pods running from `clinic-app:v1` | you | Pods `Running` | Pending Execution |
| 2 | **Pod-to-VM connectivity** | **you** | TCP connection from inside a Pod succeeds | Pending Execution |
| 3 | Migration / administrator | **you** run it; Member 4 verifies | tables exist on the VM | Pending Execution |
| 4 | Application in the host browser | you | pages load; login works | Pending Execution |
| 5 | Write through the application | you write; Member 4 verifies in MySQL | rows visible on the VM | Pending Execution |
| 6 | Delete the Pods; they are recreated | you | new Pods `Running` | Pending Execution |
| 7 | Same data after recreation | you; Member 4 verifies | same rows in the app and in MySQL | Pending Execution |
| 8 | Scale 2 to 4 (demo item) | you | four Pods `Running`, site answers | Pending Execution |

## 7. Screenshots

Save in `stage-4-hybrid/screenshots/` with the prefix `m5-`:

| File name (example) | Must show |
|---|---|
| `m5-01-cluster-and-deployment.png` | minikube status and the Hybrid Deployment |
| `m5-02-pods-running.png` | Application Pods `Running` |
| `m5-03-secret-keys.png` | `kubectl describe secret` (key names only, **no values**) |
| `m5-04-pod-to-vm-connection.png` | The connectivity command run **inside a Pod** and its success |
| `m5-05-migration-output.png` | `db current` / `db upgrade` output from the Pod |
| `m5-06-application-in-browser.png` | Browser with the app (address bar visible) |
| `m5-07-write-test.png` | Data created through the app (synthetic) |
| `m5-08-pod-deleted-and-recreated.png` | Pods before/after the deletion |
| `m5-09-data-still-present.png` | The same data shown by the app afterwards |
| `m5-10-scaling-to-four.png` | The scale command and four Pods |
| `m5-11-measurement-evidence-NN.png` | Raw measurement output |

## Screenshot rules

- Screenshots must be **real**, taken by you from your own working implementation. Never reuse or invent one.
- Number them (`01-...png`, `02-...png`) with a descriptive name. Store them only in your stage's `screenshots/` folder (Stage 4 uses prefixes `m4-`, `m5-`, `joint-`).
- Show the whole window: the command you typed and its output; for the browser, include the address bar.
- Hide secrets. No passwords, tokens, `.env` contents, or connection strings with a password. Retake the shot if anything sensitive is visible.
- Use **synthetic data only** (invented names, e-mails and phone numbers). Do not type your real e-mail address or phone number into the application.
- In your README add a table: *file name -> what it proves*. A screenshot that is not explained is not evidence.

## 8. Measurements

Fill in `stage-4-hybrid/measurements/m5-k8s-measurements.md`. **You collect the combined Hybrid values** (the Hybrid column of the PDF's Table 7); Member 4 supplies the VM-side values in `m4-vm-measurements.md`. Definition of "the Hybrid service": the application Pods on minikube **plus** MySQL on the VM. Report the Kubernetes-side value, the VM-side value (taken from Member 4's file) and the combined value, and say how the combination was made.
- Measure 1: from stopped (VM powered off; Deployment scaled to 0) until `/auth/login` answers through Kubernetes. Record (a) VM + MySQL ready time (Member 4's value), (b) Pods Ready to first answer (yours), (c) the end-to-end time you measured. The cluster itself (`minikube start`) is excluded and recorded separately.
- Measure 2: application image inside the cluster + cluster disk (your side) and the VM disk (Member 4's value); layers separately; the combined value is the sum, listed per component.
- Measure 3: `kubectl top pods` after 2 minutes idle (needs `minikube addons enable metrics-server`) plus the VM's idle memory (Member 4's value); per component and sum.
- Measure 4: `kubectl delete pod -l app=carepoint-hybrid` (and scale to 0 then back): automatic recovery, seconds until the site answers, manual steps. (This is the PDF's self-healing item; note that the database stays up on the VM.)
- Measure 5: `kubectl scale deployment carepoint-hybrid --replicas=4` - one command; time and extra memory. The database is not copied (one VM database serves all copies); say so.
- Measure 6: scratch change -> `docker build -t clinic-app:v2 .` -> `minikube image load clinic-app:v2` -> `kubectl set image deployment/carepoint-hybrid carepoint=clinic-app:v2` -> `kubectl rollout status deployment/carepoint-hybrid`; time and downtime. Do not commit the scratch change; restore `v1`.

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

Create the **one** `stage-4-hybrid/README.md` (there is no placeholder). Required sections:
1. Purpose and the PDF Stage 4 requirement
2. Hybrid architecture: **one diagram** (draw only what was built) and **a few sentences explaining why each component is placed where it is** (VM = database, container image = application, Kubernetes = running and repairing copies)
3. **Part A - VM and database side** (copied from Member 4's `VM_SIDE_NOTES.md`): environment, network mode and verified IP, MySQL access settings (no credentials), connection tests, VM-side verification
4. **Part B - Kubernetes and application side**: environment, manifests, how the VM IP is supplied (Secret), the **Pod-to-VM connectivity test**, the **migration**, the read/write test, the **Pod-deletion persistence test**, scaling 2 to 4
5. Tests and results (table above)
6. Evidence index: every `m4-*` and `m5-*` file with *what it proves*
7. Measurements: the combined Hybrid values and how they were combined (links to `m4-vm-measurements.md`, `m5-k8s-measurements.md`)
8. Week 11 alternative: state clearly whether the TA's agreement was obtained (`Pending Decision` until it is)
9. Troubleshooting, known limitations
10. **Fallback design explanation** - only if the fallback is triggered
11. **AI use declaration** and **Open-source software and images used** (yours and Member 4's)
12. Status

Member 4 reviews it on your Pull Request; wait for their approval before the coordinator merges.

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

- `Stage 4 K8s: add Hybrid Deployment and Service manifests`
- `Stage 4 K8s: add Pod-to-VM connectivity and migration evidence`
- `Stage 4 K8s: add read/write and Pod-deletion persistence evidence`
- `Stage 4: add complete Hybrid README and combined measurements`

## How to submit your work (GitHub Desktop, step by step)

**Branch vs folder.** A *branch* is your own line of work inside the repository. A *folder* is only a directory of files. Creating a branch does not create a folder, and `Pull` / `Update from main` does not turn a branch into a folder: it copies new commits from `main` into the branch you are on. Your branch `feature/stage-4-hybrid-integration` already exists on GitHub and is currently **behind `main`**, so you must update it first.

1. Open **GitHub Desktop**. Check that **Current Repository** is the CarePoint repository.
2. Click **Current Branch** and choose `feature/stage-4-hybrid-integration`.
3. Click **Fetch origin**.
4. Menu **Branch -> Update from main**. This brings in the folders, the `.dockerignore`, and the documents the coordinator added to `main`. If GitHub Desktop reports conflicts, stop and message the coordinator.
5. Confirm the **Current Branch** label still shows `feature/stage-4-hybrid-integration`.
6. Work only in the files you own (see "Files you own"). Do not edit anything else.
7. In the **Changes** tab review **every** file before committing. Never commit: `.env`, `.env.*`, passwords, tokens, keys, `venv/`, `__pycache__/`, VM disk files (`.vdi`, `.iso`), database dumps, or any file outside your folder. Screenshots must not show passwords.
8. Write a clear message in **Summary** (examples are listed below) and press **Commit to feature/stage-4-hybrid-integration**.
9. Press **Push origin**.
10. Press **Create Pull Request** (or on github.com: *Pull requests -> New pull request*). Set **base = `main`**, **compare = `feature/stage-4-hybrid-integration`**.
11. Title: `Stage 4 (Kubernetes side): application on Kubernetes using the database on the VM`. In the description write: what you implemented; what you tested and the **real** result; which screenshots and measurement files are included; what is still `Pending Execution`; your hours for the week; and any change you needed outside your folder (there should be none).
12. Do **not** merge it yourself. The coordinator reviews and merges. If changes are requested, commit and push again on the same branch; the Pull Request updates automatically.
13. Never push your stage work directly to `main`.

## 12. Hand-off

**What you receive from Member 4** (in `stage-4-hybrid/vm-config/connection-details.md` and by message): the verified VM IP and network mode; MySQL port; database name; database user and allowed client address; confirmation that MySQL accepts outside connections; the password (**privately**); whether the schema and administrator already exist; the exact Pod-test target.

**What you give back to Member 4:** your minikube driver/network details; the time and result of the Pod-to-VM test (so they can capture the client address); the time of the write test; the time of the Pod deletion; the finished README for review.

**To the coordinator:** your Pull Request (open it **after** Member 4's so the VM-side files are already merged); it contains `kubernetes/`, `README.md`, `m5-*` screenshots, `m5-k8s-measurements.md`. Also your video clip (the Hybrid clip is the key one for the demo) and your hours.

**Evidence that the integration is complete:** a write made through the Kubernetes application is visible in MySQL on the VM (`m4-06`), the Pods are deleted and recreated, and the same data is shown again (`m5-09`, `m4-07`).

## 13. Definition of Done

- [ ] Hybrid Deployment (2 replicas) running from `clinic-app:v1` on the Stage 3 cluster
- [ ] `DATABASE_URL` uses the **verified** VM IP, supplied through a Secret created by hand; nothing secret committed
- [ ] **Pod-to-VM connectivity test** passed from inside a Pod; screenshot saved
- [ ] **Migration** run from a Pod; Member 4 confirmed the tables
- [ ] Read/write test done; Member 4 confirmed the rows on the VM
- [ ] Pods deleted and recreated; the **same data** is shown and confirmed in MySQL
- [ ] Scaling 2 to 4 demonstrated
- [ ] **Combined Hybrid measurements** collected (Hybrid column of Table 7), with Member 4's VM-side values
- [ ] `stage-4-hybrid/README.md` complete: diagram, placement explanation, Parts A and B, evidence index, AI-use and open-source sections; Member 4 reviewed it
- [ ] Fallback section prepared only if the fallback is triggered; Week 11 alternative status stated honestly
- [ ] Video clip given to the coordinator
- [ ] Pull Request opened from `feature/stage-4-hybrid-integration` to `main`; hours sent

## 14. Risks and things you must NOT modify

- The Pods cannot reach the VM (network mode, driver, bind address, firewall, user host). Test from a Pod early - the PDF asks to confirm this in Week 11.
- A wrong or stale VM IP after a reboot: ask Member 4 to re-verify before every demonstration.
- Using the Stage 3 names and clashing with the Stage 3 Deployment: use the `carepoint-hybrid` names.
- `SECRET_KEY` different between replicas (use the single Secret).
- The database password in a screenshot, YAML, README or commit message.
- Believing data persisted without comparing the data before and after the Pod deletion.
- Drawing a diagram of a design you did not build.

**Do not modify:** application source, `stage-4-hybrid/vm-config/`, `m4-*` files, root `k8s/`, `Dockerfile`, `compose.yaml`, `.dockerignore`, other stage folders, `docs/`, `application/`.

## 15. PDF requirements covered by this file

| PDF requirement | Where it is covered here | Status |
|---|---|---|
| Stage 4: application uses the Stage 2 image on the Stage 3 cluster | Steps 1-4 | `Pending Execution` |
| Stage 4: connects to the DB using the VM IP | Steps 3, 5 | `Pending Execution` |
| Stage 4: one diagram + why each component is placed where it is | Step 12, README section 2 | `Pending Execution` |
| Stage 4: data still present after Pod deletion | Step 8, tests 6-7 | `Pending Execution` |
| Stage 4 live demo: scaling 2 to 4; TA-chosen Pod deleted | Steps 8-9 | `Pending Execution` |
| Schema migration and Pod-to-VM test ownership | Steps 5-6 | `Pending Execution` |
| Combined Hybrid measurements | Measurements | `Pending Execution` |
| Stage 4 fallback (YAML + design explanation) | Fallback section | `Pending Decision` |
| Week 11 alternative - TA approval | Role section; README section 8 | `Pending Decision` |
| Week 12 Checkpoint 3 | Tests | `Pending Execution` |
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
