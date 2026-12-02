# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 05 (SLIP NO. 05) — Standard File Permissions (`chmod`), Access Control Lists (`setfacl`/`getfacl`) & RPM Queries (`rpm`)**

---

## Aim
To configure standard discretionary permissions (`750`) on a file, apply granular Access Control Lists (ACLs) to grant read/write permissions to a secondary user, and query, inspect, and verify installed `openssh` RPM packages.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **Permission & ACL Utilities:** `touch`, `chmod`, `ls -l`, `setfacl`, `getfacl`, `useradd`
* **Package Management Utilities:** `rpm` (`-qa`, `-qi`, `-ql`, `-V`)

## Theory
* **Standard Linux Permissions (`chmod 750`):** Permissions are divided into Owner (`u`), Group (`g`), and Others (`o`), where Read = `4`, Write = `2`, and Execute = `1`. Mode `750` (`rwxr-x---`) grants full access (`7`) to the owner, read/execute (`5`) to the group, and zero access (`0`) to others.
* **Access Control Lists (ACLs):** POSIX ACLs (`setfacl` and `getfacl`) extend standard permissions by allowing fine-grained read (`r`), write (`w`), and execute (`x`) rules for specific named users or groups without altering file ownership.
* **RPM Package Manager (`rpm`):** `rpm -qa` queries all installed packages, `rpm -qi` displays detailed metadata (version, architecture, build date, summary), `rpm -ql` lists all files installed by a package, and `rpm -V` verifies file integrity against the RPM database.

---

## Procedure

### Task 1: Configure Standard Permissions (`750`) and User ACLs on `report.txt`

1. **Create `report.txt` and ensure a secondary user (e.g., `sec_user`) exists:**
   ```bash
   echo "Confidential Audit Report" > report.txt
   sudo useradd sec_user 2>/dev/null || true
   ```

2. **Set permissions to `750` (owner: `rwx`, group: `r-x`, others: `---`):**
   ```bash
   chmod 750 report.txt
   ls -l report.txt
   ```

3. **Configure an ACL granting read and write (`rw`) access to `sec_user`:**
   ```bash
   setfacl -m u:sec_user:rw report.txt
   ```

4. **Verify standard permissions (`+` indicator) and detailed ACL entries:**
   ```bash
   ls -l report.txt
   getfacl report.txt
   ```

---

### Task 2: Query, Inspect, and Verify Installed `openssh` RPM Packages

1. **Query all installed RPM packages containing `openssh`:**
   ```bash
   rpm -qa | grep openssh
   ```

2. **Inspect detailed package information for `openssh-server` (or `openssh`):**
   ```bash
   rpm -qi openssh-server
   ```

3. **List all files installed by `openssh-server`:**
   ```bash
   rpm -ql openssh-server
   ```

4. **Verify the integrity of installed `openssh-server` files:**
   ```bash
   rpm -V openssh-server
   ```
   *(Note: Empty output from `rpm -V` indicates all files pass checksum, permission, and timestamp verification.)*

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Permission Assignment (`chmod 750`)** | `ls -l report.txt` initially displayed `-rwxr-x---`. |
| **ACL Configuration (`setfacl -m`, `getfacl`)** | `ls -l` showed `-rwxrwx---+` (with the `+` ACL flag), and `getfacl report.txt` displayed `user:sec_user:rw-`. |
| **RPM Query (`rpm -qa \| grep openssh`)** | Listed installed packages such as `openssh`, `openssh-clients`, and `openssh-server`. |
| **RPM Info & File Verification (`rpm -qi`, `-ql`, `-V`)** | Displayed package version, license, description, binary/config paths (`/usr/sbin/sshd`, `/etc/ssh/sshd_config`), and verified file integrity. |

## Result
Standard `750` file permissions, user-specific POSIX ACL rules (`setfacl`/`getfacl`), and `openssh` RPM package queries and verification were executed successfully.

## Conclusion
Practical proficiency was gained in combining traditional Linux permission modes with fine-grained ACLs and auditing installed software packages using `rpm`.