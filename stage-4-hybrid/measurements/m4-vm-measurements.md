# Stage 4 Hybrid - VM / database side - Measurements

**Status:** Completed for Member 04 VM-side measures 1–3 (three successful readings each). Measures 4–6 belong to Member 05.  
**Owner:** Mahmoud Khateeb (Member 04)  
**Measurement date:** 21 December 2026 (Cairo local time)  
**Scope:** Original Member 04 local VirtualBox database VM. These results supplement the final team's hybrid integration on VMware; do not treat the two host environments as identical.

## Environment

| Item | Value |
|---|---|
| Host computer | Intel Core i7-6820HQ @ 2.70 GHz; 16 GB RAM (previously reported, not re-measured); Windows 10 Pro, version 10.0.19045 |
| Guest resources | 2 vCPUs; 6208 MiB configured RAM; 25 GB nominal virtual disk (previous configuration; guest root filesystem reports 26,238,750,720 bytes total) |
| Guest OS | Ubuntu 26.04.1 LTS (previously recorded); desktop environment |
| Relevant software | Oracle VirtualBox 7.2.20 r175154 (verified in this session); MySQL 8.4.13 (previously recorded) |
| VM and network | carepoint-stage1-mazen; hostname cloud-server-01; host-only 192.168.56.20/24; NAT 10.0.2.15/24 |
| Service definition | Ubuntu database VM with MySQL running; local Nginx and carepoint.service inactive; MySQL enabled on boot and listening on 192.168.56.20:3306 and 127.0.0.1:3306 |
| Application | Runs separately in Kubernetes; excluded from these measurements |
| Measured by | Mahmoud Khateeb, 21 December 2026 |

Evidence: [configuration](../screenshots/m4-08-measurement-evidence-01-config.webp), [host CPU and VirtualBox version](../screenshots/m4-08-measurement-evidence-02-host-version.webp), [host OS and VM resources](../screenshots/m4-08-measurement-evidence-03-host-resources.webp).

## Summary for the comparison table

| Measure | Average | Units |
|---|---:|---|
| 1. VM cold startup to reachable MySQL TCP port | 89.59 | seconds |
| 2. VM disk files on host (base image + active snapshot disk) | 14.017 | GiB |
| 2a. Guest root filesystem used (included within the VM disk) | 13.535 | GiB |
| 2b. MySQL data directory (included within guest root filesystem) | 202 | MiB, rounded du output |
| 3. VM idle RAM used | 1699.67 | MiB |
| 3a. MySQL process RSS (included within VM memory; do not add again) | 513.96 | MiB |
| 4. Behaviour when application is stopped | Not applicable | Member 05 |
| 5. Effort to run four copies of application | Not applicable | Member 05 |
| 6. Effort to release a new version | Not applicable | Member 05 |

**Important:** VM startup is a database-side measurement, ending when TCP port 3306 accepts a connection. It does not measure HTTP 200 on /auth/login, authenticated SQL readiness, or full Hybrid startup. For the full Stage 4 comparison, use Member 05's application measurements and clearly identify boundaries for both components.

## 1. Time to start the service

**Method:** From a powered-off state, start the VM with VirtualBox GUI via VBoxManage. Use a Windows PowerShell Stopwatch immediately before the start command. After the command returns, poll the MySQL port at 192.168.56.20:3306 via TcpClient.ConnectAsync, with a 500 ms wait per attempt and 250 ms pause between unsuccessful attempts. Stop timing on the first successful TCP connection. MySQL was initially stopped with the VM. Shutdown between tests was graceful, using Ubuntu shutdown or VirtualBox ACPI power button.

| Run | Result (seconds) |
|---|---:|
| 1 | 83.47 |
| 2 | 82.08 |
| 3 | 103.21 |
| **Average** | **89.59** |

Calculation: (83.47 + 82.08 + 103.21) / 3 = 89.5867 s, rounded to 89.59 s.

**Observation:** The initial attempt at Run 3 failed because VirtualBox reported the machine was already locked by a session or being locked/unlocked. It was excluded from the timing results. After an additional 10-second wait before starting the stopwatch, Run 3 succeeded from a powered-off VM. All three successful runs used the same TCP readiness endpoint. The VM was left running after the final successful run.

Evidence: [runs 1–2 and failed launch attempt](../screenshots/m4-08-measurement-evidence-06-startup-runs1-2.webp), [successful run 3](../screenshots/m4-08-measurement-evidence-07-startup-run3.webp).

## 2. Disk space used

**Method:** On Windows, use Get-ChildItem -Recurse -File under the VM folder, filter .vdi/.vmdk/.vhd files, and sum the Length property via Measure-Object. Divide bytes by 1GB (PowerShell binary unit, 1,073,741,824 bytes). On Ubuntu, use df -B1 / and du -sh /var/lib/mysql. Take three readings at two-minute intervals.

| Run | Host disk files (bytes) | Guest root used (bytes) | MySQL data directory (MiB, rounded) |
|---|---:|---:|---:|
| 1 | 15050211328 | 14533165056 | 202 |
| 2 | 15050211328 | 14533238784 | 202 |
| 3 | 15050211328 | 14533189632 | 202 |
| **Average** | **15050211328** | **14533197824** | **202** |

- Host VM disk file lengths: 14.0166015625 GiB (15.050211328 decimal GB), rounded to 14.017 GiB. Preliminary per-file readings were 13.575 GiB base VDI and 0.441 GiB snapshot VDI. The three precise aggregate readings are the reported result.
- Guest root filesystem: average 13.535 GiB (14.533197824 decimal GB); usage displayed as 59% in each run.
- MySQL data: 202 MiB displayed by du -sh, rounded by the command. This includes the MySQL data directory, not only CarePoint tables.
- Scope: the VM disk file total includes Ubuntu, installed software, retained Stage 1 files, database and snapshot changes. The guest filesystem and MySQL directory are nested inside the VM disk; do not add the figures. The VirtualBox installation on Windows, VM metadata/log files and Kubernetes side are excluded. The host file Length measures file size; NTFS physical allocation was not independently measured. A precise separate application-only disk footprint was not measured.

Evidence: [disk file layout](../screenshots/m4-08-measurement-evidence-03-host-resources.webp), [three host readings](../screenshots/m4-08-measurement-evidence-04-host-disk.webp), [three guest readings](../screenshots/m4-08-measurement-evidence-05-guest-disk-memory.webp).

## 3. Memory used when idle

**Method:** Leave the DB VM without CarePoint requests for 10 minutes (sleep 600), then run free -m and ps -C mysqld -o pid,rss,%mem,comm three times, with sleep 120 between readings. These are three idle samples from the same running VM, not three separate boots. Linux free -m reports MiB; ps RSS is in KiB.

| Run | Local time | VM RAM used (MiB) | MySQL RSS (KiB) | MySQL RSS (MiB) |
|---|---|---:|---:|---:|
| 1 | 23:37:50 | 1668 | 526296 | 513.96 |
| 2 | 23:39:50 | 1725 | 526296 | 513.96 |
| 3 | 23:41:50 | 1706 | 526296 | 513.96 |
| **Average** | | **1699.67** | **526296** | **513.96** |

VM average: (1668 + 1725 + 1706) / 3 = 1699.6667 MiB (about 1782.23 decimal MB). MySQL RSS: 526296 / 1024 = 513.9609375 MiB. Swap used was zero for all three samples. The VM reported total usable memory of 5470 MiB; configured memory in VirtualBox is 6208 MiB. Idle RAM includes the guest OS, desktop, processes and MySQL; do not add MySQL RSS a second time. Host-side hypervisor RAM and Kubernetes RAM are not included.

Evidence: [three guest readings](../screenshots/m4-08-measurement-evidence-05-guest-disk-memory.webp).

## 4. Behaviour when the application is stopped

Not applicable to Member 04. The application runs in Kubernetes; Member 05 measures Pod recovery. No additional application-stop test was performed as part of these VM measurements.

## 5. Effort to run four copies of the application

Not applicable to Member 04. The Kubernetes application replicas are measured by Member 05. The external database remains one instance.

## 6. Effort to release a new version

Not applicable to Member 04. The Kubernetes application rollout is measured by Member 05.

## Integration and limitations

- The earlier Member 04 remote SQL test verified database authentication, an encrypted TLS session and existing CarePoint tables. The startup timings in this report specifically verify TCP connectivity.
- The final team integration documented a separate VMware environment and MySQL endpoint 192.168.56.134. These VirtualBox measurements at 192.168.56.20 must be labelled as Member 04 local results.
- VM data includes the reused Stage 1 files and desktop, so comparisons across different environments or measurement scopes have limitations.
- All reported averages come from observed outputs. A component that was not separately measured has been explicitly identified.
- AI assistance: ChatGPT helped design measurement commands, interpret screenshots, calculate averages and format this report. Mahmoud executed the tests on his local machine.
