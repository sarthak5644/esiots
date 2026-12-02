# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 15 (SLIP NO. 15) — User/Group Ownership (`chown`) & Robust Attribute-Preserving Copy Script (`cp -a`)**

---

## Aim
To create users `alice` and `bob` along with group `netsec`, change ownership of `/opt/project` to `alice:netsec`, verify with `ls -ld`, and write a Bash script that validates two command-line arguments (`source` and `destination`) and copies the source while preserving all attributes (`cp -a`).

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **User & Ownership Utilities:** `useradd`, `groupadd`, `usermod`, `mkdir`, `chown`, `ls -ld`
* **Scripting Utilities:** `bash`, `cp -a`, `chmod`

## Theory
* **Ownership Management (`chown user:group`):** Every Linux file and directory has an owning user and an owning group. Running `chown alice:netsec /opt/project` sets `alice` as the owner and `netsec` as the group, allowing group-level collaboration when paired with group permissions.
* **Attribute-Preserving Copy (`cp -a`):** `cp -a` (archive mode, equivalent to `-dR --preserve=all`) copies files and directories recursively while preserving symlinks, permissions, ownership, timestamps, and SELinux contexts. Checking `[ $# -ne 2 ]` ensures the script handles missing arguments gracefully.

---

## Procedure

### Task 1: Create Users/Group and Set Ownership of `/opt/project` to `alice:netsec`

1. **Create users `alice` and `bob` and group `netsec`:**
   ```bash
   sudo useradd -m alice
   sudo useradd -m bob
   sudo groupadd netsec
   sudo usermod -aG netsec alice
   sudo usermod -aG netsec bob
   ```

2. **Create `/opt/project` and change ownership to `alice:netsec`:**
   ```bash
   sudo mkdir -p /opt/project
   sudo chown alice:netsec /opt/project
   sudo chmod 770 /opt/project
   ```

3. **Verify directory ownership and permissions using `ls -ld`:**
   ```bash
   ls -ld /opt/project
   ```

---

### Task 2: Write a Bash Script for Attribute-Preserving Copy (`cp -a`) with Error Handling

1. **Create the script `safe_copy.sh`:**
   ```bash
   cat << 'EOF' > safe_copy.sh
   #!/bin/bash

   # Handle missing or incorrect number of arguments gracefully
   if [ $# -ne 2 ]; then
       echo "Error: Two arguments required."
       echo "Usage: $0 <source_path> <destination_path>"
       exit 1
   fi

   SRC="$1"
   DEST="$2"

   # Check if the source file or directory exists
   if [ ! -e "$SRC" ]; then
       echo "Error: Source '$SRC' does not exist."
       exit 1
   fi

   # Copy preserving all file attributes
   cp -a "$SRC" "$DEST"
   if [ $? -eq 0 ]; then
       echo "Success: '$SRC' copied to '$DEST' with attributes preserved."
   else
       echo "Error: Failed to copy '$SRC' to '$DEST'."
       exit 1
   fi
   EOF
   ```

2. **Make the script executable and test missing arguments, missing source, and valid copy:**
   ```bash
   chmod +x safe_copy.sh

   # Test 1: Missing argument
   ./safe_copy.sh /etc/hosts

   # Test 2: Non-existent source
   ./safe_copy.sh /tmp/no_such_file /tmp/dest_test

   # Test 3: Valid copy preserving attributes
   ./safe_copy.sh /etc/hosts /tmp/hosts_backup
   ls -l --full-time /etc/hosts /tmp/hosts_backup
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Ownership Verification (`ls -ld /opt/project`)** | Displayed `drwxrwx--- 2 alice netsec ... /opt/project`, confirming user `alice` and group `netsec` ownership. |
| **Missing Argument Handling (`./safe_copy.sh /etc/hosts`)** | Displayed `Error: Two arguments required.` and usage instructions instead of failing unexpectedly. |
| **Attribute-Preserving Copy (`cp -a`)** | Copied `/etc/hosts` to `/tmp/hosts_backup` while preserving exact modification timestamps and permissions. |

## Result
User/group ownership assignment on `/opt/project` and defensive Bash scripting using `cp -a` were implemented and verified successfully.

## Conclusion
Practical skills were developed in configuring collaborative group ownership and writing resilient shell scripts with input validation and attribute preservation.