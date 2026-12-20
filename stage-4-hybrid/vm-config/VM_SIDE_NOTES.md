# Stage 4 — VM-side notes for the Hybrid README

Member 04 — Mahmoud | 2026-12-16 | **Needs Correction** (final integration and measurements incomplete)

## Environment and architecture

The database is deployed on the imported Stage 1 VM `carepoint-stage1-mazen` (`cloud-server-01`), migrated from Mazen's VMware export into Oracle VirtualBox. The VM has 2 vCPUs, 6208 MB configured RAM, and a 25 GB virtual disk converted from VMDK to VDI. The guest reports Ubuntu 26.04.1 LTS and MySQL `8.4.13-0ubuntu0.26.04.2`. Host RAM is 16 GB. Exact host CPU, Windows version and VirtualBox version are Pending Execution.

The original application service and Nginx are inactive and disabled; MySQL remains active and enabled. The VM keeps the original `carepoint` database and eight tables, including `alembic_version` with revision `b7ccfe31a1ae`. NAT was retained and a host-only adapter was added with static IPv4 `192.168.56.20/24`. MySQL listens on that address and localhost; UFW permits TCP 3306 from the Windows host `192.168.56.1` on `enp0s8`. The systemd network-online ordering was added to improve startup reliability.

The intended Hybrid design runs the application in Kubernetes using the Stage 2 image, with MySQL remaining on this VM. This separates application and database lifecycles. The database is long-lived and keeps its data on the VM disk. The application finds it using the VM endpoint in `DATABASE_URL`.

## Test results

| Test | Status | Observed result |
|---|---|---|
| VM and MySQL running | Verified | MySQL active; server version recorded |
| Existing schema | Verified | Eight tables; revision unchanged after local web services stopped |
| Host-only network | Verified | Windows ping 4/4; static IP persisted after initial reboot (operator confirmation) |
| Remote TCP | Verified | Windows `TcpTestSucceeded: True` |
| Remote SQL authentication | Verified | Windows PyMySQL succeeded after test password reset; account `carepoint_test@192.168.56.1`; eight tables, three appointments, revision unchanged |
| Local TLS encryption | Verified | `TLS_AES_256_GCM_SHA384`; server certificate identity not verified in isolated test |
| Final-config cold boot | Pending Execution | Not yet measured |
| Pod-to-VM connection | Pending Execution | Member 05 must run; Member 04 captures client address |
| Post-migration tables and admin | Pending Execution | Existing tables verified before integration; admin not verified |
| App-written rows before/after Pod deletion | Pending Execution | Shared test with Member 05 |
| VM-side measurements | Pending Execution | Use existing template; three runs; measures 4–6 not applicable because application runs in Kubernetes |

## Evidence inventory (required filenames; copy real screenshots into the shared stage screenshots folder)

| Filename | What it should prove | Status |
|---|---|---|
| `m4-01-vm-and-mysql-running.png` | VM and active MySQL with version | Verified in chat; file placement Pending Execution |
| `m4-02-vm-network-config.png` | VirtualBox adapters and static guest IPv4 | Verified in chat; file placement Pending Execution |
| `m4-03-mysql-access-and-remote-test.png` | Bind address, account/host and successful remote SQL | TCP and SQL success verified in chat; file placement and consolidated evidence Pending Execution |
| `m4-04-client-address-seen-by-vm.png` | Pod connection arriving at MySQL | Pending Execution |
| `m4-05-tables-after-migration.png` | Tables and revision after Member 05 migration | Pending Execution |
| `m4-06-rows-written-by-app.png` | Synthetic records written by Kubernetes application | Pending Execution |
| `m4-07-rows-after-pod-delete.png` | Same records after Pods are recreated | Pending Execution |
| `m4-08-measurement-evidence-NN.png` | Real raw measurement output | Pending Execution |

The above are required evidence labels, not claims that files have been uploaded. Do not include real patient data, credentials, password hashes or private keys.

## AI use declaration

ChatGPT assisted with command explanations, troubleshooting, security configuration planning, interpreting screenshots, and drafting documentation. The VM commands and tests reported here were executed by the member on their own machine; the evidence was reviewed from their screenshots. The member must review this draft and confirm all details before committing. No fabricated measurements or successful integration results are included.

## Open-source software and images used

- Ubuntu 26.04.1 LTS
- MySQL Community Server 8.4.13 (Ubuntu package `8.4.13-0ubuntu0.26.04.2`)
- Oracle VirtualBox (exact version Pending Execution)
- NetworkManager, systemd and UFW (exact versions Pending Execution)
- Existing Stage 1 CarePoint / Flask / Gunicorn and Nginx (versions Pending Execution; local services disabled)
- Python 3.13.17 on Windows and PyMySQL (exact library version Pending Execution)
- CarePoint project application, repository: https://github.com/Salah-101/carepoint-clinic-management (original source acknowledgement/license to confirm with team)

## Hours summary

Pending Execution — member to enter real hours per task and send to coordinator. Do not estimate or invent them.

## Fallback VM-side contribution

If a Kubernetes cluster cannot run and the coordinator/TA approves the applicable fallback, the VM design keeps MySQL and its persistent CarePoint data on the Stage 1 VM, with a private IP endpoint and restricted access for the intended application. Member 05 supplies YAML and placement explanation. The fallback is a design contribution, not proof of a running hybrid or successful Pod persistence test. Any alternative involving a cluster inside the VM requires the relevant TA agreement.

## Handoff and remaining duties

Confirm the real Kubernetes network path with Member 05; provide endpoint and privately share application credentials after configuration. Capture the VM-side integration evidence, complete the existing measurement template, send the coordinator a clean 30–45 second clip and actual hours, open Member 04's PR before Member 05, and review Member 05's final README. Send contribution statement and confidential peer evaluation privately as required. Do not merge your own PR.
