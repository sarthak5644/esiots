# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 18 (SLIP NO. 18) — Scheduled Reboot & Cancellation (`shutdown`) & POSIX ACL Addition/Removal (`setfacl`, `getfacl`)**

---

## Aim
To demonstrate system uptime inspection and scheduled reboot management (`shutdown -r +5` and `shutdown -c`), and to apply, verify, and remove a read-only (`r`) POSIX ACL entry on `/tmp/shared_doc.txt` for a specific user.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Power & Uptime Utilities:** `uptime`, `shutdown` (`-r`, `-c`)
* **ACL Management Utilities:** `touch`, `setfacl` (`-m`, `-x`), `getfacl`, `ls -l`

## Theory
* **Scheduled Power Management (`shutdown`):** `shutdown -r +5` schedules a system reboot 5 minutes in the future, broadcasts a warning message to logged-in terminals, and prevents new non-root logins during the final countdown. Running `shutdown -c` cancels a pending scheduled shutdown/reboot before the timer expires.
* **ACL Lifecycle (`setfacl -m` and `setfacl -x`):**
  * `setfacl -m u:<username>:r <file>` modifies/adds an ACL granting read-only (`r--`) access to `<username>`.
  * `setfacl -x u:<username> <file>` removes that specific user's extended ACL rule from the file.

---

## Procedure

### Task 1: Check Uptime, Schedule a Reboot in 5 Minutes, and Cancel It

1. **Check current system uptime and load averages:**
   ```bash
   uptime
   ```

2. **Schedule a system reboot in 5 minutes:**
   ```bash
   sudo shutdown -r +5 "Scheduled maintenance reboot in 5 minutes"
   ```

3. **Verify the scheduled shutdown status (if supported) and cancel it immediately:**
   ```bash
   sudo shutdown -c "Maintenance reboot cancelled"
   ```

---

### Task 2: Apply, Verify, and Remove a Read-Only ACL on `/tmp/shared_doc.txt`

1. **Create `/tmp/shared_doc.txt` and ensure a target user (e.g., `audit_user`) exists:**
   ```bash
   echo "Shared Security Guidelines" > /tmp/shared_doc.txt
   chmod 600 /tmp/shared_doc.txt
   sudo useradd audit_user 2>/dev/null || true
   ```

2. **Apply an ACL granting read-only (`r`) access to `audit_user`:**
   ```bash
   setfacl -m u:audit_user:r /tmp/shared_doc.txt
   ```

3. **Verify the applied ACL using `getfacl` and `ls -l`:**
   ```bash
   ls -l /tmp/shared_doc.txt
   getfacl /tmp/shared_doc.txt
   ```

4. **Remove the ACL entry for `audit_user` and verify removal:**
   ```bash
   setfacl -x u:audit_user /tmp/shared_doc.txt
   getfacl /tmp/shared_doc.txt
   ls -l /tmp/shared_doc.txt
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Uptime & Scheduled Reboot (`uptime`, `shutdown -r +5`)** | Displayed system uptime and scheduled reboot for `T+5` minutes (`Reboot scheduled for ... use 'shutdown -c' to cancel`). |
| **Reboot Cancellation (`shutdown -c`)** | Broadcasted cancellation notice and aborted the pending reboot. |
| **ACL Application (`setfacl -m u:audit_user:r`)** | `getfacl /tmp/shared_doc.txt` listed `user:audit_user:r--` and `ls -l` showed the `+` ACL indicator. |
| **ACL Removal (`setfacl -x u:audit_user`)** | Removed `user:audit_user:r--` from `getfacl` output and restored standard `-rw-------` permissions. |

## Result
Scheduled system reboot initiation/cancellation (`shutdown -r +5`, `shutdown -c`) and full POSIX ACL addition, inspection, and removal (`setfacl`, `getfacl`) were executed successfully.

## Conclusion
Practical proficiency was gained in safely managing scheduled system reboots and dynamically granting and revoking user-specific file ACLs.