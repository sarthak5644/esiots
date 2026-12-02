# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 14 (SLIP NO. 14) — SSH Daemon & SFTP File Transfer (`sshd`, `sftp`) & Anacron Configuration Verification (`anacron -T`)**

---

## Aim
To start and enable the `sshd` daemon, connect via `sftp` to upload and download files cleanly, and inspect `/etc/anacrontab` and validate its syntax using `anacron -T`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **SSH & SFTP Utilities:** `systemctl` (`sshd`), `sftp`, `put`, `get`
* **Anacron Utilities:** `cat`, `/etc/anacrontab`, `anacron -T`

## Theory
* **SSH File Transfer Protocol (`sftp`):** `sftp` provides encrypted interactive file transfer over the SSH protocol (TCP port `22`). Key interactive commands include `put` (upload local file to remote), `get` (download remote file to local), `ls` / `lls` (list remote/local files), and `bye` or `exit`.
* **Anacron (`/etc/anacrontab`):** Unlike `cron`, `anacron` runs periodic jobs (daily, weekly, monthly) even if the system was powered off when the job was scheduled. `anacron -T` parses `/etc/anacrontab` and checks for syntax errors without executing any jobs.

---

## Procedure

### Task 1: Start `sshd` and Perform SFTP Upload and Download

1. **Start and enable the `sshd` service:**
   ```bash
   sudo systemctl enable --now sshd 2>/dev/null || sudo systemctl enable --now ssh
   systemctl status sshd --no-pager 2>/dev/null || systemctl status ssh --no-pager
   ```

2. **Prepare sample local and remote test files:**
   ```bash
   echo "Local upload file content" > /tmp/local_upload.txt
   echo "Remote download file content" > /tmp/remote_download.txt
   ```

3. **Connect to `localhost` via `sftp` (replace `$USER` with a valid non-root or permitted SSH user):**
   ```bash
   sftp $USER@localhost
   ```
   Inside the `sftp>` prompt, execute the upload, download, and exit commands:
   ```sftp
   lcd /tmp
   cd /tmp
   put local_upload.txt uploaded_copy.txt
   get remote_download.txt downloaded_copy.txt
   ls -l *copy.txt
   bye
   ```

4. **Verify the transferred files in `/tmp`:**
   ```bash
   ls -l /tmp/uploaded_copy.txt /tmp/downloaded_copy.txt
   ```

---

### Task 2: Inspect `/etc/anacrontab` and Verify Syntax (`anacron -T`)

1. **Inspect the contents of `/etc/anacrontab`:**
   ```bash
   cat /etc/anacrontab
   ```

2. **Test `/etc/anacrontab` configuration syntax using `anacron -T`:**
   ```bash
   sudo anacron -T
   echo "Exit status: $?"
   ```
   *(Note: `anacron -T` produces no output and returns exit code `0` when the configuration syntax is valid.)*

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **SSH Daemon (`systemctl enable --now sshd`)** | Activated and enabled `sshd.service` on TCP port `22`. |
| **SFTP Transfer (`put`, `get`, `bye`)** | Uploaded `local_upload.txt` as `uploaded_copy.txt`, downloaded `remote_download.txt` as `downloaded_copy.txt`, and closed the session cleanly. |
| **Anacron Syntax Check (`anacron -T`)** | Inspected `period`, `delay`, `job-identifier`, and `command` fields in `/etc/anacrontab`; `anacron -T` returned exit status `0` confirming valid syntax. |

## Result
Encrypted file transfers over `sftp` and syntax validation of `/etc/anacrontab` using `anacron -T` were executed and verified successfully.

## Conclusion
Practical proficiency was gained in managing OpenSSH file transfers and validating periodic job scheduler configuration files.