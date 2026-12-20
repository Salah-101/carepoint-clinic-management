# Stage 3 - Kubernetes - Measurements

> **Status:** `Measured`. All values below are real values taken from the terminal during the measurement session.
> Where a value could not be measured, it says `Not measured` with the reason.
> Owner: Member 3. Definitions are the same in every stage (see your member file, section 8, and `docs/team/TEAM_WORK_PLAN.md`).
> Purpose: these values feed the team's comparison table (PDF Table 7) in `measurements/final-comparison.md`, which is created later after all stages are measured.

## Environment

| Item | Value |
|---|---|
| Host computer (CPU / RAM / OS) | Intel(R) Core(TM) i7-8850H @ 2.60GHz, 2 CPUs (`nproc` = 2), 7.7 GiB RAM, Ubuntu 26.04.1 LTS (host `cloud-server-01`) |
| Resources given to the guest (VM RAM/CPU/disk, Docker Desktop limits, minikube CPU/memory) | minikube (docker driver) container: memory limit 3221225472 bytes (3072 MiB), no CPU limit (`NanoCpus=0`, so it shares the 2 host CPUs). Note: `minikube start --memory=4096` was requested but minikube kept the existing cluster's 3072 MiB because memory cannot be changed on an existing cluster. Node filesystem `/var`: 50 GB |
| Operating system and version | Ubuntu 26.04.1 LTS |
| Relevant software versions | minikube v1.39.0, Kubernetes v1.37.0 (containerd 2.3.4), kubectl client v1.37.2, Docker 29.1.3, metrics-server v0.9.0, app image `clinic-app:v1` (python:3.12-slim + gunicorn), database image `mysql:8.0` |
| Date and who measured | 4-5 December 2026, Omar Ahmed Ramadan (Member 3) |
| What "the service" includes in these measurements | The CarePoint application Deployment (2 replicas by default), the MySQL Deployment (1 replica) with its PersistentVolumeClaim (1Gi), the NodePort Service `carepoint-service` (port 31984), and the two Secrets. The measured URL is `http://192.168.49.2:31984/auth/login` |

## Summary for the comparison table (copy the averages here when all runs are done)

| Measure | Average | Units |
|---|---|---|
| 1. Time to start the service | 3.80 (runs: 4.20, 3.61, 3.58) | seconds |
| 2. Disk space used | Platform layer (Kubernetes system images) 228 MB; application layer (`clinic-app:v1` + `mysql:8.0`) 298 MB; PVC requested 1 GiB | MB / GB |
| 3. Memory used when idle | 529 (application pods 163 + MySQL 366) | MiB (MB) |
| 4. Behaviour when the application is stopped | Restarts automatically, no manual steps; average 17.49 (runs: 24.31, 3.66, 24.49) | observation + seconds |
| 5. Effort to run four copies of the application | 1 step (1 command), 0 files edited, 1.23 seconds (0.02 minutes), about +142 MiB memory | steps, minutes, MB |
| 6. Effort to release a new version (supplementary, PDF Section 1) | 5 steps (run as one chained command), 13.51 seconds (0.23 minutes), 1 failed request seen in the monitored run | steps, minutes, seconds |

## Measurements

### 1. Time to start the service

*Definition:* Seconds from issuing the start command(s), from a stopped state, until the first HTTP 200 from `/auth/login`. State whether the database was already running.

*Suggested method for this stage:* From `minikube stop` / scaled-to-0 Deployment until `/auth/login` answers.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | Both Deployments scaled to 0 first (`kubectl scale deployment carepoint carepoint-mysql --replicas=0`). Then one command line: `start=$(date +%s.%N); kubectl scale deployment carepoint-mysql --replicas=1; kubectl scale deployment carepoint --replicas=2; until [ "$(curl -s -o /dev/null -w '%{http_code}' http://192.168.49.2:31984/auth/login)" = "200" ]; do sleep 1; done; end=$(date +%s.%N); awk -v s=$start -v e=$end 'BEGIN{print "seconds:", e-s}'` |
| Run 1 | 4.19907 s |
| Run 2 | 3.61046 s |
| Run 3 | 3.57806 s |
| Average (calculated from the real runs) | 3.79586 s (about 3.80 s) |
| Units | seconds |
| Notes and observations | The database was **not** running at the start: both the application and MySQL were scaled from 0 together. minikube itself was already running and the images (`clinic-app:v1`, `mysql:8.0`) were already loaded in the node, so no image pull was needed. The check only waits for HTTP 200 on the login page, so it shows when the application answers, not necessarily when MySQL has finished starting. |
| Screenshot / evidence reference | `screenshots/11-measurement-evidence-06.jpeg` (Run 1) |

### 2. Disk space used

*Definition:* Disk consumed because of this deployment; platform layer and application layer reported separately; say what is counted.

*Suggested method for this stage:* `minikube image ls` + `minikube ssh -- df -h`; layers separately.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `minikube ssh -- sudo crictl images` (image sizes inside the minikube node) and `minikube ssh -- df -h /var` (node filesystem) |
| Run 1 | Platform layer: 227.98 MB (kindnetd 39.7, storage-provisioner 9.06, coredns 23.8, etcd 22.3, kube-apiserver 31.2, kube-controller-manager 27.3, kube-proxy 30.2, kube-scheduler 20.8, pause 0.318, metrics-server 23.3). Application layer: 297.7 MB (`clinic-app:v1` 63.7 MB + `mysql:8.0` 234 MB). `/var`: 50 GB size, 19 GB used, 29 GB available (39%) |
| Run 2 | Same command repeated, identical output (same sizes, `/var` 19 GB used) |
| Run 3 | Not measured. Image sizes are static, so a third run would give the same result. Repeat the two commands once more if the course requires three runs. |
| Average (calculated from the real runs) | Platform layer 228 MB, application layer 298 MB (the runs were identical) |
| Units | MB / GB |
| Notes and observations | Counted: container images stored in the minikube node. Not counted: `docker.io/library/nginx:latest` (63.9 MB), which is an older image in the node and not part of this deployment. The metrics-server image (23.3 MB) was added for Measure 3 and is included in the platform total. The PVC `carepoint-mysql-data` requests 1Gi (provisioned size, not actual usage). The `df` value of 19 GB is the whole node filesystem and cannot be attributed to this deployment alone. The size of the minikube node base image itself was not measured. |
| Screenshot / evidence reference | `screenshots/11-measurement-evidence-05.png` |

### 3. Memory used when idle

*Definition:* After at least 2 minutes with no requests; each component and the sum; say what is included.

*Suggested method for this stage:* `minikube addons enable metrics-server`, then `kubectl top pods` after 2 min idle.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `minikube addons enable metrics-server`, then `kubectl top pods` (the pods had been running for more than 40 minutes without user requests) |
| Run 1 | carepoint pods 79 MiB + 84 MiB = 163 MiB; MySQL 366 MiB; total **529 MiB** (MySQL CPU 17m) |
| Run 2 | carepoint pods 79 MiB + 84 MiB = 163 MiB; MySQL 366 MiB; total **529 MiB** (MySQL CPU 12m) |
| Run 3 | carepoint pods 79 MiB + 84 MiB = 163 MiB; MySQL 366 MiB; total **529 MiB** (MySQL CPU 16m) |
| Average (calculated from the real runs) | 529 MiB (application 163 MiB, about 81.5 MiB per pod; MySQL 366 MiB) |
| Units | MB (values from `kubectl top` are in MiB; 529 MiB is about 555 MB) |
| Notes and observations | Included: the 2 application pods and the MySQL pod in the `default` namespace. Not included: Kubernetes system pods in `kube-system`, and the minikube node container itself. The three runs were taken a few seconds apart, not 2 minutes apart, but the pods had been idle for a long time before. |
| Screenshot / evidence reference | `screenshots/11-measurement-evidence-02.jpeg`, `-03.jpeg`, `-04.jpeg` |

### 4. Behaviour when the application is stopped

*Definition:* Stop only the application. Record: automatic restart? seconds until `/auth/login` answers again? manual steps?

*Suggested method for this stage:* `kubectl delete pod <POD_NAME>`; scale to 0 and back to 2.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | Both application pods deleted at once: `start=$(date +%s.%N); kubectl delete pods -l app=carepoint; until [ "$(curl -s -o /dev/null -w '%{http_code}' http://192.168.49.2:31984/auth/login)" = "200" ]; do sleep 1; done; end=$(date +%s.%N); awk -v s=$start -v e=$end 'BEGIN{print "seconds:", e-s}'` |
| Run 1 | 24.312 s |
| Run 2 | 3.66172 s |
| Run 3 | 24.4871 s |
| Average (calculated from the real runs) | 17.48694 s (about 17.49 s) |
| Units | observation + seconds |
| Notes and observations | **Automatic restart: yes.** The Deployment created two new pods by itself and no manual step was needed. Two runs took about 24 s and one took about 3.7 s; the cause was not investigated. The timer includes the time `kubectl delete` waits for the old pods to terminate, which may explain part of the difference. Extra checks: deleting a single application pod (`carepoint-7f4686db78-bpvjl`) was replaced automatically by a new pod (`...-x6vrs`); deleting the MySQL pod was replaced automatically, the new pod was `0/1` after 13 s and `1/1 Running` when checked at 98 s (not precisely timed), and the PVC stayed `Bound` throughout. |
| Screenshot / evidence reference | `screenshots/11-measurement-evidence-07.jpeg` (Run 1), `screenshots/07-pod-deleted-before.jpeg`, `screenshots/08-pod-replaced-after.jpeg`, `screenshots/12-mysql-pvc-persistence.jpeg`, `screenshots/12b-mysql-ready.jpeg` |

### 5. Effort to run four copies of the application

*Definition:* Four instances of the application component (not the database) serving requests: steps/commands, files edited, time, extra memory.

*Suggested method for this stage:* `kubectl scale deployment carepoint --replicas=4` (one command).

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | `start=$(date +%s.%N); kubectl scale deployment carepoint --replicas=4; kubectl rollout status deployment/carepoint; end=$(date +%s.%N); awk -v s=$start -v e=$end 'BEGIN{print "seconds:", e-s}'`, then back to 2 replicas between runs. Memory: `kubectl top pods`. |
| Run 1 | 1.25459 s |
| Run 2 | 1.19902 s |
| Run 3 | 1.24036 s |
| Average (calculated from the real runs) | 1.23132 s (about 1.23 s, 0.02 minutes) |
| Units | steps, minutes, MB |
| Notes and observations | **Steps:** 1 command. **Files edited:** 0. **Extra memory:** the two added pods used 71 MiB each, about **142 MiB** extra (4 application pods: 72 + 71 + 71 + 71 = 285 MiB; MySQL 350 MiB; total 635 MiB). Memory was read once, shortly after the pods started. A fourth timing of 0.163 s was **discarded**: `rollout status` returned before the Deployment status had updated. As a cross-check, a run that waits until `readyReplicas` is 4 took 1.5184 s. Load balancing across the four pods was not tested. |
| Screenshot / evidence reference | `screenshots/11-measurement-evidence-08.jpeg` (timing), `screenshots/11-measurement-evidence-09.jpeg` (memory with 4 pods), `screenshots/10-four-pods-running.jpeg` |

### 6. Effort to release a new version (supplementary, PDF Section 1)

*Definition:* Harmless change in a scratch copy, never committed: steps, time, downtime. Revert it afterwards.

*Suggested method for this stage:* Scratch change -> build `v2` -> `minikube image load` -> `kubectl set image` -> `kubectl rollout status`.

| Field | Value |
|---|---|
| Measurement method (exact commands/tools used) | In a scratch copy (`~/scratch-v2`), one chained command: `sed -i` (change the footer text in `app/templates/base.html`) `&& docker build -t clinic-app:vN . && minikube image load clinic-app:vN && kubectl set image deployment/carepoint carepoint=clinic-app:vN && kubectl rollout status deployment/carepoint`, timed with `date`. Between runs the Deployment was set back to `clinic-app:v1`. |
| Run 1 | 13.6423 s (v2) |
| Run 2 | 12.9858 s (v3) |
| Run 3 | 13.9113 s (v4) |
| Average (calculated from the real runs) | 13.5131 s (about 13.51 s, 0.23 minutes) |
| Units | steps, minutes, seconds |
| Notes and observations | **Steps:** 5 (edit, build, load into minikube, set image, wait for rollout), run as one chained command. **Downtime:** during Run 1 a loop requested `/auth/login` every 0.5 s; it showed continuous `200` responses with **one** failed request (`000`) among several hundred. The loop was only monitored for Run 1. A check afterwards showed the footer text `Secure care, connected. (v2)`, which confirms the new version was live. The rolling update replaces the pods one by one. The pip layer came from the Docker cache in all runs because `requirements.txt` did not change. **Reverted:** the scratch folder was deleted, the images `v2`, `v3`, `v4` were removed from Docker, and the Deployment was set back to `clinic-app:v1`. Nothing was committed. |
| Screenshot / evidence reference | `screenshots/13-rollout-attempt-1.jpeg` (Run 1, v2), `screenshots/13-rollout-attempt-2.jpeg` (Run 2, v3), `screenshots/13-rollout-attempt-3.jpeg` (Run 3, v4) |
