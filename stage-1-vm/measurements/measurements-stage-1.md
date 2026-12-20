# Stage 1 - Virtual Machine - Measurements

> **Status:** partly measured. Values below are real measured values from the Stage 1 VM. Cells that were not measured stay `Pending Execution`.
> Owner: Member 1. Date measured: 2026-11-27.
> Purpose: these values feed `measurements/final-comparison.md` (PDF Table 7).

## Environment

| Item | Value |
|---|---|
| Host computer (CPU / RAM / OS) | Intel Core i5-7300U @ 2.60 GHz (2 cores, 4 logical processors), 19.9 GB RAM (Task Manager), Windows 11 Home 23H2 (build 22631.6199) |
| Resources given to the guest | 2 vCPU, 6208 MB RAM configured in VMware (5422 MB visible in the guest, `free -m`), 25 GB disk (`df -h /`), network adapter NAT |
| Hypervisor | VMware Workstation Pro 26H1u1 (version 26.0.1.25688693), NAT network (VMnet8), VM address 192.168.24.128; VM configuration `D:\Ubuntu 64-bit.vmx`, working directory (suspend and snapshot files) `D:\cloud-server-01` |
| Operating system and version | Ubuntu 26.04.1 LTS (resolute) |
| Relevant software versions | Python 3.14.4, nginx 1.28.3, MySQL 8.4.13, gunicorn 27.0.1 (1 worker, from `pip install -r requirements.txt`) |
| Application version | `main`, Git commit `006dab95203461357d8f8269a91f4f7c014df66b` |
| Date and who measured | 2026-11-27, Member 1 |
| What "the service" includes | gunicorn (carepoint.service) + Nginx + MySQL, all on the same VM. The Ubuntu desktop session was also running in the guest. |

## Summary for the comparison table

| Measure | Average | Units |
|---|---|---|
| 1. Time to start the service | 1.02 | seconds |
| 2. Disk space used | Application layer 84 MB project folder + 202 MB MySQL data; platform layer: `.vmdk` files on the host total 23.95 GB (see measure 2) | MB / GB |
| 3. Memory used when idle | 627 (sum of RSS of mysqld, gunicorn and nginx) | MB |
| 4. Behaviour when the application is stopped | Manual stop: no automatic restart, manual start about 1.09 s. Process killed (SIGKILL): automatic restart by systemd, outage about 0.41 s | observation + seconds |
| 5. Effort to run four copies of the application | 6 command blocks, 2 new files, 0 edited files, 3 min 49 s (11:47:27 to 11:51:16), about +288 MB memory | steps, minutes, MB |
| 6. Effort to release a new version (supplementary) | 2 steps, 1 file edited, release 0.42 s, downtime about 0.47 s | steps, minutes, seconds |

## Measurements

### 1. Time to start the service

| Field | Value |
|---|---|
| Measurement method | MySQL and Nginx already running. `sudo systemctl stop carepoint`, then `time (sudo systemctl start carepoint; until [ "$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1/auth/login)" = "200" ]; do sleep 0.2; done)` |
| Run 1 | 1.201 s |
| Run 2 | 1.029 s |
| Run 3 | 0.841 s |
| Average | (1.201 + 1.029 + 0.841) / 3 = 1.02 s |
| Units | seconds |
| Notes and observations | Time until the first HTTP 200 on `/auth/login` through Nginx (port 80). Boot time of the whole VM was not measured. |
| Screenshot / evidence reference | terminal screenshots of the three runs |

### 2. Disk space used

| Field | Value |
|---|---|
| Measurement method | `du -sh ~/carepoint-clinic-management`, `du -sh ~/carepoint-clinic-management/venv`, `sudo du -sh /var/lib/mysql`, `df -h /` |
| Run 1 | project folder 84 MB (of which venv 76 MB); MySQL data directory 202 MB; `df -h /`: 14 GB used of 25 GB |
| Run 2 | Not repeated: sizes are static |
| Run 3 | Not repeated: sizes are static |
| Average | Not applicable (single measurement) |
| Units | MB / GB |
| Notes and observations | Application layer = project folder + venv + MySQL data (about 286 MB). The 14 GB in `df` is the whole guest system including the Ubuntu desktop and is not counted as the application. Platform layer (host, Windows search for `*.vmdk` on D:): `Ubuntu 64-bit.vmdk` 8.13 GB, `Ubuntu 64-bit-cl1.vmdk` 8.83 GB, `cloud-server-01\Ubuntu 64-bit-000002.vmdk` 6.99 GB, total 8.13 + 8.83 + 6.99 = 23.95 GB (file sizes as shown by File Explorer). The two `.lck` entries are lock folders created while the VM runs, not disk files. VMware Hard Disk (SCSI) settings show that the active disk file is `D:\cloud-server-01\Ubuntu 64-bit-000002.vmdk` (current size 7.4 GB, maximum 25 GB, space not preallocated), so the VM writes into this child file; the other two files are, judging by their names, its parent disks (clone and base). The parent chain was not confirmed in Snapshot Manager (`Pending Execution`), so 23.95 GB is an upper bound for this VM and 7.4 GB is the part that belongs only to it. |
| Screenshot / evidence reference | terminal screenshot of the `du` and `df` commands |

### 3. Memory used when idle

| Field | Value |
|---|---|
| Measurement method | `sudo systemctl restart mysql carepoint nginx`, then `sleep 120` with no requests, then `free -m` and `ps -C gunicorn,mysqld,nginx -o rss= | awk '{s+=$1} END {printf "%.0f MB
", s/1024}'` (loop of 3 runs, 11:28 to 11:32) |
| Run 1 | 626 MB (`free -m` used 3551 MB for the whole guest) |
| Run 2 | 628 MB (guest used 3684 MB) |
| Run 3 | 628 MB (guest used 4112 MB) |
| Average | (626 + 628 + 628) / 3 = 627 MB |
| Units | MB |
| Notes and observations | The number is the sum of RSS of the three services (mysqld about 515 MB, gunicorn about 102 MB in two processes, nginx about 14 MB in an earlier `ps` listing), so it is the service memory only. `free -m` shows the whole guest including the Ubuntu desktop session and the page cache, so it is higher and not used as the service value. RSS may count shared memory more than once. The earlier 631 MB readings were taken right after a start without the 2-minute wait and are not counted. |
| Screenshot / evidence reference | terminal screenshot of the three runs (`08-measurement-evidence-16.png`) |

### 4. Behaviour when the application is stopped

| Field | Value |
|---|---|
| Measurement method (a) | Manual stop: `sudo systemctl stop carepoint`; `curl` to `/auth/login` returned 502; then `time (sudo systemctl start carepoint; until ... 200 ...)` |
| Measurement method (b) | Kill: `sudo systemctl kill -s SIGKILL carepoint` while a probe loop recorded the HTTP code every about 20 ms into `/tmp/probe.txt`; outage = first to last non-200 timestamp; `systemctl show carepoint -p NRestarts` checked |
| (a) Run 1 / 2 / 3 | 1.529 s / 0.759 s / 0.971 s |
| (a) Average | 1.09 s |
| (b) Run 1 / 2 / 3 | outage 0.53 s (8 failed requests) / 0.32 s (6) / 0.39 s (7) |
| (b) Average | (0.53 + 0.32 + 0.39) / 3 = 0.41 s |
| Units | observation + seconds |
| Notes and observations | (a) Nginx answers 502 while the application is stopped; a manual stop is not restarted automatically, so a manual start is needed. (b) With `Restart=always` systemd restarted the process by itself with no manual step; NRestarts increased by one per kill. In run 2 an extra kill was sent by mistake, so NRestarts moved 3 to 5 that time. An earlier attempt (0.072 s) used a flawed method and is not counted. |
| Screenshot / evidence reference | terminal screenshots of both methods |

### 5. Effort to run four copies of the application

| Field | Value |
|---|---|
| Measurement method | Template unit `/etc/systemd/system/carepoint@.service` (instance name = port), started `carepoint@8001` to `carepoint@8004`; new Nginx file `carepoint-4` with an `upstream` of the four ports; original site restored afterwards. Time taken with `date +%T` before the first block and after the memory check. |
| Run 1 | Not timed: 6 command blocks, gunicorn memory with 4 instances 408 MB, 20 requests all 200 (6 / 5 / 5 / 4 per instance) |
| Run 2 | Timed: start 11:47:27, end 11:51:16 = 3 min 49 s (about 3.8 min), 6 command blocks, gunicorn memory with 4 instances 390 MB, 20 requests all 200 (6 / 5 / 5 / 4 per instance) |
| Run 3 | Not repeated (effort measure) |
| Average | Not applicable. Values used: 6 steps, 2 new files and 0 edited files, 3 min 49 s (Run 2), memory 390 MB (Run 2) |
| Units | steps, minutes, MB |
| Notes and observations | One instance of gunicorn used about 102 MB (two processes), so four instances add about 390 - 102 = 288 MB (Run 1: 408 MB, about +306 MB). The time includes pasting the commands and the verification, but not the restore block. The `ln -s` line was sent twice in Run 2 and the second one answered "Already exists", which changed nothing. All instances read the same `.env`, so they share the same `SECRET_KEY`. |
| Screenshot / evidence reference | `08-measurement-evidence-10.png` and `-11.png` (Run 1), `08-measurement-evidence-18.png` and `-19.png` (Run 2, timed) |

### 6. Effort to release a new version (supplementary, PDF Section 1)

| Field | Value |
|---|---|
| Measurement method | Scratch change (never committed): text edited in `app/templates/main/index.html` with `sed`, then `sudo systemctl restart carepoint`, timed with `time`; downtime from the probe loop as in measure 4(b); file restored from a backup afterwards |
| Run 1 | release 0.410 s, downtime 0.40 s, 7 failed requests |
| Run 2 | release 0.410 s, downtime 0.51 s, 6 failed requests |
| Run 3 | release 0.440 s, downtime 0.50 s, 6 failed requests |
| Average | release (0.410 + 0.410 + 0.440) / 3 = 0.42 s; downtime (0.40 + 0.51 + 0.50) / 3 = 0.47 s |
| Units | steps, minutes, seconds |
| Notes and observations | 2 steps (edit file, restart service), 1 file edited. The new text was served after each restart and the original was restored and checked each time. The VM copy of the project is not a Git repository, so the change was made directly in the file. A first attempt (0.921 s) had no working probe and is not counted. |
| Screenshot / evidence reference | terminal screenshots of the three runs |
