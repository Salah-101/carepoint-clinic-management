# Stage 4 — MySQL access configuration

Member 04 | 2026-12-16 | Local listener, TCP and remote SQL test: **Verified**

## Baseline

Mazen's Stage 1 VM was imported into VirtualBox. The baseline snapshot is `Stage1-Original-Before-Hybrid`. Existing MySQL database `carepoint` contains eight tables and migration revision `b7ccfe31a1ae`. The original local database account was retained. CarePoint and Nginx were stopped and disabled on the imported working copy; MySQL remains active and enabled.

```bash
sudo systemctl disable --now carepoint.service
sudo systemctl disable --now nginx.service
systemctl is-active carepoint nginx mysql
systemctl is-enabled carepoint nginx mysql
```

## Network configuration

Adapter 1 NAT was preserved. Adapter 2 uses the existing VirtualBox Host-only Ethernet Adapter. NetworkManager profile `Wired connection 2` was configured with a static IPv4 address; the default route remains on NAT.

```bash
sudo nmcli con mod "Wired connection 2" ipv4.method manual ipv4.addresses 192.168.56.20/24
sudo nmcli con mod "Wired connection 2" ipv4.gateway "" ipv4.never-default yes
sudo nmcli con mod "Wired connection 2" connection.interface-name enp0s8 connection.autoconnect yes
sudo nmcli con mod "Wired connection 2" ipv4.dad-timeout 3000 ipv4.may-fail no
sudo nmcli con up "Wired connection 2"
```

## MySQL listener and startup ordering

The original server configuration was copied to `/root/stage1-mysqld-original.cnf` and compared with the working file.

`/etc/mysql/mysql.conf.d/mysqld.cnf` now contains:

```ini
bind-address = 127.0.0.1,192.168.56.20
mysqlx-bind-address = 127.0.0.1
```

The systemd drop-in `/etc/systemd/system/mysql.service.d/90-carepoint-network.conf` was configured as follows (effective Wants and After were verified):

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

```bash
sudo systemctl daemon-reload
sudo mysqld --validate-config --user=mysql
sudo systemctl restart mysql
systemctl is-active mysql
sudo mysql -e "SELECT @@GLOBAL.bind_address;"
sudo ss -ltnp 'sport = :3306'
```

Validation exit code was 0, MySQL restarted successfully and both TCP listeners were shown. Cold-start verification of the final configuration is Pending Execution.

## Firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on enp0s8 from 192.168.56.1 to 192.168.56.20 port 3306 proto tcp
sudo ufw enable
sudo ufw status verbose
```

The initial rule had destination `192.168.65.20` in error. It was deleted and the correct destination rule was verified. Windows `Test-NetConnection -ComputerName 192.168.56.20 -Port 3306` then returned `True`.

## Authentication and integration

The original account `carepoint_user@localhost` had all privileges on `carepoint.*`. The separate `carepoint_test@192.168.56.1` account was verified with SELECT on `carepoint.*`, `caching_sha2_password`, unlocked status and SSL type `ANY` (encrypted transport required). The initial Windows PyMySQL attempt returned 1045; after resetting the test password, remote authentication and read-only SQL succeeded. The session negotiated `TLS_AES_256_GCM_SHA384`, returned all eight tables, counted three appointments and confirmed revision `b7ccfe31a1ae`. The isolated local test encrypted traffic but did not verify the server certificate identity. Final certificate trust configuration is pending.

A separate application account, actual Pod client address, firewall authorization for that client and TLS configuration remain Pending Execution. The application account must support migration and application read/write on `carepoint` only. Do not expose MySQL publicly or put credentials into Git.

## Rollback if MySQL fails

Inspect `sudo journalctl -u mysql -n 30 --no-pager` first. If necessary restore the verified configuration backup to `/etc/mysql/mysql.conf.d/mysqld.cnf` and start MySQL. No rollback has been required on this imported VM so far.
