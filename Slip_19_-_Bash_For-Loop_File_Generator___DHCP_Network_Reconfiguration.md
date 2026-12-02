# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 19 (SLIP NO. 19) — Bash `for`-Loop File Generation & Network Interface Inspection / DHCP Configuration (`ip`, `nmcli`)**

---

## Aim
To write a Bash script using a `for` loop to iterate from `1` to `10` and generate `file_1.txt` through `file_10.txt` inside a target directory, and to inspect brief IP address details (`ip -br addr`) and device status (`nmcli device status`) before configuring the network connection to use DHCP (`ipv4.method auto`).

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Scripting Utilities:** `bash`, `mkdir`, `touch`, `ls`
* **Network Utilities:** `ip -br addr`, `nmcli` (`device status`, `con show`, `con mod`, `con up`)

## Theory
* **Bash `for` Loop (`{1..10}`):** Brace expansion `{1..10}` or C-style `for ((i=1; i<=10; i++))` iterates sequentially over integers `1` through `10`, enabling automated bulk file creation inside a target folder.
* **Dynamic Host Configuration Protocol (`ipv4.method auto`):** Configuring `ipv4.method auto` in NetworkManager instructs the interface to obtain its IPv4 address, subnet mask, gateway, and DNS servers dynamically from a DHCP server. When switching from static to DHCP, clearing any prior static `ipv4.addresses` and `ipv4.gateway` ensures clean lease acquisition.

---

## Procedure

### Task 1: Bash Script Using a `for` Loop to Create `file_1.txt` through `file_10.txt`

1. **Create the script `create_files.sh`:**
   ```bash
   cat << 'EOF' > create_files.sh
   #!/bin/bash

   TARGET_DIR="/tmp/batch_files"
   mkdir -p "$TARGET_DIR"

   for i in {1..10}; do
       FILE_PATH="${TARGET_DIR}/file_${i}.txt"
       echo "This is generated file number $i" > "$FILE_PATH"
   done

   echo "Created 10 files inside $TARGET_DIR:"
   ls -l "$TARGET_DIR"
   EOF
   ```

2. **Make the script executable and run it:**
   ```bash
   chmod +x create_files.sh
   ./create_files.sh
   ```

---

### Task 2: Inspect Network Interfaces and Configure Connection for DHCP

1. **Check brief IP address details and network device status:**
   ```bash
   ip -br addr
   nmcli device status
   nmcli con show
   ```
   *(Identify your active connection name, e.g., `eth0` or `enp0s3`, and replace `<CONN_NAME>` below.)*

2. **Configure the connection to use DHCP (`ipv4.method auto`):**
   ```bash
   sudo nmcli con mod <CONN_NAME> ipv4.method auto
   sudo nmcli con mod <CONN_NAME> ipv4.addresses ""
   sudo nmcli con mod <CONN_NAME> ipv4.gateway ""
   ```

3. **Reactivate the connection and verify the DHCP-assigned IP address:**
   ```bash
   sudo nmcli con up <CONN_NAME>
   ip -br addr
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **For-Loop File Creation (`./create_files.sh`)** | Created `/tmp/batch_files/file_1.txt` through `file_10.txt`, each populated with its corresponding file number. |
| **Interface Inspection (`ip -br addr`, `nmcli device status`)** | Displayed concise interface states (`UP`), MAC/IPv4 addresses, and NetworkManager connection mappings. |
| **DHCP Reconfiguration (`ipv4.method auto`)** | Transitioned the interface cleanly to automatic DHCP lease assignment (`dynamic`) upon running `nmcli con up`. |

## Result
Iterative file generation using a Bash `for` loop and network interface inspection/DHCP configuration using `ip` and `nmcli` were executed successfully.

## Conclusion
Practical proficiency was acquired in automating repetitive file tasks with Bash loops and switching network interfaces between static and DHCP addressing via `nmcli`.