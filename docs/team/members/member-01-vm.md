# Member 1 - VM Engineer (Stage 1)

> **Branch:** `feature/stage-1-vm`  |  **Main folder:** `stage-1-vm/`  |  **Course:** CET 322 "One Service, Four Ways"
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

You own **Stage 1 - Virtual machine** (PDF Table 4: *VM engineer*: "Stage 1, and the database virtual machine in Stage 4"; 2 of 20 marks).

PDF requirements for Stage 1:
- Create an **Ubuntu virtual machine on VirtualBox** (UTM may be used on Apple-silicon Macs).
- Install the service and serve it **through Nginx**, so that it **opens in the host browser**.
- Run the data store on the **same VM**, or on a **second VM** (as in Lab 2).
- **Write down the installation steps so that another person can repeat them.**

Full marks (PDF Table 8): the service opens in the host browser through Nginx, with repeatable installation steps.

Your VM matters again later: in Stage 4 **the database runs on the VM from Stage 1** (PDF). Member 4 will use your VM and its MySQL. Where your responsibility ends: when your Pull Request is merged and Member 4 has received the hand-off in Section 12. Member 4 owns everything that is done to the VM *for Stage 4* (remote database access, Stage 4 measurements).

## 2. Your branch and the files you own

**Branch:** `feature/stage-1-vm` (it already exists on GitHub; do not create other branches; never push stage work to `main`).

### Files you own

| File or folder | What goes there |
|---|---|
| `stage-1-vm/README.md` | **You create it** (no placeholder exists). Your complete install guide and results. |
| `stage-1-vm/config/` | Copies of the real configuration files you used (Nginx site file, service file, environment **template** with placeholders) |
| `stage-1-vm/screenshots/` | Your screenshots |
| `stage-1-vm/measurements/measurements-stage-1.md` | Measurement template (already created for you) - fill it in |

You must **not** edit: other `stage-*` folders, `app/`, `run.py`, `config.py`, `migrations/`, `tests/`, `requirements.txt`, `Dockerfile`, `compose.yaml`, `k8s/`, `.dockerignore`, `application/`, `docs/`, root `README.md`.

## 3. Prerequisites and dependencies

- You have done **Branch -> Update from main** (see the submission steps).
- Software on your computer: Oracle VirtualBox (or UTM on Apple silicon), an Ubuntu Server ISO, a web browser, GitHub Desktop, an editor.
- Hardware: if your computer cannot run a VM comfortably, tell the coordinator **in Week 9** so a laboratory machine can be requested (PDF Section 5.1). The coordinator contacts the teaching assistant.
- **Starts independently** (no other member needed). Runs in parallel with Member 2 (PDF Week 10).
- **Others depend on you:** Member 4 needs the VM and MySQL.
- Decide and write down at the start: is MySQL on the **same VM** as the application, or on a **second VM**? (PDF allows both.) The rest of this file assumes one VM; if you use two, repeat the MySQL steps on the second VM and put its IP in `DATABASE_URL`.

## 4. Step-by-step plan

All commands below are standard examples for Ubuntu Server. **Record the exact commands you actually ran** in your README (it is your record, not memory). Replace every `<...>` placeholder.

**A. Create the VM**
1. In VirtualBox: *New* -> Ubuntu (64-bit), give it RAM, CPUs and disk, attach the Ubuntu Server ISO, install Ubuntu Server (include the OpenSSH server if offered). Write down: VirtualBox version, Ubuntu version, RAM, CPU count, disk size.
2. Network (needed so the host browser can reach the VM **and** so Member 4 can reach MySQL later). Choose one and write down which and why:
   - *Bridged Adapter*: the VM gets an address on your network, reachable from the host.
   - *Host-only Adapter* (plus a NAT adapter for internet): the VM gets an address reachable from the host only.
   - *NAT with port forwarding* (for example host 8080 -> guest 80): works for the host browser but gives the VM **no address** that other machines can use. If you pick this, tell Member 4 and the coordinator because Stage 4 needs an IP address reachable from the Kubernetes environment. Which option works for Stage 4 is `Pending Execution` until Members 4 and 5 test it.
3. Find the VM address: `ip -4 addr show`

**B. Install packages (inside the VM)**
```bash
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip nginx mysql-server
```

**C. Create the database and a database user**
```bash
sudo mysql
```
```sql
CREATE DATABASE carepoint CHARACTER SET utf8mb4;
CREATE USER 'carepoint_user'@'localhost' IDENTIFIED BY '<DB_PASSWORD>';
GRANT ALL PRIVILEGES ON carepoint.* TO 'carepoint_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
Choose a strong password of your own. Never reuse a real password. Never write it in the repository.

**D. Get the application**
```bash
git clone <REPO_URL> carepoint-clinic-management
cd carepoint-clinic-management
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
(`<REPO_URL>` is the address shown on the GitHub repository page. Use the `main` branch.)

**E. Configure (on the VM only - this file is never committed)**
Create the file `.env` in the application folder with exactly these variables (use your own values):
```text
SECRET_KEY=<LONG_RANDOM_SECRET>
DATABASE_URL=mysql+pymysql://carepoint_user:<DB_PASSWORD>@localhost:3306/carepoint?charset=utf8mb4
SESSION_COOKIE_SECURE=false
```
`.env` is ignored by Git (`.gitignore`), but still never copy it into the repository folders.

**F. Create the tables and the first administrator**
```bash
flask --app run.py db upgrade
flask --app run.py db current
export ADMIN_EMAIL='<ADMIN_EMAIL>'
export ADMIN_PASSWORD='<AT_LEAST_12_CHARACTERS>'
python seed_admin.py
unset ADMIN_EMAIL ADMIN_PASSWORD
```
`seed_admin.py` prints "Administrator created." Do not store the two `ADMIN_*` values in `.env`.

**G. Run the application with gunicorn and test it inside the VM**
```bash
gunicorn --bind 127.0.0.1:8000 run:app
```
In a second terminal: `curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/auth/login` should print `200`.

**H. Make it start automatically (recommended - it feeds measures 1 and 4)**
Create `/etc/systemd/system/carepoint.service` (placeholders in angle brackets):
```ini
[Unit]
Description=CarePoint (gunicorn)
After=network.target mysql.service

[Service]
User=<VM_USER>
WorkingDirectory=/home/<VM_USER>/carepoint-clinic-management
ExecStart=/home/<VM_USER>/carepoint-clinic-management/venv/bin/gunicorn --bind 127.0.0.1:8000 run:app
Restart=always

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now carepoint
sudo systemctl status carepoint
```
(If you decide not to use `Restart=always`, say so, because it changes measure 4.)

**I. Nginx in front of the application**
Create `/etc/nginx/sites-available/carepoint`:
```nginx
server {
    listen 80;
    server_name _;
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
```bash
sudo ln -s /etc/nginx/sites-available/carepoint /etc/nginx/sites-enabled/carepoint
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```
Open `http://<VM_ADDRESS>/` (or the forwarded port) in the **host** browser.

**J. Functional test with synthetic data**
Register a synthetic patient, log in as the administrator, add a specialty and a doctor, then log in as the patient and book an appointment (a future date). Reboot the VM (`sudo reboot`) and confirm the data and the site come back.

**K. Measurements** - see Section 8. **L. Backup-video clip** - record about 30-45 seconds of the site opening in the host browser from your VM.

**M. Write your README, then submit** (see "How to submit").

## 5. Configuration files and where they go

| File | Location in the repository | Notes |
|---|---|---|
| Nginx site file you really used | `stage-1-vm/config/nginx-carepoint.conf` | Copy from the VM |
| systemd unit (if used) | `stage-1-vm/config/carepoint.service` | Placeholders for the user name |
| Environment **template** | `stage-1-vm/config/carepoint.env.example` | **Placeholders only**: `SECRET_KEY=<LONG_RANDOM_SECRET>`, `DATABASE_URL=mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<DB_HOST>:3306/<DB_NAME>?charset=utf8mb4`, `SESSION_COOKIE_SECURE=false` |
| Real `.env` | stays on the VM only | never committed |

## 6. Tests and checkpoint

**Professor's Week 10 checkpoint (PDF Table 10) - Checkpoint 1:** *the service opens in the host browser from the virtual machine.* The TA asks one member: **"What is the role of the hypervisor?"** (answer in your own words: the hypervisor is the software, here VirtualBox, that creates and runs the virtual machines and shares the host's CPU, memory and disk between them). Be ready to explain the whole system as well.

| # | Test | Pass condition | Status at start |
|---|---|---|---|
| 1 | VM operating system and resources | Ubuntu version and resources shown | Pending Execution |
| 2 | Services running | `mysql`, `nginx` and `carepoint` all `active (running)` | Pending Execution |
| 3 | Nginx address from the **host** browser | Landing/login page opens | Pending Execution |
| 4 | Login with the synthetic patient and the administrator | Dashboard opens (proves the database works) | Pending Execution |
| 5 | Data after application restart and VM reboot | Same data is still there | Pending Execution |
| 6 | Someone else follows your README on a clean VM (or you re-run it from scratch) | Works without extra help | Pending Execution |

## 7. Screenshots

Save in `stage-1-vm/screenshots/`:

| File name (example) | Must show |
|---|---|
| `01-vm-status.png` | VirtualBox with the VM and its settings (RAM, CPU, network mode) |
| `02-ubuntu-version.png` | Terminal in the VM showing the Ubuntu version |
| `03-services-running.png` | Status of MySQL, Nginx and the application service |
| `04-nginx-config.png` | Nginx configuration and the `nginx -t` result |
| `05-application-in-host-browser.png` | Host browser on CarePoint with the address bar visible |
| `06-functional-test.png` | A synthetic record created and shown |
| `07-persistence-test.png` | Data present after restart/reboot |
| `08-measurement-evidence-NN.png` | Raw output of each measurement command |

## Screenshot rules

- Screenshots must be **real**, taken by you from your own working implementation. Never reuse or invent one.
- Number them (`01-...png`, `02-...png`) with a descriptive name. Store them only in your stage's `screenshots/` folder (Stage 4 uses prefixes `m4-`, `m5-`, `joint-`).
- Show the whole window: the command you typed and its output; for the browser, include the address bar.
- Hide secrets. No passwords, tokens, `.env` contents, or connection strings with a password. Retake the shot if anything sensitive is visible.
- Use **synthetic data only** (invented names, e-mails and phone numbers). Do not type your real e-mail address or phone number into the application.
- In your README add a table: *file name -> what it proves*. A screenshot that is not explained is not evidence.

## 8. Measurements

Fill in `stage-1-vm/measurements/measurements-stage-1.md`. Stage 1 specifics:
- "The service" = the application (gunicorn + Nginx) **and** MySQL on the VM. Say if MySQL is on a second VM.
- Measure 1: start from a powered-off VM if the services start automatically at boot (time from pressing *Start* until `/auth/login` answers); otherwise from the start commands. Say which.
- Measure 2: size of the VM disk file on the host (platform layer) and `df -h` inside the VM (used space).
- Measure 3: `free -m` inside the VM (whole guest, used memory) and the memory of the gunicorn and MySQL processes (for example `ps -o rss,cmd -C gunicorn,mysqld`).
- Measure 4: `sudo systemctl stop carepoint`; record what happens, then how long until it answers after you start it (or automatically, if `Restart=always` brings it back after you kill the process with `sudo pkill -f gunicorn`).
- Measure 5: choose and document one method to get four application instances (for example four gunicorn processes on four ports behind one Nginx `upstream`, or four cloned VMs). Count the steps and files you edited.
- Measure 6: scratch change -> `git pull` (or copy the file) -> `sudo systemctl restart carepoint`; time and downtime.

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

Create `stage-1-vm/README.md` (no placeholder exists). Required sections:
1. Purpose
2. Environment (host, VirtualBox, Ubuntu version, VM resources, network mode and why)
3. Installation steps: numbered, with the **exact commands you ran**, so another person can repeat them (PDF)
4. How to start, stop and check the services
5. How the host reaches the VM
6. Tests and results (table above, with real results)
7. Screenshots: table *file -> what it proves*
8. Measurements summary (link to `stage-1-vm/measurements/measurements-stage-1.md`)
9. Troubleshooting (problems you really had)
10. Known limitations
11. **AI use declaration** and **Open-source software and images used** (see below)
12. Status (use only the five status words)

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

- `Stage 1: add VM installation steps and Nginx configuration`
- `Stage 1: add services and browser-access screenshots`
- `Stage 1: add measurements (3 runs)`
- `Stage 1: fix README steps after repeat test`

## How to submit your work (GitHub Desktop, step by step)

**Branch vs folder.** A *branch* is your own line of work inside the repository. A *folder* is only a directory of files. Creating a branch does not create a folder, and `Pull` / `Update from main` does not turn a branch into a folder: it copies new commits from `main` into the branch you are on. Your branch `feature/stage-1-vm` already exists on GitHub and is currently **behind `main`**, so you must update it first.

1. Open **GitHub Desktop**. Check that **Current Repository** is the CarePoint repository.
2. Click **Current Branch** and choose `feature/stage-1-vm`.
3. Click **Fetch origin**.
4. Menu **Branch -> Update from main**. This brings in the folders, the `.dockerignore`, and the documents the coordinator added to `main`. If GitHub Desktop reports conflicts, stop and message the coordinator.
5. Confirm the **Current Branch** label still shows `feature/stage-1-vm`.
6. Work only in the files you own (see "Files you own"). Do not edit anything else.
7. In the **Changes** tab review **every** file before committing. Never commit: `.env`, `.env.*`, passwords, tokens, keys, `venv/`, `__pycache__/`, VM disk files (`.vdi`, `.iso`), database dumps, or any file outside your folder. Screenshots must not show passwords.
8. Write a clear message in **Summary** (examples are listed below) and press **Commit to feature/stage-1-vm**.
9. Press **Push origin**.
10. Press **Create Pull Request** (or on github.com: *Pull requests -> New pull request*). Set **base = `main`**, **compare = `feature/stage-1-vm`**.
11. Title: `Stage 1: VM with Nginx, MySQL, install steps, evidence and measurements`. In the description write: what you implemented; what you tested and the **real** result; which screenshots and measurement files are included; what is still `Pending Execution`; your hours for the week; and any change you needed outside your folder (there should be none).
12. Do **not** merge it yourself. The coordinator reviews and merges. If changes are requested, commit and push again on the same branch; the Pull Request updates automatically.
13. Never push your stage work directly to `main`.

## 12. Hand-off

**To Member 4** (send it when your VM works; update it if anything changes):
1. Where the Stage 1 README is and how to start the VM.
2. The VirtualBox network mode and the VM address you found.
3. Whether MySQL is on this VM, the database name (`carepoint`) and the database user name. The password is shared **privately** (message, never Git).
4. Confirmation that the schema was created (`flask --app run.py db current` output) and that an administrator exists.

**To the coordinator:** your Pull Request, ready **before the Week 10 checkpoint**, plus your video clip and your hours.

**Evidence that the hand-off is complete:** your README shows MySQL running and the application working against it; Member 4 confirms that they can start the VM.

## 13. Definition of Done

- [ ] VM created on VirtualBox/UTM with Ubuntu; specs recorded
- [ ] MySQL running (same or second VM); schema created; administrator created
- [ ] Application opens in the **host** browser through Nginx
- [ ] Installation steps written with exact commands; a second person (or you from scratch) could repeat them
- [ ] Tests 1-6 done with real output
- [ ] Screenshots saved, explained, with no secrets
- [ ] `measurements-stage-1.md` filled with real values or `Not applicable` + reason
- [ ] README complete including the AI-use and open-source sections
- [ ] Backup-video clip recorded and given to the coordinator
- [ ] Pull Request opened from `feature/stage-1-vm` to `main`; Member 4 informed; hours sent

## 14. Risks and things you must NOT modify

- The host browser cannot reach the VM (wrong network mode). Pure NAT without port forwarding is not reachable.
- Pages fail because migrations were not run.
- You are logged out all the time: `SESSION_COOKIE_SECURE` must be `false` on plain HTTP.
- Password in a screenshot, in the README or in a commit.
- Committing VM files (`.vdi`, `.iso`) or the real `.env`.
- Changing the application or the root deployment files.

**Do not modify:** application source, `Dockerfile`, `compose.yaml`, `k8s/`, `.dockerignore`, other stage folders, `docs/`, `application/`, root `README.md`.

## 15. PDF requirements covered by this file

| PDF requirement | Where it is covered here | Status |
|---|---|---|
| Stage 1: Ubuntu VM on VirtualBox | Steps A, tests 1 | `Pending Execution` |
| Stage 1: Nginx, opens in the host browser | Step I, test 3 | `Pending Execution` |
| Stage 1: data store on the same or a second VM | Prerequisites, Step C | `Pending Execution` |
| Stage 1: repeatable installation steps | README section 3, test 6 | `Pending Execution` |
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
