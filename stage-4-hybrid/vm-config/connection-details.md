# Stage 4 — VM connection details

Member 04 | 2026-12-16 | **Needs Correction** (Kubernetes endpoint not yet verified)

| Item | Value |
|---|---|
| VM | `carepoint-stage1-mazen` (imported Stage 1 export) |
| Guest hostname | `cloud-server-01` |
| Hypervisor | Oracle VirtualBox (version Pending Execution) |
| Adapter 1 | NAT, `enp0s17`, `10.0.2.15/24` at inspection |
| Adapter 2 | Host-only, `enp0s8`, static `192.168.56.20/24` |
| Windows test source | `192.168.56.1` |
| MySQL local test endpoint | `192.168.56.20:3306` |
| Database | `carepoint` |
| MySQL version | `8.4.13-0ubuntu0.26.04.2` |
| Existing local account | `carepoint_user@localhost` (unchanged) |
| Windows test account | `carepoint_test@192.168.56.1` verified; SELECT on `carepoint.*`, REQUIRE SSL, unlocked |
| Kubernetes application account and source IP | Pending Execution |
| Kubernetes-reachable VM endpoint | Pending Execution |
| Schema | Eight existing tables; Alembic revision `b7ccfe31a1ae` |
| Administrator verification | Pending Execution |

## Verified local reachability

Windows PowerShell returned `TcpTestSucceeded: True` for `192.168.56.20:3306` after correction of the UFW destination address. MySQL listens on `127.0.0.1` and `192.168.56.20`. UFW allows inbound TCP 3306 on `enp0s8` from `192.168.56.1` only, with default deny incoming.

Initial Python/PyMySQL authentication returned error 1045. After resetting the test account password, Windows successfully authenticated as `carepoint_test@192.168.56.1`. The session negotiated `TLS_AES_256_GCM_SHA384`; eight tables, three appointments and revision `b7ccfe31a1ae` were verified. TLS encryption was verified, but certificate identity verification was disabled for this isolated test and remains pending for final integration.

## Handoff to Member 05

Confirm the minikube driver, host location and actual network path first. A VirtualBox host-only address is not automatically reachable from another physical computer. Verify from a Pod, identify the client source address on the VM, and configure a separate application account with the rights needed for database migration and application read/write. Agree on TLS settings with Member 05. Share the password privately only; never put it here.

The local test target is not yet a confirmed Kubernetes endpoint. Update this sheet once the Pod-to-VM test succeeds. The application connection string format is `mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<VM_IP>:3306/carepoint?charset=utf8mb4`; URL-encode special password characters. Do not commit a populated URL.
