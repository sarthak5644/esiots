# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 04 (SLIP NO. 04) — Compressed Archiving (`tar`, `gzip`) & Static Network Configuration (`nmcli`)**

---

## Aim
To archive and compress the `/etc/ssh` configuration directory into a `.tar.gz` archive and extract it to a backup directory, and to configure a static IPv4 address, default gateway, and DNS server using `nmcli` and verify the routing table.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Archiving & Compression Utilities:** `tar`, `gzip`, `mkdir`, `ls`
* **Network Management Utilities:** `nmcli`, `ip route`, `ip addr`

## Theory
* **Archiving & Compression (`tar` with `gzip`):** `tar` combines multiple files and directory trees into a single archive file while preserving permissions and directory structure. Adding `-z` filters the archive through `gzip` compression (`.tar.gz`), `-c` creates an archive, `-x` extracts it, `-v` displays verbose progress, `-f` specifies the filename, and `-C` sets the target extraction directory.
* **NetworkManager (`nmcli`):** `nmcli` is the command-line interface for NetworkManager. Modifying a connection profile with `ipv4.addresses`, `ipv4.gateway`, `ipv4.dns`, and `ipv4.method manual` assigns a persistent static IP configuration, which takes effect upon reactivating the profile with `nmcli con up`.

---

## Procedure

### Task 1: Archive, Compress, and Extract `/etc/ssh`

1. **Archive and compress `/etc/ssh` into `/tmp/ssh_backup.tar.gz`:**
   ```bash
   sudo tar -czvf /tmp/ssh_backup.tar.gz /etc/ssh
   ```

2. **Verify the contents of the compressed archive:**
   ```bash
   tar -tzvf /tmp/ssh_backup.tar.gz
   ```

3. **Create the target extraction directory `/tmp/ssh_backup`:**
   ```bash
   mkdir -p /tmp/ssh_backup
   ```

4. **Extract the archive into `/tmp/ssh_backup` and verify:**
   ```bash
   sudo tar -xzvf /tmp/ssh_backup.tar.gz -C /tmp/ssh_backup
   ls -la /tmp/ssh_backup/etc/ssh
   ```

---

### Task 2: Configure Static IPv4 Address, Gateway, and DNS via `nmcli`

1. **Identify the active network connection profile and interface name:**
   ```bash
   nmcli con show
   nmcli device status
   ```
   *(Assume the connection name is `eth0` or `enp0s3`—replace `<CONN_NAME>` below with your actual connection name.)*

2. **Set the static IPv4 address, subnet prefix, gateway, DNS, and manual method:**
   ```bash
   sudo nmcli con mod <CONN_NAME> ipv4.addresses 192.168.1.50/24
   sudo nmcli con mod <CONN_NAME> ipv4.gateway 192.168.1.1
   sudo nmcli con mod <CONN_NAME> ipv4.dns "8.8.8.8 1.1.1.1"
   sudo nmcli con mod <CONN_NAME> ipv4.method manual
   ```

3. **Activate (reload) the updated connection profile:**
   ```bash
   sudo nmcli con up <CONN_NAME>
   ```

4. **Verify the assigned IP address and kernel routing table:**
   ```bash
   ip -br addr
   ip route
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Archive Creation (`tar -czvf`)** | Created `/tmp/ssh_backup.tar.gz` containing all SSH client/server configuration files and host keys from `/etc/ssh`. |
| **Archive Extraction (`tar -xzvf -C`)** | Restored the `etc/ssh` directory hierarchy inside `/tmp/ssh_backup` cleanly. |
| **Static IP Configuration (`nmcli con mod/up`)** | Applied `192.168.1.50/24`, gateway `192.168.1.1`, and DNS `8.8.8.8` to the active interface. |
| **Routing Table Verification (`ip route`)** | Displayed `default via 192.168.1.1 dev <interface> proto static` alongside the local subnet route. |

## Result
Compressed archiving and extraction of `/etc/ssh` using `tar` and static IPv4 network configuration using `nmcli` were executed and verified successfully.

## Conclusion
Practical skills were developed in creating compressed system configuration backups and managing persistent static IPv4 networking and routing tables via `nmcli`.