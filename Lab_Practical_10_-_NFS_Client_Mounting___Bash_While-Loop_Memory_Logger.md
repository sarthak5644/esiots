# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 10 (SLIP NO. 10) — NFS Client Mount (`mount`, `df -h`) & Automated Memory Logging Script (`while` Loop)**

---

## Aim
To mount a remote NFS share onto `/mnt/nfs_client` on a client VM, create a test file inside the mounted filesystem, verify the mount with `df -h`, and write a Bash script using a `while` loop to log `free -h` memory usage 5 times at 2-second intervals.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **NFS Client & Filesystem Utilities:** `nfs-utils` (or `nfs-common`), `showmount`, `mount`, `df -h`, `touch`
* **Shell Scripting Utilities:** `bash`, `free -h`, `sleep`, `date`

## Theory
* **NFS Client Mounting:** Client systems mount remote NFS exports into a local mount point using `mount -t nfs <SERVER_IP>:/srv/nfs_share /mnt/nfs_client`. Once mounted, read/write operations on `/mnt/nfs_client` transparently read and write data on the NFS server, and `df -h` displays the remote filesystem capacity and mount point.
* **Bash `while` Loop:** A `while [ $count -le 5 ]` loop repeatedly executes a block of commands until the counter condition becomes false, making it ideal for periodic system telemetry collection alongside `sleep`.

---

## Procedure

### Task 1: Mount Remote NFS Share onto `/mnt/nfs_client` and Verify

1. **Install NFS client utilities and discover exports on the NFS server (replace `<SERVER_IP>`):**
   ```bash
   sudo dnf install -y nfs-utils
   showmount -e <SERVER_IP>
   ```

2. **Create the local mount point `/mnt/nfs_client` and mount the remote share:**
   ```bash
   sudo mkdir -p /mnt/nfs_client
   sudo mount -t nfs <SERVER_IP>:/srv/nfs_share /mnt/nfs_client
   ```

3. **Create a test file inside the mounted directory:**
   ```bash
   echo "NFS client write test successful" | sudo tee /mnt/nfs_client/client_test.txt
   ls -l /mnt/nfs_client
   ```

4. **Verify the active NFS mount using `df -h`:**
   ```bash
   df -h /mnt/nfs_client
   ```

---

### Task 2: Bash Script Using a `while` Loop to Log `free -h` 5 Times

1. **Create the memory logging script `mem_logger.sh`:**
   ```bash
   cat << 'EOF' > mem_logger.sh
   #!/bin/bash

   LOG_FILE="/tmp/memory_usage.log"
   > "$LOG_FILE"

   count=1
   while [ $count -le 5 ]; do
       echo "=== Sample $count at $(date) ===" >> "$LOG_FILE"
       free -h >> "$LOG_FILE"
       echo "" >> "$LOG_FILE"
       if [ $count -lt 5 ]; then
           sleep 2
       fi
       count=$((count + 1))
   done

   echo "Completed 5 memory snapshots. Saved to $LOG_FILE."
   EOF
   ```

2. **Make the script executable and run it:**
   ```bash
   chmod +x mem_logger.sh
   ./mem_logger.sh
   ```

3. **Inspect the generated memory log file:**
   ```bash
   cat /tmp/memory_usage.log
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **NFS Mount (`mount -t nfs`)** | Mounted `<SERVER_IP>:/srv/nfs_share` onto `/mnt/nfs_client` without errors, and `client_test.txt` was written directly to the shared storage. |
| **Filesystem Check (`df -h`)** | Displayed `<SERVER_IP>:/srv/nfs_share` as the filesystem source mounted on `/mnt/nfs_client`. |
| **While Loop Memory Logger (`./mem_logger.sh`)** | Recorded 5 timestamped `free -h` snapshots spaced 2 seconds apart into `/tmp/memory_usage.log`. |

## Result
Remote NFS mounting, shared file creation, `df -h` verification, and iterative `while`-loop memory logging in Bash were executed successfully.

## Conclusion
Practical proficiency was acquired in connecting Linux clients to networked NFS storage and automating periodic resource monitoring with Bash loops.