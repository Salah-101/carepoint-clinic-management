# CarePoint Cloud Computing Project - Team Work Plan

**Course:** CET 322 Introduction to Cloud Computing - Course Project "One Service, Four Ways" (`CET322_Course_Project.pdf` is the final authority; if this plan and the PDF ever disagree, follow the PDF and tell the coordinator).
**Application:** CarePoint Clinic Management (the actual source code is in `app/`; read `application/APPLICATION_GUIDE.md` and `application/ARCHITECTURE.md` to understand it).
**This file is the overall picture.** Each member's detailed execution guide is in `docs/team/members/`. Nothing here claims that any stage is done: every implementation task starts as `Pending Execution`.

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

## 1. Objective

We deploy **one** application, CarePoint, **four ways**, then compare the four deployments with **our own measurements** (the PDF says this analysis, supported by evidence, is the principal academic outcome). We are **not** building four applications and we do **not** add features (the PDF: additional application features carry no marks).

| Stage | Model | Core requirement (PDF Section 3) | Owner |
|---|---|---|---|
| 1 | Virtual machine | Ubuntu VM on VirtualBox; service served through **Nginx**, opens in the host browser; data store on the same VM or a second VM; repeatable written installation steps | Member 1 |
| 2 | Containers | Dockerfile + image; application and data store as **two containers on one Docker network**; data in a **volume** that survives a restart | Member 2 |
| 3 | Kubernetes | minikube; **Deployment with two replicas** + **Service**; **self-healing** (delete a Pod); **scaling 2 to 4 with one command**; YAML in the repository | Member 3 |
| 4 | Hybrid | **database on the Stage 1 VM**; application uses the **Stage 2 image**; Deployment on the **Stage 3 cluster**, connecting by the **VM's IP address**; **one diagram** + explanation of placement; **data survives Pod deletion** | Member 4 (VM side), Member 5 (Kubernetes side + integration) |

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

## 2. Team, branches and folders

There are six people: the **coordinator** (PDF Table 4 *Team lead*: plan, weekly meetings, repository, **contact with the teaching assistant**; also owner of the application baseline) and **Members 1-5**. The PDF asks for 5-8 members; every member must be able to explain the **whole** system (PDF Section 6; Table 8: a member who cannot explain the project does not receive the full team mark).

**Branch vs folder.** A *branch* is an independent line of work inside the repository. A *folder* is only a directory. Creating a branch does not create a folder with the same name. You work on **your branch** and edit files **only in your folder**. `Pull` or `Update from main` does not turn a branch into a folder; it copies new commits from `main` into the branch you are on. Git does not track empty folders, so the existing `.gitkeep` files stay.

| Branch | Owner | Folder | Merged into `main` by |
|---|---|---|---|
| `main` | Coordinator | whole repository | Coordinator only |
| `feature/stage-1-vm` | Member 1 | `stage-1-vm/` | Coordinator, after review |
| `feature/stage-2-docker` | Member 2 | `stage-2-docker/` | Coordinator, after review |
| `feature/stage-3-kubernetes` | Member 3 | `stage-3-kubernetes/` | Coordinator, after review |
| `feature/stage-4-hybrid-vm` | Member 4 | `stage-4-hybrid/vm-config/` + `m4-*` evidence | Coordinator, after review |
| `feature/stage-4-hybrid-integration` | Member 5 | `stage-4-hybrid/kubernetes/`, `stage-4-hybrid/README.md`, `m5-*` evidence | Coordinator, after review |

All five feature branches currently sit at the starting commit and are **behind `main`**. Each member must run **Branch -> Update from main** before starting, and again after the coordinator merges new documents. Do not create other branches.

| Folder or file | Owner | Others |
|---|---|---|
| `app/`, `migrations/`, `tests/`, `run.py`, `config.py`, `seed_admin.py`, `requirements.txt` | Coordinator (application baseline) | **Never modify** |
| `Dockerfile`, `compose.yaml`, `k8s/` | Coordinator | **Do not modify.** Copy `k8s/*.yaml` into your stage folder and edit the copy |
| `.dockerignore` | Coordinator | Read only (see Section 9) |
| `application/APPLICATION_GUIDE.md`, `application/ARCHITECTURE.md` | Protected | **Must not be edited by anyone** |
| `docs/team/` | Coordinator | Read only (members read their own file) |
| `stage-1-vm/` | Member 1 | read only |
| `stage-2-docker/` | Member 2 | read only |
| `stage-3-kubernetes/` | Member 3 | read only |
| `stage-4-hybrid/vm-config/`, `m4-*` files | Member 4 | read only |
| `stage-4-hybrid/kubernetes/`, `stage-4-hybrid/README.md`, `m5-*` files | Member 5 | Member 4 reviews the README on the Pull Request |
| root `README.md`, `measurements/final-comparison.md`, `docs/report/` contents | Coordinator, **later** | not created yet |

## 3. Execution sequence and dependencies

Only week numbers from the PDF are used (the PDF gives no dates).

| PDF week | Target | Checkpoint (live with the TA, about 5 minutes) |
|---|---|---|
| 9 | Form the team, track, roles; proposal (D1); create the repository; **tell the TA if a laboratory machine is needed** | Proposal approved |
| 10 | **Stage 1 (Member 1)** and **Stage 2 (Member 2)** in parallel | Checkpoint 1: service running on the VM and in containers; data survives a restart |
| 11 | **Stage 3 (Member 3)**; confirm the cluster can reach the VM; **agree the Stage 4 choice with the TA** | Checkpoint 2: two replicas Running; a deleted Pod is replaced |
| 12 | **Stage 4 (Members 4 and 5)**; complete the measurements | Checkpoint 3: hybrid service running; data remains after the Pods are deleted |
| 13 | Report, README, backup video, contribution statement; demonstrations begin | Deliverables submitted |
| 14 | Remaining demonstrations | - |

```mermaid
flowchart TD
    C0["Coordinator: merge docs, .dockerignore, templates to main<br/>members run 'Update from main'"]
    M1["Member 1 - Stage 1: VM + Nginx + MySQL"]
    M2["Member 2 - Stage 2: image, 2 containers, network, volume"]
    M3["Member 3 - Stage 3: minikube, 2 replicas, Service,<br/>self-healing, scale 2 to 4"]
    M4["Member 4 - Stage 4 VM side:<br/>MySQL reachable by IP, connection details, VM evidence"]
    M5["Member 5 - Stage 4 Kubernetes side:<br/>Hybrid Deployment, Pod-to-VM test, migration,<br/>persistence test, combined measurements, Hybrid README"]
    PR["Pull Requests -> coordinator review -> merge to main"]
    FIN["Coordinator: final-comparison.md, report, root README, video, demo"]
    C0 --> M1
    C0 --> M2
    M2 -- "image clinic-app:v1 + env variable list" --> M3
    M2 -- "image" --> M5
    M1 -- "VM + MySQL + network mode" --> M4
    M3 -- "cluster + manifests + driver" --> M5
    M4 -- "VM IP, port, DB name, user, grants, password (private)" --> M5
    M5 -- "driver/network details, Pod test result, test times" --> M4
    M4 -- "reviews the Hybrid README" --> M5
    M1 --> PR
    M2 --> PR
    M3 --> PR
    M4 --> PR
    M5 --> PR
    PR --> FIN
```

| Work | Starts independently? | Depends on | Delivered to | Evidence the hand-off is complete |
|---|---|---|---|---|
| Coordinator preparation | Yes | - | All members | Members see their folders, files and `.dockerignore` after "Update from main" |
| Stage 1 (M1) | **Yes** | preparation | M4 | README shows MySQL running and the app working; M4 can start the VM |
| Stage 2 (M2) | **Yes** | preparation (`.dockerignore` on `main`) | M3, M5 | Image `clinic-app:v1` runs with only environment variables; env list in the README |
| Stage 3 (M3) | Cluster setup yes; app testing needs M2 | M2 image, env list; DB decision for Stage 3 | M5 | Two Pods Running behind a Service; M5 can apply the manifests |
| Stage 4 VM side (M4) | Plan yes; testing needs M1 | M1's VM; M3/M5 cluster for the Pod test | M5 | `connection-details.md`; Pod-to-VM test succeeds; `m4-04` shows it on the VM |
| Stage 4 Kubernetes side (M5) | Drafting yes; connection needs M4 | M2 image, M3 cluster and manifests, M4 details | Coordinator | Write through Kubernetes visible on the VM; data intact after Pod deletion |

### Stage 4 ownership (Members 4 and 5) - no task is left as "coordinate"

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

**Pull Request order for Stage 4:** Member 4 opens their Pull Request first (it contains only `vm-config/`, `m4-*` files and `m4-vm-measurements.md`). Member 5 opens theirs afterwards (`kubernetes/`, `README.md`, `m5-*` files, `m5-k8s-measurements.md`). Because each file belongs to exactly one member, the two Pull Requests do not conflict. Member 4 reviews Member 5's README on the Pull Request; the coordinator merges only after that review.

## 4. Coordinator duties (PDF Table 4 *Team lead*)

| Duty | Detail | Status |
|---|---|---|
| Week 9: hardware / laboratory machine | The PDF says teams without a suitable machine must tell the TA in Week 9, and that teams should **first ask for a laboratory machine** before using the Kubernetes fallback. The coordinator asks every member whether their computer can run VirtualBox and minikube, and contacts the TA. | `Pending Execution` |
| Week 9: D1 proposal (one page) | Team, roles, track (Track C Healthcare: clinic appointments; **synthetic data only**), problem and users, the two components (web application + MySQL), simple architecture sketch | `Pending Execution` |
| Week 11: Stage 4 choice | Primary design = Kubernetes application + database on the VM reached by IP. **Accepted alternative** (PDF): run the Kubernetes cluster and its containers inside the VM; it must be **agreed with the teaching assistant in Week 11**. | `Pending Decision` - TA approval has **not** been obtained; do not claim it until it is |
| Week 11: cluster-to-VM check | The PDF tells the TA to confirm in Week 11 that the cluster can reach the VM. Members 4 and 5 run the technical test (Pod-to-VM); the coordinator informs the TA of the result | `Pending Execution` |
| Hours | Collect hours weekly and record them in `docs/team/HOURS_LOG.md`; report a team above 6 hours per member per week to the TA | `Pending Execution` |
| Reviews | Review and merge Pull Requests (Section 8) | `Pending Execution` |
| Kubernetes fallback | If no cluster can run after asking for a laboratory machine: Member 3 prepares the Stage 3 YAML + design explanation, Member 5 the Stage 4 YAML + design explanation (Member 4 contributes the VM-side paragraph). Up to 2 of 4 marks (Stage 3) and 1.5 of 3 (Stage 4). | `Pending Decision` (only if triggered) |

## 5. Assignment of the PDF deliverables

Source: PDF Table 4 (roles), Table 5 (deliverables), Section 7.1 (demonstration), Section 6 note. In a team of five the PDF says integration, measurement and documentation duties are "shared, with the team lead coordinating Stage 4". Our team has six people, so the PDF's *Integration and measurement lead* role exists (6 or more) while the *Documentation and demonstration lead* role is only required for 7 or more. Where a person cannot be named with confidence the status is `Pending Decision`, but the required work is still listed.

| Item | What the PDF requires | Assigned to | Status |
|---|---|---|---|
| D1 proposal | one page (see Section 4) | Coordinator | `Pending Execution` |
| D2 checkpoints | three live checks (Weeks 10, 11, 12) | Stage owners: M1 and M2 (Week 10), M3 (Week 11), M4 and M5 (Week 12) | `Pending Execution` |
| D3 repository + README | source, VM steps, Dockerfile, YAML, a README that explains how to run the system | Stage READMEs: each stage owner (Hybrid: Member 5). **Root README.md: Coordinator, written last**, after all stages are done | `Pending Execution` |
| Combined Hybrid measurements | Hybrid column of Table 7 | **Member 5** (Member 4 supplies the VM-side values) | `Pending Execution` |
| Comparison table `measurements/final-comparison.md` (Table 7 + discussion) | "Stage 4 and the comparison table" belong to the *Integration and measurement lead* | Role holder not identifiable with confidence | `Pending Decision` (created only after all measurements exist) |
| D4 technical report (max 8 pages) | Problem and users; architecture + diagram; Stages 1-4 with a screenshot each; comparison; problems; contributions, references and **AI-use statement** | Each member supplies text, screenshots and declarations from their stage README. Who writes and assembles the report: *Documentation and demonstration lead* | `Pending Decision` (`docs/report/` is filled later) |
| D5 final demonstration (10 min + 5 min questions) | Problem 1 min; architecture 2; live system 4 (hybrid + scaling 2 to 4); self-healing test 1 (**the TA chooses the Pod**); results 2. **Every member presents a segment or answers a question** | Every member prepares to explain their stage and the whole system. Hybrid live system, scaling and self-healing: Members 4 and 5. Who presents which segment | `Pending Decision` (segment allocation) |
| D6 backup video (about 3 minutes, the service under each of the four models) | Stages 1 and 2 are evidenced by the checkpoints and the video | Each stage owner records a 30-45 second clip of their stage (M1, M2, M3, and M5 for Hybrid with M4's VM shots). Who assembles the final video: *Documentation and demonstration lead* | clips: `Pending Execution`; assembly owner: `Pending Decision` |
| D7 contribution statement (Week 13) | Table of individual contributions + short **confidential** peer evaluation from each member | Each member sends contributions and a private peer evaluation to the coordinator; the coordinator compiles the table. `CONTRIBUTIONS.md` is **not** created yet | `Pending Execution` |
| AI-use declaration and open-source acknowledgement (PDF Section 9) | Declared in the report; every member must be able to explain the work | Each member writes both in their stage README (Hybrid: Member 5 collects Member 4's text from `VM_SIDE_NOTES.md`) | `Pending Execution` |
| Synthetic data, no real passwords or keys (PDF Sections 4, 9) | | Everyone (rules in each member file) | `Needs Correction` for the existing screenshots (see Section 11) |

## 6. GitHub workflow (details in every member file)

1. GitHub Desktop -> correct repository -> **Current Branch** = your branch -> **Fetch origin** -> **Branch -> Update from main**.
2. Check the branch name again; edit only files you own; review every file in **Changes** (no `.env`, no secrets, no `venv/`, no big binaries).
3. Commit with a meaningful message -> **Push origin** -> **Create Pull Request** (**base `main`**, compare = your branch).
4. Describe what you implemented and tested (real results), the screenshots and measurement files, what is still `Pending Execution`, and your hours.
5. Wait for the coordinator. Never push stage work directly to `main`. Never merge your own Pull Request.
6. If your Pull Request shows conflicts: **Branch -> Update from main**, keep both sides' correct content, commit, push. The coordinator does not merge conflicting or incomplete work.

## 7. Screenshot and measurement rules

**Screenshots:** real only; numbered names in your stage's `screenshots/` folder (`m4-`/`m5-` prefixes in Stage 4); show the whole window and the address bar; no secrets; synthetic data only; every screenshot explained ("what it proves") in the README. Never overwrite or delete existing screenshots (`application/screanshots/` keeps its nine images).

**Measurements (PDF Table 7 + release effort):**

| # | Measure | Common definition |
|---|---|---|
| 1 | Time to start the service | Seconds from the start command, from a stopped state, to the first HTTP 200 from `/auth/login` (state if the DB was already running) |
| 2 | Disk space used | Disk consumed by this deployment; platform and application layers separately; say what is counted |
| 3 | Memory used when idle | After 2 minutes without requests; each component and the sum |
| 4 | Behaviour when the application is stopped | Stop only the application: automatic restart? seconds until it answers? manual steps? |
| 5 | Effort to run four copies of the application | Four instances of the application component serving requests: steps, files, time, extra memory |
| 6 | Effort to release a new version (supplementary; PDF Section 1, not in Table 7) | Harmless scratch change, **never committed**; steps, time, downtime |

Three runs per measure, averages calculated from real values, host and guest hardware recorded, exact commands recorded. Uncollected values stay `Pending Execution`; `Not applicable` needs a reason. Templates already exist: `stage-1-vm/measurements/measurements-stage-1.md`, `stage-2-docker/measurements/measurements-stage-2.md`, `stage-3-kubernetes/measurements/measurements-stage-3.md`, `stage-4-hybrid/measurements/m4-vm-measurements.md`, `stage-4-hybrid/measurements/m5-k8s-measurements.md`. They are non-empty because they enforce one format; their purpose is to feed `measurements/final-comparison.md`, which is created later.

## 8. Pull Request and review rules (coordinator)

- [ ] Correct branch into `main`; only the author's files changed; no `.env`, `venv/`, secrets, video files, VM disk files
- [ ] README (or notes) contain real results or the five status words only; every screenshot is explained
- [ ] Measurement file follows the template; no invented value
- [ ] The README has the AI-use declaration and the open-source list
- [ ] Application code, `Dockerfile`, `compose.yaml`, `k8s/` and the two protected `application/*.md` files are unchanged
- [ ] No conflicts; not a half-finished Pull Request
- [ ] Stage 4: Member 4 has reviewed Member 5's README

Merge order suggestion: Stage 1 and 2, then Stage 3, then Member 4, then Member 5.

## 9. Docker security and `.dockerignore`

The existing `Dockerfile` uses `COPY . .`, which copies everything in the build folder into the image. A `.env` file or `venv/` in that folder would be baked into the image, where anyone with the image can read it; `venv/` would also inflate the image size and the disk measurement. The repository had **no** `.dockerignore` (checked: not in `HEAD`, never in the history), so the coordinator adds a minimal root `.dockerignore` (included in this package) that excludes `.git`, `.env`, `.env.*`, `venv/`, `.venv/`, `__pycache__`, `.pytest_cache`, and the documentation/stage folders. The `Dockerfile` is **not** changed. The `.dockerignore` must be on `main` **before** Member 2 builds the image. Member 2's file contains the full warning and a check that proves the image is clean. Real credentials never go into a Dockerfile, an `ENV`/`ARG` line or an image.

## 10. Requirements coverage matrix (PDF -> responsible member -> evidence)

| PDF requirement | Responsible | Required action | Evidence / deliverable | Status |
|---|---|---|---|---|
| Stage 1: Ubuntu VM on VirtualBox | M1 | Create VM, record specs | `stage-1-vm/` screenshots, README | `Pending Execution` |
| Stage 1: install the service, serve through Nginx, opens in host browser | M1 | Nginx + gunicorn, test from host | Nginx config, browser screenshot | `Pending Execution` |
| Stage 1: data store on the same or a second VM | M1 | Choose and document | README | `Pending Execution` |
| Stage 1: repeatable written installation steps | M1 | Exact commands in README; second person re-runs | `stage-1-vm/README.md` | `Pending Execution` |
| Stage 2: Dockerfile and image | M2 | Build and test the existing Dockerfile | image list screenshot, README | `Pending Execution` |
| Stage 2: two containers, same Docker network | M2 | App + MySQL containers | network screenshot | `Pending Execution` |
| Stage 2: data in a volume that survives a restart | M2 | Volume + restart/recreate tests | persistence screenshot | `Pending Execution` |
| Docker security (`.env`, `venv/`, secrets not in the image) | Coordinator (`.dockerignore`), M2 (check) | Add `.dockerignore`; prove the image is clean | `.dockerignore`, `02`/`03` screenshots | `Pending Execution` |
| Stage 3: minikube cluster | M3 | `minikube start` | status screenshot | `Pending Execution` |
| Stage 3: Deployment with 2 replicas + Service | M3 | Apply YAML | Deployment/Pods/Service screenshots | `Pending Execution` |
| Stage 3: self-healing (delete a Pod) | M3 | Delete, observe | before/after screenshots | `Pending Execution` |
| Stage 3: scaling 2 to 4 with one command | M3 | `kubectl scale` | command + four Pods screenshots | `Pending Execution` |
| Stage 3: YAML kept in the repository | M3 | Save in `manifests/` | files | `Pending Execution` |
| Stage 3 database location | Coordinator decides (default: MySQL Deployment + Service in the cluster, in Member 3's file) | confirm or change | decision | `Pending Decision` |
| Kubernetes fallback (ask for a lab machine; else YAML + explanation; half marks) | M3 (Stage 3), M5 with M4 (Stage 4); coordinator asks the TA | Prepare only if triggered | YAML + README section | `Pending Decision` |
| Stage 4: database on the Stage 1 VM | M4 | MySQL reachable by IP | `vm-config/`, `m4-*` | `Pending Execution` |
| Stage 4: application uses the Stage 2 image | M5 | `clinic-app:v1` | `kubernetes/deployment.yaml` | `Pending Execution` |
| Stage 4: Deployment on the Stage 3 cluster connecting by the VM IP | M5 (IP and access from M4) | Secret with `DATABASE_URL`, deploy | manifests, `m5-*` | `Pending Execution` |
| Stage 4: Pod-to-VM connectivity | **M5** runs; M4 supplies target and verifies on the VM | exec test from a Pod | `m5-04`, `m4-04` | `Pending Execution` |
| Stage 4: schema migration | **M5** runs; M4 verifies tables | `db upgrade` in a Pod | `m5-05`, `m4-05` | `Pending Execution` |
| Stage 4: one diagram + why each component is placed where it is | **M5** writes; M4 reviews | README section 2 | `stage-4-hybrid/README.md` | `Pending Execution` |
| Stage 4: data still present after Pod deletion | **M5** tests; M4 verifies in MySQL | compare data before/after | `m5-09`, `m4-06`, `m4-07` | `Pending Execution` |
| Stage 4 live demo: scaling 2 to 4; TA-chosen Pod deleted | M5 (with M4) | practise with any Pod | demo | `Pending Execution` |
| Stage 4 accepted alternative; TA agreement in Week 11 | Coordinator contacts the TA | document the answer | TA approval (not yet obtained) | `Pending Decision` |
| Week 9: hardware / laboratory machine | Coordinator | ask members; tell the TA | confirmation | `Pending Execution` |
| Table 7 measures for VM / Containers / Kubernetes | M1 / M2 / M3 | fill templates | measurement files | `Pending Execution` |
| Table 7 measures for Hybrid | **M5** (M4 supplies VM side) | fill templates | `m4-` and `m5-` files | `Pending Execution` |
| Release effort (PDF Section 1) | M1, M2, M3, M5 | scratch change, not committed | measurement files | `Pending Execution` |
| Comparison table `final-comparison.md` | role holder not identified | after all measurements | file created later | `Pending Decision` |
| D1 proposal | Coordinator | one page | document | `Pending Execution` |
| D2 checkpoints Weeks 10 / 11 / 12 | stage owners | live demos | TA sign-off | `Pending Execution` |
| D3 repository + README that explains how to run the system | stage owners; Coordinator for the root README | stage READMEs now, root README last | READMEs | `Pending Execution` |
| D4 technical report (max 8 pages) | writer not identified | `docs/report/` later | report | `Pending Decision` |
| D5 final demonstration, every member participates | all | prepare; segments | demo | `Pending Decision` (segments) |
| D6 backup video | stage owners (clips); assembly not identified | 30-45 s per stage | video | `Pending Execution` (clips) / `Pending Decision` (assembly) |
| D7 contribution table + confidential peer evaluations | each member; coordinator compiles | send privately | statement | `Pending Execution` |
| Workload: about 4 h per student per week; report above 6 h | Coordinator; every member reports hours | `docs/team/HOURS_LOG.md` | log | `Pending Execution` |
| AI-use declaration; open-source acknowledgement | every member | README sections | READMEs, report | `Pending Execution` |
| Synthetic data; no real passwords or keys in the repository | everyone | rules in member files; review PRs | clean repository | `Needs Correction` (existing screenshots, Section 11) |

## 11. Documentation notes and discrepancies (recorded for later; no protected file was edited)

| Note | Detail | Status |
|---|---|---|
| Protected guide: outdated screenshot statement | `application/APPLICATION_GUIDE.md` says no running-application screenshots exist, but nine real screenshots now exist in `application/screanshots/` (landing page, registration validation, admin "Add doctor" forms). The guide is protected and was **not** edited; update that statement only with the coordinator's approval. | `Pending Decision` |
| Folder spelling | The folder is `application/screanshots/` (spelling error) while the guides say `screenshots/`. It is **not** renamed; all documentation uses the real path. | `Needs Correction` (later, with approval) |
| Personal-looking data in screenshots | The nine screenshots show names, e-mail addresses and phone numbers. The PDF requires synthetic data only; the coordinator should confirm they are invented, and use clearly synthetic data from now on. | `Pending Decision` |
| `application/APPLICATION_GUIDE.pdf` | Kept as is. It is a PDF copy of the guide and may become outdated if the guide changes. | `Verified` (kept) |
| `docs/report/` | Exists (diagrams, presentation-video, technical-report); kept; contents added later. | `Verified` |
| `.github/` | **Does not exist** in the repository (never in the history), so there is no CI workflow. References were removed. | `Verified` |
| Existing `.gitkeep` files | Kept: Git does not track empty folders, so they keep the stage folders on GitHub until real files are added. | `Verified` |
| `.gitignore` | Already ignores `.env`, `.env.*`, `venv/`, `__pycache__/`; env files used in the stages (`.env.docker`, `.env.k8s`, `.env.hybrid`) are therefore never committed. | `Verified` |
| Root zero-byte files | `8000`, `kubectl`, `New Text Document.txt`, `flask --app run.py db init` are leftovers; not touched. | `Pending Decision` |

## 12. Unresolved decisions

| # | Decision | Owner | Status |
|---|---|---|---|
| 1 | Stage 3 database location (default plan documented in Member 3's file) | Coordinator | `Pending Decision` |
| 2 | Stage 4 alternative (cluster inside the VM) and the TA's approval | Coordinator + TA | `Pending Decision` |
| 3 | Kubernetes fallback needed? (only if no cluster can run after asking for a laboratory machine) | Coordinator + TA | `Pending Decision` |
| 4 | Who holds the *Integration and measurement lead* role (owner of `final-comparison.md`) | Coordinator | `Pending Decision` |
| 5 | Who writes and assembles the D4 report and the D6 video; who presents which D5 segment | Coordinator | `Pending Decision` |
| 6 | Update of the protected guide's screenshot statement; renaming `screanshots/` | Coordinator | `Pending Decision` |

## 13. Final integration checklist (coordinator)

- [ ] `.dockerignore` and the new documents are on `main`; all members ran "Update from main"
- [ ] Stage 1, 2, 3 merged with evidence
- [ ] Stage 4: Member 4's PR merged, then Member 5's PR (with Member 4's README review)
- [ ] One complete `stage-4-hybrid/README.md` with the diagram and the placement explanation
- [ ] All measurement files filled with real values (or `Not applicable` + reason); Hybrid column built by Member 5
- [ ] `measurements/final-comparison.md` created from those values (after the role holder is decided)
- [ ] No secrets, `.env`, `venv/` in the repository or its history; screenshots checked
- [ ] Application code, `Dockerfile`, `compose.yaml`, `k8s/` and the two protected guides unchanged
- [ ] Hours recorded; any team above 6 hours per member per week reported
- [ ] AI-use declarations and open-source lists collected for the report
- [ ] D1, D4, D5, D6, D7 delivered; root `README.md` written last
- [ ] Every member can explain the whole system
