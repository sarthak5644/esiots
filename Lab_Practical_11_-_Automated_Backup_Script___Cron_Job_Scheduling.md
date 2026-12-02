# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 11 (SLIP NO. 11) — Automated Timestamped Backup Script (`tar`, `date`) & Recurring Cron Scheduling (`crontab`)**

---

## Aim
To write an automated Bash backup script that compresses `/home` into `/backup/home_YYYYMMDD.tar.gz` using dynamic date formatting, and to schedule a recurring daily cron job at 9:00 AM using `crontab -e` and verify it with `crontab -l`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Backup & Scripting Utilities:** `bash`, `tar`, `gzip`, `date`, `mkdir`, `chmod`
* **Cron Scheduling Utilities:** `crontab`, `systemctl` (`crond` / `cron`)

## Theory
* **Dynamic Date Formatting (`date +%Y%m%d`):** Command substitution `$(date +%Y%m%d)` generates a compact ISO-style date string (e.g., `20261202`), ensuring daily backup archives have unique filenames and never overwrite previous backups.
* **Cron Job Scheduling (`crontab`):** `crond` executes recurring background jobs defined in user crontabs. Each crontab entry follows the 5-field time format:
  `minute (0-59)  hour (0-23)  day-of-month (1-31)  month (1-12)  day-of-week (0-7)  <command>`  
  Thus, `0 9 * * *` triggers execution every day at `09:00 AM`.

---

## Procedure

### Task 1: Automated `/home` Backup Bash Script with Dynamic Date

1. **Create the backup script `/usr/local/bin/backup_home.sh`:**
   ```bash
   sudo tee /usr/local/bin/backup_home.sh << 'EOF'
   #!/bin/bash

   BACKUP_DIR="/backup"
   DATE_TAG=$(date +%Y%m%d)
   ARCHIVE_PATH="${BACKUP_DIR}/home_${DATE_TAG}.tar.gz"

   # Ensure /backup directory exists
   mkdir -p "$BACKUP_DIR"

   # Compress /home into /backup/home_YYYYMMDD.tar.gz
   tar -czf "$ARCHIVE_PATH" /home 2>/dev/null

   if [ $? -eq 0 ]; then
       echo "Backup completed successfully: $ARCHIVE_PATH"
   else
       echo "Backup failed!" >&2
       exit 1
   fi
   EOF
   ```

2. **Make the script executable and run a manual test:**
   ```bash
   sudo chmod +x /usr/local/bin/backup_home.sh
   sudo /usr/local/bin/backup_home.sh
   ls -lh /backup/
   ```

---

### Task 2: Schedule a Daily 9:00 AM Cron Job (`crontab -e` / `crontab -l`)

1. **Ensure the cron daemon is active:**
   ```bash
   sudo systemctl enable --now crond 2>/dev/null || sudo systemctl enable --now cron
   ```

2. **Open the root crontab editor (`crontab -e`):**
   ```bash
   sudo crontab -e
   ```
   Add the following line to run the backup script every day at **9:00 AM**:
   ```cron
   0 9 * * * /usr/local/bin/backup_home.sh
   ```
   Save and exit the editor.

3. **Verify the scheduled cron entry using `crontab -l`:**
   ```bash
   sudo crontab -l
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Dynamic Archive Creation (`backup_home.sh`)** | Created `/backup/home_20261202.tar.gz` (matching the current `YYYYMMDD` date) containing compressed `/home` user directories. |
| **Crontab Entry Verification (`crontab -l`)** | Displayed `0 9 * * * /usr/local/bin/backup_home.sh` confirming daily scheduling at 09:00 AM. |

## Result
Automated timestamped backup scripting using `tar` and `date`, along with recurring daily `cron` scheduling and verification, were executed successfully.

## Conclusion
Practical proficiency was gained in automating system backups with dynamic filenames and scheduling unattended maintenance tasks via `crontab`.