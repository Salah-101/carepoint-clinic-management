# Stage 4 Hybrid - Kubernetes / application side and combined Hybrid values - Measurements

> **Status:** `Pending Execution`. Every value below is still to be collected. Enter **real measured values only**.
> If a measure does not apply, write `Not applicable` and the reason. Never invent or estimate a value.
> Owner: Member 5. Definitions are the same in every stage (see your member file, section 8, and `docs/team/TEAM_WORK_PLAN.md`). Run each measure **three times** and calculate the average yourself.
> Purpose: these values feed the team's comparison table (PDF Table 7) in `measurements/final-comparison.md`, which is created later after all stages are measured.

## Environment

| Item | Value |
|---|---|
| Host computer (CPU / RAM / OS) | `Pending Execution` |
| Resources given to the guest (VM RAM/CPU/disk, Docker Desktop limits, minikube CPU/memory) | `Pending Execution` |
| Operating system and version | `Pending Execution` |
| Relevant software versions | `Pending Execution` |
| Date and who measured | `Pending Execution` |
| What "the service" includes in these measurements | `Pending Execution` |

## Summary for the comparison table (copy the averages here when all runs are done)

| Measure | Average | Units |
|---|---|---|
| 1. Time to start the service | `Pending Execution` | seconds |
| 2. Disk space used | `Pending Execution` | MB / GB |
| 3. Memory used when idle | `Pending Execution` | MB |
| 4. Behaviour when the application is stopped | `Pending Execution` | observation + seconds |
| 5. Effort to run four copies of the application | `Pending Execution` | steps, minutes, MB |
| 6. Effort to release a new version (supplementary, PDF Section 1) | `Pending Execution` | steps, minutes, seconds |

## Measurements

### 1. Time to start the service

*Definition:* Seconds from issuing the start command(s), from a stopped state, until the first HTTP 200 from `/auth/login`. State whether the database was already running.

*Suggested method for this stage:* (a) VM+MySQL ready (from `m4-vm-measurements.md`), (b) Pods Ready to first answer, (c) end-to-end from stopped; cluster start separate.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `Pending Execution` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average (calculated from the real runs) | `Pending Execution` |
| Units | seconds |
| Notes and observations | `Pending Execution` |
| Screenshot / evidence reference | `Pending Execution` (for example `screenshots/NN-name.png`) |

### 2. Disk space used

*Definition:* Disk consumed because of this deployment; platform layer and application layer reported separately; say what is counted.

*Suggested method for this stage:* Application image + cluster disk, plus VM disk (Member 4); per component and sum.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `Pending Execution` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average (calculated from the real runs) | `Pending Execution` |
| Units | MB / GB |
| Notes and observations | `Pending Execution` |
| Screenshot / evidence reference | `Pending Execution` (for example `screenshots/NN-name.png`) |

### 3. Memory used when idle

*Definition:* After at least 2 minutes with no requests; each component and the sum; say what is included.

*Suggested method for this stage:* `kubectl top pods` after 2 min idle + VM idle memory (Member 4); per component and sum.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `Pending Execution` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average (calculated from the real runs) | `Pending Execution` |
| Units | MB |
| Notes and observations | `Pending Execution` |
| Screenshot / evidence reference | `Pending Execution` (for example `screenshots/NN-name.png`) |

### 4. Behaviour when the application is stopped

*Definition:* Stop only the application. Record: automatic restart? seconds until `/auth/login` answers again? manual steps?

*Suggested method for this stage:* `kubectl delete pod -l app=carepoint-hybrid`; scale to 0 and back; the database stays up on the VM.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `Pending Execution` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average (calculated from the real runs) | `Pending Execution` |
| Units | observation + seconds |
| Notes and observations | `Pending Execution` |
| Screenshot / evidence reference | `Pending Execution` (for example `screenshots/NN-name.png`) |

### 5. Effort to run four copies of the application

*Definition:* Four instances of the application component (not the database) serving requests: steps/commands, files edited, time, extra memory.

*Suggested method for this stage:* `kubectl scale deployment carepoint-hybrid --replicas=4`; one database serves all copies.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `Pending Execution` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average (calculated from the real runs) | `Pending Execution` |
| Units | steps, minutes, MB |
| Notes and observations | `Pending Execution` |
| Screenshot / evidence reference | `Pending Execution` (for example `screenshots/NN-name.png`) |

### 6. Effort to release a new version (supplementary, PDF Section 1)

*Definition:* Harmless change in a scratch copy, never committed: steps, time, downtime. Revert it afterwards.

*Suggested method for this stage:* Scratch change -> build `v2` -> `minikube image load` -> `kubectl set image deployment/carepoint-hybrid carepoint=clinic-app:v2` -> `kubectl rollout status`.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `Pending Execution` |
| Run 1 | `Pending Execution` |
| Run 2 | `Pending Execution` |
| Run 3 | `Pending Execution` |
| Average (calculated from the real runs) | `Pending Execution` |
| Units | steps, minutes, seconds |
| Notes and observations | `Pending Execution` |
| Screenshot / evidence reference | `Pending Execution` (for example `screenshots/NN-name.png`) |

