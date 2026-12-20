# Stage 1 - Virtual Machine (CarePoint Clinic Management)

> **Owner:** Member 1 (VM Engineer) | **Branch:** `feature/stage-1-vm`
> **Overall status:** `Needs Correction` until the items marked `Pending Execution` below are done (`.vmdk` size, VMware version, measure 3, second-person repeat test).

## 1. Purpose

Run the CarePoint Flask application and its MySQL database on one Ubuntu virtual machine, served through Nginx, so that it opens in the host browser. This VM is also reused in Stage 4 as the database machine.

## 2. Environment

| Item | Value |
|---|---|
| Host | Windows 11 Home 23H2 (build 22631.6199), Intel Core i5-7300U @ 2.60 GHz (2 cores, 4 logical processors), 19.9 GB RAM |
| Hypervisor | VMware Workstation Pro (version `Pending Execution`). The PDF names VirtualBox; the use of VMware is `Pending Decision` (coordinator to confirm with the teaching assistant). |
| Guest OS | Ubuntu 26.04.1 LTS (resolute), hostname `cloud-server-01` |
| VM resources | 2 vCPU, 6208 MB RAM configured in VMware (about 5.3 GB visible in the guest), 25 GB disk; VM files in `D:\cloud-server-01` |
| Network mode | NAT (VMware VMnet8). VM address `192.168.24.128`, reachable from the Windows host through the VMnet8 adapter (ping and port 80 tested). Reachability from the Stage 4 Kubernetes environment is `Pending Execution`. |
| Database location | MySQL on the same VM as the application |
| Software | Python 3.14.4, nginx 1.28.3, MySQL 8.4.13, gunicorn 27.0.1 |

## 3. Installation steps (commands I ran)

Replace `<DB_PASSWORD>`, `<ADMIN_PASSWORD>` and the user name with your own values. Never commit them.

1. Put the project in the home folder: `~/carepoint-clinic-management`.
2. Install packages:
   ```bash
   sudo apt update
   sudo apt install -y git python3 python3-venv python3-pip nginx mysql-server
   ```
3. Create the database and user:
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
4. Python environment:
   ```bash
   cd ~/carepoint-clinic-management
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
5. Create `.env` in the project folder (VM only, never committed). See `config/carepoint.env.example`:
   ```bash
   SECRET=$(python3 -c "import secrets; print(secrets.token_hex(32))")
   cat > .env <<EOF
   SECRET_KEY=$SECRET
   DATABASE_URL=mysql+pymysql://carepoint_user:<DB_PASSWORD>@localhost:3306/carepoint?charset=utf8mb4
   SESSION_COOKIE_SECURE=false
   EOF
   ```
6. Create the tables and the first administrator:
   ```bash
   flask --app run.py db upgrade
   flask --app run.py db current
   export ADMIN_EMAIL='admin@example.com'
   export ADMIN_PASSWORD='<ADMIN_PASSWORD>'
   python seed_admin.py
   unset ADMIN_EMAIL ADMIN_PASSWORD
   ```
   `db current` showed `b7ccfe31a1ae (head)`; `seed_admin.py` printed `Administrator created.`
7. Test gunicorn inside the VM:
   ```bash
   gunicorn --bind 127.0.0.1:8000 run:app &
   sleep 3
   curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/auth/login
   pkill gunicorn
   ```
   Result: `200`.
8. systemd service: `config/carepoint.service` copied to `/etc/systemd/system/carepoint.service` (user name adjusted), then:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now carepoint
   sudo systemctl status carepoint
   ```
9. Nginx: `config/nginx-carepoint.conf` copied to `/etc/nginx/sites-available/carepoint`, then:
   ```bash
   sudo ln -s /etc/nginx/sites-available/carepoint /etc/nginx/sites-enabled/carepoint
   sudo rm -f /etc/nginx/sites-enabled/default
   sudo nginx -t
   sudo systemctl reload nginx
   curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1/auth/login
   ```
   Result: `syntax is ok`, `test is successful`, `200`.
10. Open `http://192.168.24.128/` in the browser of the Windows host.

## 4. Start, stop, check

```bash
sudo systemctl start|stop|restart carepoint
sudo systemctl status carepoint nginx mysql --no-pager
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1/auth/login
```
`carepoint` is enabled and `Restart=always` is set, so it starts at boot and is restarted if the process dies.

## 5. How the host reaches the VM

NAT network (VMnet8). The VM address is `192.168.24.128`; the host reaches it through its `VMware Network Adapter VMnet8` (host address `192.168.24.1`). From PowerShell: `ping 192.168.24.128` (0% loss) and `Test-NetConnection 192.168.24.128 -Port 80` (`TcpTestSucceeded : True`). Browser address: `http://192.168.24.128/`.

## 6. Tests and results

| # | Test | Result |
|---|---|---|
| 1 | VM operating system and resources | Ubuntu 26.04.1 LTS, 2 vCPU, about 5.3 GB RAM, 25 GB disk |
| 2 | `mysql`, `nginx`, `carepoint` active (running) | All three `active (running)`, also after a VM restart |
| 3 | Nginx address from the host browser | `http://192.168.24.128/` opens the CarePoint page in the Windows browser |
| 4 | Login with synthetic patient and administrator | A synthetic patient registered and logged in; a specialty and a doctor were created through the administrator; the patient booked an appointment (status Scheduled) |
| 5 | Data after restart | After restarting the VM the appointment was still shown in the patient dashboard |
| 6 | Someone else follows this README | `Pending Execution` |

## 7. Screenshots (`screenshots/`)

| File | What it proves |
|---|---|
| `01-vm-status.png` | VMware hardware settings: 6208 MB memory, 2 processors, 25 GB disk, network adapter NAT |
| `01b-vm-working-directory.png` | VM name `cloud-server-01`, Ubuntu 64-bit, working directory `D:\cloud-server-01` |
| `02-ubuntu-version.png` | Ubuntu 26.04.1 LTS from `lsb_release -a` |
| `03-services-running.png` | `carepoint`, `nginx`, `mysql` all `active (running)` after the restart |
| `04-nginx-config.png` | Nginx site file and `nginx -t` successful |
| `05-application-in-host-browser.png` | CarePoint landing page in the host browser, address `192.168.24.128` visible |
| `06-functional-test.png` | Synthetic patient dashboard with a booked appointment (`Test Patient`) |
| `07-persistence-test.png` | Same appointment still present after the VM restart |
| `08-measurement-evidence-01.png` to `-15.png` | Terminal output of the measurement commands (each captioned in `screenshots-all.pdf`) |

Screenshots 02, 03 and 04 may come from one terminal capture; if so, save the same image under each needed name or explain it here.

## 8. Measurements

See [measurements/measurements-stage-1.md](measurements/measurements-stage-1.md). Measure 3 (idle memory) and the platform disk size are `Pending Execution`.

## 9. Troubleshooting (problems I really had)

- `apt install` waited on `Could not get lock ... held by unattended-upgr`: Ubuntu was installing updates in the background; waiting was enough.
- `python: command not found`: Ubuntu provides `python3`; used `python3 -m venv venv`.
- `sudo reboot` refused with "Operation inhibited": a desktop session was open; the VM was restarted from the hypervisor menu instead.
- The browser needed the full `http://` prefix; without it the page did not open.

## 10. Known limitations

- Hypervisor is VMware Workstation, not VirtualBox as in the PDF (`Pending Decision`).
- NAT network: reachability from Kubernetes in Stage 4 is `Pending Execution`.
- The Ubuntu desktop session runs in the guest and adds to the memory and disk numbers.
- The VM copy of the project is not a Git repository.

## ## 11. AI use declaration

Tool: Claude (Anthropic), used in a chat conversation.

What I used it for: step-by-step guidance for this stage, the commands for the installation, the systemd, Nginx and environment files, reading my terminal screenshots and error messages, the measurement commands, and drafting this README and the measurements file.

What I did and checked myself: I ran every command in my own VM, took all screenshots and measurements from my own VM, created the synthetic test data, and tested the application in the host browser. I corrected the instructions where they did not work (for example the first probe command and the memory measure) and only recorded values that I measured. I can explain the setup (VM, Nginx as reverse proxy, gunicorn, MySQL, systemd) and the measurements.

## 12. Status

| Item | Status |
|---|---|
| VM, Nginx, MySQL, application, systemd service | `Verified` |
| `.vmdk` size, VMware version | `Pending Execution` |
| Measure 3 (idle memory) | `Pending Execution` |
| Repeat test by a second person | `Pending Execution` |
| VMware instead of VirtualBox accepted | `Pending Decision` |
