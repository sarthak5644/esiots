# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 02 — Text Editors (`vi`/`nano`), Log Filtering (`grep`, `sort`, `awk`), System Tuning (`tuned-adm`) & Service Status (`systemctl`)**

---

## Aim
To create and edit structured log files using command-line text editors (`nano`/`vi`), filter, sort, and extract columns using `grep`, `sort`, and `awk`, manage system performance profiles via `tuned-adm`, and verify the operational status of the `sshd` daemon using `systemctl`.

## Tools Used
* **Operating System:** Linux Virtual Machine (Kali Linux / CentOS Stream) on Oracle VM VirtualBox
* **Command-Line Text Editors:** `nano` and `vi`/`vim`
* **Text Processing Utilities:** `grep`, `sort`, `awk`
* **System Tuning & Service Management:** `tuned-adm`, `systemctl`

## Theory
* **Text Editors (`nano` & `vi`):** `nano` is a modeless editor (`Ctrl+O` to save, `Ctrl+X` to exit), whereas `vi`/`vim` uses Command Mode, Insert Mode (`i`), and Last-Line Mode (`:wq` to save and quit).
* **Log Filtering & Column Processing:**
  * `grep` filters lines matching a specified string or regular expression pattern.
  * `sort` arranges text lines alphabetically or numerically.
  * `awk` splits each input line into whitespace-delimited fields (`$1`, `$2`, `$3`, ...) for structured column extraction.
* **Performance Tuning (`tuned-adm`) & Service Control (`systemctl`):** `tuned` dynamically adjusts kernel and system parameters using predefined profiles (such as `balanced` or `throughput-performance`). `systemctl status` queries `systemd` to inspect whether background services like `sshd` are active and enabled.

---

## Procedure

### Task 1: Log Creation and Text Processing (`nano`/`vi`, `grep`, `sort`, `awk`)

1. **Create `system.log` containing 10 lines of sample log data using `nano` (or `vi`):**
   ```bash
   nano system.log
   ```
   Enter the following 10 log entries, then save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in `nano`; or `Esc`, `:wq`, `Enter` in `vi`):
   ```text
   2026-12-02 08:15:10 INFO User admin logged in
   2026-12-02 08:17:22 ERROR Failed password for root
   2026-12-02 08:19:05 WARN Disk usage reached 85%
   2026-12-02 08:21:44 INFO Cron job backup completed
   2026-12-02 08:25:01 ERROR Connection timed out to database
   2026-12-02 08:30:12 INFO Service sshd reloaded
   2026-12-02 08:33:50 WARN High memory consumption detected
   2026-12-02 08:40:19 INFO User sec_admin logged out
   2026-12-02 08:45:00 ERROR Permission denied on /etc/shadow
   2026-12-02 08:50:33 INFO System health check passed
   ```

2. **Search for a specific keyword (`ERROR`) using `grep`:**
   ```bash
   grep "ERROR" system.log
   ```

3. **Sort the file contents alphabetically:**
   ```bash
   sort system.log
   ```

4. **Extract the first column (date field) using `awk`:**
   ```bash
   awk '{print $1}' system.log
   ```

---

### Task 2: System Tuning Profiles (`tuned-adm`) and `sshd` Service Verification

1. **Check the currently active `tuned` profile:**
   ```bash
   tuned-adm active
   ```

2. **View the recommended `tuned` profile for the system:**
   ```bash
   tuned-adm recommend
   ```

3. **Switch to the `balanced` profile and verify the change:**
   ```bash
   sudo tuned-adm profile balanced
   tuned-adm active
   ```

4. **Verify the status of the `sshd` service:**
   ```bash
   systemctl status sshd
   ```
   *(Note: On Debian/Kali/Ubuntu systems, use `systemctl status ssh` if the unit is named `ssh.service`.)*

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Keyword Search (`grep "ERROR"`)** | Isolated the 3 `ERROR` log lines (`Failed password`, `Connection timed out`, `Permission denied`). |
| **Alphabetical Sorting (`sort`)** | Arranged all 10 log lines in ascending chronological/alphabetical order. |
| **Column Extraction (`awk '{print $1}'`)** | Extracted and displayed only the first whitespace-separated field (date `2026-12-02`) for each record. |
| **Profile Tuning (`tuned-adm`)** | Displayed the initial active profile, reported the recommended profile, and confirmed `Current active profile: balanced` after switching. |
| **Service Verification (`systemctl status`)** | Confirmed `sshd.service` (`OpenSSH server daemon`) is `loaded` and `active (running)`. |

## Result
Text file creation (`nano`/`vi`), keyword searching (`grep`), sorting (`sort`), column extraction (`awk`), performance profile switching (`tuned-adm`), and `sshd` daemon verification (`systemctl`) were executed successfully.

## Conclusion
Practical proficiency was acquired in automated text/log parsing pipelines, dynamic kernel performance profile tuning with `tuned-adm`, and service state auditing via `systemctl`.