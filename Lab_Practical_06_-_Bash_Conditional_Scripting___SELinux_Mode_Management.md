# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 06 (SLIP NO. 06) — Bash Conditional Scripting (`if-else`, Positional Arguments) & SELinux Enforcement Management (`getenforce`, `setenforce`)**

---

## Aim
To write a Bash shell script that validates a directory path passed as a command-line argument and conditionally copies a test file into it, and to inspect and temporarily toggle SELinux enforcement modes using `getenforce`, `sestatus`, and `setenforce`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **Scripting & File Utilities:** `bash`, `nano`/`vi`, `chmod`, `cp`, `touch`
* **SELinux Management Utilities:** `getenforce`, `sestatus`, `setenforce`

## Theory
* **Bash Positional Parameters & Directory Tests:** Command-line arguments passed to a Bash script are accessed via `$1`, `$2`, etc. The `-z "$1"` test checks if an argument is empty, while `-d "$dir"` tests whether the specified path exists and is a directory.
* **Security-Enhanced Linux (SELinux):** SELinux enforces Mandatory Access Control (MAC) policies over processes and files. It operates in three modes:
  * **Enforcing (`1`):** SELinux security policy is enforced and unauthorized actions are blocked and logged.
  * **Permissive (`0`):** SELinux does not block actions, but logs policy violations that would have been denied.
  * **Disabled:** SELinux is completely turned off.  
  `setenforce 0` and `setenforce 1` switch between Permissive and Enforcing modes at runtime without rebooting.

---

## Procedure

### Task 1: Bash Script to Validate Directory Argument and Copy a Test File

1. **Create a sample test file to be copied:**
   ```bash
   echo "Sample test payload" > /tmp/sample_test.txt
   ```

2. **Create the script `copy_check.sh`:**
   ```bash
   cat << 'EOF' > copy_check.sh
   #!/bin/bash

   # Verify that a command-line argument was provided
   if [ -z "$1" ]; then
       echo "Usage: $0 <target_directory>"
       exit 1
   fi

   TARGET_DIR="$1"
   TEST_FILE="/tmp/sample_test.txt"

   # Check if the target directory exists
   if [ -d "$TARGET_DIR" ]; then
       cp "$TEST_FILE" "$TARGET_DIR/"
       echo "Success: '$TEST_FILE' copied to '$TARGET_DIR'."
   else
       echo "Error: Directory '$TARGET_DIR' does not exist."
       exit 1
   fi
   EOF
   ```

3. **Make the script executable:**
   ```bash
   chmod +x copy_check.sh
   ```

4. **Test the script with both an existing directory and a non-existent directory:**
   ```bash
   mkdir -p /tmp/valid_dir
   ./copy_check.sh /tmp/valid_dir
   ./copy_check.sh /tmp/missing_dir
   ```

---

### Task 2: Inspect and Toggle SELinux Enforcement Mode

1. **Check the current SELinux enforcement status:**
   ```bash
   getenforce
   sestatus
   ```

2. **Temporarily switch SELinux to Permissive mode (`0`):**
   ```bash
   sudo setenforce 0
   ```

3. **Verify that SELinux is now in Permissive mode:**
   ```bash
   getenforce
   ```

4. **Revert SELinux back to Enforcing mode (`1`) and verify:**
   ```bash
   sudo setenforce 1
   getenforce
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Valid Directory Execution (`./copy_check.sh /tmp/valid_dir`)** | Printed `Success: '/tmp/sample_test.txt' copied to '/tmp/valid_dir'.` and placed the file inside `/tmp/valid_dir`. |
| **Invalid Directory Execution (`./copy_check.sh /tmp/missing_dir`)** | Printed `Error: Directory '/tmp/missing_dir' does not exist.` and exited with status `1`. |
| **Initial SELinux Status (`getenforce`)** | Returned `Enforcing`. |
| **Temporary Mode Toggle (`setenforce 0` / `setenforce 1`)** | `getenforce` reported `Permissive` after `setenforce 0` and returned to `Enforcing` after `setenforce 1`. |

## Result
Conditional Bash scripting with command-line directory validation and runtime SELinux mode transitions (`getenforce`, `setenforce`) were implemented and verified successfully.

## Conclusion
Practical proficiency was achieved in writing defensive Bash scripts using positional parameters and file-test operators, as well as managing runtime SELinux enforcement states.