# Member 4 - Hybrid VM and Database Engineer (Stage 4, VM side)

> **Branch:** `feature/stage-4-hybrid-vm`  |  **Main folder:** `stage-4-hybrid/vm-config/`  |  **Course:** CET 322 "One Service, Four Ways"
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

You own the **VM / database side of Stage 4 - Hybrid** (PDF Table 4: *VM engineer*: "Stage 1, and the database virtual machine in Stage 4"). Stage 4 is worth 3 of 20 marks.

PDF requirements for Stage 4 (the whole stage, shared with Member 5):
- **Virtual machine: the database runs on the virtual machine from Stage 1.** <- your part
- **Containers:** the application uses the image built in Stage 2. (Member 5)
- **Kubernetes:** the application runs as a Deployment on the Stage 3 cluster and **connects to the database using the IP address of the virtual machine.** (Member 5; you provide the IP and make the database reachable)
- Draw **one diagram** of the design and explain in a few sentences why each component is placed where it is. (Member 5 writes it; you review)
- Show that **the data is still present after the application Pods are deleted.** (Member 5 does the test; you verify the data in MySQL)
- No new application code is required.
- **Accepted alternative** (running the Kubernetes cluster inside the VM) must be agreed with the teaching assistant in **Week 11**. Status: `Pending Decision` - the coordinator contacts the TA; approval has **not** been obtained. Until approved, build the primary design above.

The Week 12 checkpoint question is "**Why is the database on a virtual machine? How does the application find it?**" (Answer: a database is long-lived, stateful data that suits a dedicated VM; the application finds it by the VM's IP address, which is stored in `DATABASE_URL`.)

**Where your responsibility ends:** you make MySQL on the VM reachable, safe, documented and verified; you hand Member 5 the connection details; you verify the MySQL-side evidence; you supply VM-side measurements and VM-side README text; and you review Member 5's finished `stage-4-hybrid/README.md`. You do **not** write Kubernetes manifests, run the Pod-to-VM test, run the migration, or write the README yourself - those are Member 5's.

## 2. Your branch and the files you own

**Branch:** `feature/stage-4-hybrid-vm` (it already exists on GitHub; do not create other branches; never push stage work to `main`).

### Files you own

| File or folder | What goes there |
|---|---|
| `stage-4-hybrid/vm-config/` | Everything about the VM side (no secrets): `connection-details.md`, `mysql-access.md`, `VM_SIDE_NOTES.md` |
| `stage-4-hybrid/screenshots/m4-NN-*.png` | Your screenshots (prefix `m4-`) |
| `stage-4-hybrid/measurements/m4-vm-measurements.md` | Template (already created) - fill it in |

**Not yours:** `stage-4-hybrid/kubernetes/` and `stage-4-hybrid/README.md` (Member 5 - you review, you do not edit), `m5-*` files, other stage folders, application source, root deployment files, `docs/`, `application/`.

## 3. Prerequisites and dependencies

- You have done **Branch -> Update from main**.
- **Depends on Member 1:** the Stage 1 VM with MySQL installed, the database `carepoint`, the database user name, the network mode (Member 1's hand-off, Section 12 of Member 1's file). If it is not ready, prepare the plan and test on your own copy of the VM, but the Stage 4 VM must be the Stage 1 VM (PDF).
- **Depends on Member 3 / Member 5 for the final tests:** a running minikube cluster. Ask Member 3 early which minikube driver is used, because it decides which address the VM will see as the client.
- The PDF (Section 10.2) asks the TA to confirm **in Week 11** that the cluster can reach the VM. Start the reachability work as soon as the VM and the cluster exist - do not wait until Week 12.
- You need to know: the Stage 1 README (how the VM was built), Member 5's minikube driver, and the connection test Member 5 will run.

## 4. Step-by-step plan

All commands are standard Ubuntu/MySQL examples; record what you really ran. Placeholders: `<VM_IP>`, `<CLIENT_ADDR>`, `<DB_USER>`, `<DB_PASSWORD>`.

**1. Start the Stage 1 VM and find its address**
```bash
ip -4 addr show
sudo systemctl status mysql
```
Write down the VirtualBox network mode. The IP must be an address that the **Kubernetes environment** can reach (a bridged or host-only address; a NAT-only VM has no such address). Test from the host: `ping <VM_IP>`.

**2. Make MySQL listen on the VM address.** Ubuntu's MySQL listens on `127.0.0.1` by default, which refuses outside connections.
```bash
sudo grep -n bind-address /etc/mysql/mysql.conf.d/mysqld.cnf
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf       # set: bind-address = 0.0.0.0
sudo systemctl restart mysql
ss -ltnp | grep 3306
```
(`0.0.0.0` listens on all addresses; you may use `<VM_IP>` instead. Record the line you set.)

**3. Allow the database user to connect from the Kubernetes side**
```bash
sudo mysql
```
```sql
CREATE USER IF NOT EXISTS '<DB_USER>'@'<CLIENT_ADDR>' IDENTIFIED BY '<DB_PASSWORD>';
GRANT ALL PRIVILEGES ON carepoint.* TO '<DB_USER>'@'<CLIENT_ADDR>';
FLUSH PRIVILEGES;
SELECT user, host FROM mysql.user;
```
`<CLIENT_ADDR>` is the address the VM sees the connection coming from. At first you may not know it: use `'%'` (any address) **only on the private lab network**, then restrict it after Step 6 shows the real address. The user needs rights to create tables because Member 5 runs the migration.

**4. Firewall check**
```bash
sudo ufw status
```
If `ufw` is active, allow the MySQL port from the client address: `sudo ufw allow from <CLIENT_ADDR> to any port 3306 proto tcp`. If it is inactive, record that.

**5. Test reachability from outside the VM** (from the host computer; install a MySQL client if needed)
```bash
nc -vz <VM_IP> 3306
mysql -h <VM_IP> -u <DB_USER> -p carepoint
```

**6. Support Member 5's Pod-to-VM test.** Member 5 runs the connection from inside an application Pod (their job). While they do, run on the VM:
```bash
sudo mysql -e "SELECT user, host FROM information_schema.processlist;"
```
The `host` column shows the client address the VM sees. Give it to Member 5 and use it to tighten `<CLIENT_ADDR>`. Screenshot it.

**7. Verify the schema and the administrator after Member 5 runs the migration**
```bash
sudo mysql -e "USE carepoint; SHOW TABLES;"
sudo mysql -e "USE carepoint; SELECT id, email, role FROM users;"
sudo mysql -e "USE carepoint; SELECT * FROM alembic_version;"
```
Expected: the seven application tables (`users`, `patients`, `doctors`, `specialties`, `appointments`, `intakes`, `messages`) plus `alembic_version`. If Member 1's Stage 1 already created them, `db upgrade` changes nothing and that is fine. Screenshot it (no password hashes visible).

**8. Verify the data written through Kubernetes** (when Member 5 tells you the time of the write test)
```bash
sudo mysql -e "USE carepoint; SELECT id, email, role FROM users;"
sudo mysql -e "USE carepoint; SELECT id, patient_id, doctor_id, status FROM appointments;"
```
Then, after Member 5 deletes the application Pods and they are recreated, run the **same** queries and show that the same rows are still there. Screenshot both (synthetic data only).

**9. Measurements** (Section 8, VM-side values). **10. Backup-video clip:** ~30 seconds of the VM running MySQL and the rows being queried.

**11. Write `stage-4-hybrid/vm-config/VM_SIDE_NOTES.md`** for Member 5 to copy into the README (Part A). It must contain, without secrets: the VM environment (VirtualBox/Ubuntu/MySQL versions, resources), the network mode and verified IP, what you changed in MySQL and why, the connection test results, the VM-side evidence list (file -> what it proves), your AI-use declaration, your open-source list, your hours summary, and a short **"Fallback VM-side contribution"** paragraph (what the VM and MySQL would be in the intended design if no cluster could run).

**12. Review Member 5's finished README** on their Pull Request (Section 9), then submit your own Pull Request.

## 5. Configuration files and where they go

| File | Location | Notes |
|---|---|---|
| Connection details sheet | `stage-4-hybrid/vm-config/connection-details.md` | `<VM_IP>` as verified, MySQL port, database name, database user name, allowed client address, network mode. **Never the password.** |
| MySQL access notes | `stage-4-hybrid/vm-config/mysql-access.md` | The changed lines/commands (bind address, user, firewall) and why |
| VM-side notes for the README | `stage-4-hybrid/vm-config/VM_SIDE_NOTES.md` | See Step 11 |
| Copy of changed config (optional) | `stage-4-hybrid/vm-config/` | Only the changed settings; no secrets |

## 6. Tests and checkpoint

**Professor's Week 12 checkpoint (PDF Table 10) - Checkpoint 3:** *the application on Kubernetes reads and writes the database on the virtual machine; data remains after the Pods are deleted.* Questions: **"Why is the database on a virtual machine?"** and **"How does the application find it?"** Also expect the self-healing question in the final demonstration (the TA deletes a Pod of their choice).

| # | Test | Who runs it | Your evidence | Status at start |
|---|---|---|---|---|
| 1 | VM running, MySQL active | you | `m4-01` | Pending Execution |
| 2 | MySQL reachable from outside the VM by IP | you | `m4-03` | Pending Execution |
| 3 | MySQL reachable **from inside an application Pod** | **Member 5** | `m4-04` (client address on the VM side) | Pending Execution |
| 4 | Tables and administrator exist after the migration | Member 5 runs it, you verify | `m4-05` | Pending Execution |
| 5 | Rows written through the Kubernetes application are in MySQL | Member 5 writes, you verify | `m4-06` | Pending Execution |
| 6 | The same rows remain after the Pods are deleted and recreated | Member 5 deletes, you verify | `m4-07` | Pending Execution |

## 7. Screenshots

Save in `stage-4-hybrid/screenshots/` with the prefix `m4-`:

| File name (example) | Must show |
|---|---|
| `m4-01-vm-and-mysql-running.png` | VM running, MySQL `active (running)`, MySQL version |
| `m4-02-vm-network-config.png` | VirtualBox network settings and `ip -4 addr` (the verified VM address) |
| `m4-03-mysql-access-and-remote-test.png` | The bind-address line, the user/host list (no password hashes) and a successful remote connection |
| `m4-04-client-address-seen-by-vm.png` | `information_schema.processlist` while Member 5's Pod is connected |
| `m4-05-tables-after-migration.png` | `SHOW TABLES;` and the `alembic_version` row |
| `m4-06-rows-written-by-app.png` | Rows created through the Kubernetes application |
| `m4-07-rows-after-pod-delete.png` | The same rows after the Pods were recreated |
| `m4-08-measurement-evidence-NN.png` | Raw measurement output |

## Screenshot rules

- Screenshots must be **real**, taken by you from your own working implementation. Never reuse or invent one.
- Number them (`01-...png`, `02-...png`) with a descriptive name. Store them only in your stage's `screenshots/` folder (Stage 4 uses prefixes `m4-`, `m5-`, `joint-`).
- Show the whole window: the command you typed and its output; for the browser, include the address bar.
- Hide secrets. No passwords, tokens, `.env` contents, or connection strings with a password. Retake the shot if anything sensitive is visible.
- Use **synthetic data only** (invented names, e-mails and phone numbers). Do not type your real e-mail address or phone number into the application.
- In your README add a table: *file name -> what it proves*. A screenshot that is not explained is not evidence.

## 8. Measurements

Fill in `stage-4-hybrid/measurements/m4-vm-measurements.md`. You supply the **VM-side values**; **Member 5 collects the combined Hybrid measurements** and builds the Hybrid column of Table 7 from your file and theirs.
- Measure 1: seconds from starting the VM (from powered off) until MySQL accepts a connection (for example `mysqladmin ping` or `nc -vz <VM_IP> 3306` succeeds). Record it as the VM-side component of the Hybrid start time.
- Measure 2: size of the VM disk file on the host and `df -h` inside the VM; platform and database layers separately.
- Measure 3: `free -m` inside the VM after 2 minutes idle (whole guest) and the memory of the `mysqld` process.
- Measures 4, 5, 6: these concern the **application**, which runs on the Kubernetes side. Write `Not applicable` with that reason. (You may optionally note what the application shows when you stop MySQL; label it "extra observation".)
Use the common definitions below.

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

You do **not** create `stage-4-hybrid/README.md`. **Member 5 writes the complete Hybrid README.** Your contribution to it is `stage-4-hybrid/vm-config/VM_SIDE_NOTES.md` (Step 11), which Member 5 copies into the README. After Member 5 opens their Pull Request, **review the README** on GitHub: open their Pull Request -> *Files changed* -> *Review changes* -> comment on wrong or missing VM-side facts (IP, network mode, MySQL settings, test results, evidence descriptions) -> choose *Approve* or *Request changes*. Check that: no password or secret appears, every `m4-*` screenshot is described correctly, and the diagram and placement explanation match what you built.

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

- `Stage 4 VM: document MySQL remote access configuration`
- `Stage 4 VM: add connection details (no credentials)`
- `Stage 4 VM: add VM-side verification screenshots`
- `Stage 4 VM: add VM-side measurements and notes for the README`

## How to submit your work (GitHub Desktop, step by step)

**Branch vs folder.** A *branch* is your own line of work inside the repository. A *folder* is only a directory of files. Creating a branch does not create a folder, and `Pull` / `Update from main` does not turn a branch into a folder: it copies new commits from `main` into the branch you are on. Your branch `feature/stage-4-hybrid-vm` already exists on GitHub and is currently **behind `main`**, so you must update it first.

1. Open **GitHub Desktop**. Check that **Current Repository** is the CarePoint repository.
2. Click **Current Branch** and choose `feature/stage-4-hybrid-vm`.
3. Click **Fetch origin**.
4. Menu **Branch -> Update from main**. This brings in the folders, the `.dockerignore`, and the documents the coordinator added to `main`. If GitHub Desktop reports conflicts, stop and message the coordinator.
5. Confirm the **Current Branch** label still shows `feature/stage-4-hybrid-vm`.
6. Work only in the files you own (see "Files you own"). Do not edit anything else.
7. In the **Changes** tab review **every** file before committing. Never commit: `.env`, `.env.*`, passwords, tokens, keys, `venv/`, `__pycache__/`, VM disk files (`.vdi`, `.iso`), database dumps, or any file outside your folder. Screenshots must not show passwords.
8. Write a clear message in **Summary** (examples are listed below) and press **Commit to feature/stage-4-hybrid-vm**.
9. Press **Push origin**.
10. Press **Create Pull Request** (or on github.com: *Pull requests -> New pull request*). Set **base = `main`**, **compare = `feature/stage-4-hybrid-vm`**.
11. Title: `Stage 4 (VM side): MySQL on the Stage 1 VM, remote access, evidence and measurements`. In the description write: what you implemented; what you tested and the **real** result; which screenshots and measurement files are included; what is still `Pending Execution`; your hours for the week; and any change you needed outside your folder (there should be none).
12. Do **not** merge it yourself. The coordinator reviews and merges. If changes are requested, commit and push again on the same branch; the Pull Request updates automatically.
13. Never push your stage work directly to `main`.

## 12. Hand-off

**To Member 5** - deliver as soon as the VM is reachable, and update when anything changes. Put it in `stage-4-hybrid/vm-config/connection-details.md` and message Member 5:
1. **VM IP address** that the Kubernetes environment can reach (verified by a test) and the VirtualBox network mode.
2. **MySQL port** (default 3306), **database name** (`carepoint`), **database user name**, and the **allowed client address**.
3. Confirmation that MySQL listens on the VM address and that the firewall allows the connection.
4. **The password - shared privately** (direct message, never Git, never a screenshot).
5. Whether the tables already exist (state of `alembic_version`) and whether an administrator already exists.
6. The exact target for the Pod test: host `<VM_IP>`, port `3306`.
7. A reminder of the DB user's rights: it can create tables (needed for the migration).

**What you receive from Member 5:** the minikube driver/network details, the result of the Pod-to-VM test, the time of the write test, the time of the Pod deletion.

**To the coordinator:** your Pull Request (it contains `vm-config/`, `m4-*` screenshots and `m4-vm-measurements.md`; open it **first**, before Member 5's), your video clip, and your hours.

**Evidence that the hand-off is complete:** Member 5 connects from inside a Pod using only the details in `connection-details.md`; `m4-04` shows that connection arriving on the VM.

## 13. Definition of Done

- [ ] The Stage 1 VM is running with MySQL; versions recorded
- [ ] VM IP and network mode verified by a real test, written in `connection-details.md` (no password)
- [ ] MySQL listens on the VM address; the DB user may connect from the Kubernetes side; firewall checked
- [ ] Password shared privately with Member 5
- [ ] Member 5's Pod-to-VM test succeeded and you captured the client address on the VM (`m4-04`)
- [ ] Tables and administrator verified in MySQL after Member 5's migration (`m4-05`)
- [ ] Rows written through Kubernetes verified (`m4-06`) and still present after Pod deletion (`m4-07`)
- [ ] `m4-vm-measurements.md` filled with real values; measures 4-6 `Not applicable` with reason
- [ ] `VM_SIDE_NOTES.md` written (incl. AI-use, open-source, hours, fallback VM-side paragraph)
- [ ] Video clip given to the coordinator
- [ ] Member 5's finished README reviewed (approved or changes requested)
- [ ] Pull Request opened from `feature/stage-4-hybrid-vm` to `main`; hours sent

## 14. Risks and things you must NOT modify

- The VM address changes after a reboot or a network-mode change - recheck before the demonstration.
- NAT-only networking: the cluster cannot reach the VM by IP.
- MySQL still listens only on `127.0.0.1`, or the user exists only for `localhost`.
- Firewall blocks port 3306.
- The password appears in a screenshot, a file or a message in a public place.
- Editing Member 5's README or manifests instead of reviewing them.
- Waiting until Week 12: the PDF asks for the reachability check in Week 11.

**Do not modify:** application source, `stage-4-hybrid/kubernetes/`, `stage-4-hybrid/README.md`, `m5-*` files, other stage folders, root deployment files, `docs/`, `application/`.

## 15. PDF requirements covered by this file

| PDF requirement | Where it is covered here | Status |
|---|---|---|
| Stage 4: database runs on the Stage 1 VM | Steps 1-3 | `Pending Execution` |
| VM IP and reachability from the cluster (Week 11 check) | Steps 1, 5, 6 | `Pending Execution` |
| Schema/admin present on the VM database | Step 7 | `Pending Execution` |
| Data written via Kubernetes is in MySQL; data remains after Pod deletion | Steps 7-8 | `Pending Execution` |
| Stage 4 README (Member 5 writes; you supply and review) | Readme section, Step 11 | `Pending Execution` |
| Stage 4 fallback - VM-side contribution | Step 11 | `Pending Decision` |
| Week 11 alternative (cluster inside the VM) - TA approval | Role section | `Pending Decision` |
| Table 7 measures, VM side | Measurements | `Pending Execution` |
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
