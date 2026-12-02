# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 17 (SLIP NO. 17) — `vi` Text Editing, Standard Input Redirection (`<`) & Per-Minute `crond` Automation**

---

## Aim
To create a 5-line text file using the `vi` editor, display its contents using `cat` with standard input redirection (`<`), and enable `crond` to schedule a per-minute cron job that appends `uptime` output to `/tmp/uptime.log`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Editor & I/O Utilities:** `vi`, `cat`, `<` (stdin redirection)
* **Cron Automation Utilities:** `systemctl` (`crond` / `cron`), `crontab`, `uptime`, `sleep`

## Theory
* **`vi` Modal Editing & Input Redirection (`<`):** `vi` starts in Command Mode; pressing `i` enters Insert Mode to type text, and pressing `Esc` followed by `:wq` writes changes and quits. Running `cat < notes.txt` directs the shell to open `notes.txt` as file descriptor `0` (`stdin`) for `cat` rather than passing the filename as an argument.
* **Per-Minute Cron Execution (`* * * * *`):** Setting all five cron time fields to `*` instructs `crond` to trigger the command at the start of every minute. Using `>> /tmp/uptime.log` appends each `uptime` reading chronologically.

---

## Procedure

### Task 1: Create a 5-Line File in `vi` and Display via Input Redirection (`<`)

1. **Open `notes.txt` in `vi`:**
   ```bash
   vi notes.txt
   ```
   * Press `i` to enter **Insert Mode** and type 5 lines of text:
     ```text
     Line 1: M.Tech Cyber Security Lab
     Line 2: Linux Administration Module
     Line 3: Practising vi modal editor
     Line 4: Testing standard input redirection
     Line 5: End of sample file
     ```
   * Press `Esc`, type `:wq`, and press `Enter` to save and exit.

2. **Display the contents of `notes.txt` using `cat` with input redirection (`<`):**
   ```bash
   cat < notes.txt
   ```

---

### Task 2: Enable `crond` and Schedule a Per-Minute `uptime` Logger

1. **Enable and start the `crond` service:**
   ```bash
   sudo systemctl enable --now crond 2>/dev/null || sudo systemctl enable --now cron
   systemctl status crond --no-pager 2>/dev/null || systemctl status cron --no-pager
   ```

2. **Edit the crontab (`crontab -e`) to append `uptime` to `/tmp/uptime.log` every minute:**
   ```bash
   crontab -e
   ```
   Add the following entry, save, and exit:
   ```cron
   * * * * * /usr/bin/uptime >> /tmp/uptime.log
   ```

3. **Verify the crontab entry and wait ~65 seconds to confirm execution:**
   ```bash
   crontab -l
   sleep 65
   cat /tmp/uptime.log
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **`vi` Editing & Input Redirection (`cat < notes.txt`)** | Saved 5 lines in `notes.txt` via `:wq` and printed all 5 lines through `stdin` redirection (`<`). |
| **`crond` Service Status (`systemctl status crond`)** | Confirmed `crond.service` is `active (running)` and `enabled`. |
| **Per-Minute Cron Execution (`cat /tmp/uptime.log`)** | Appended live system uptime and load average entries to `/tmp/uptime.log` every minute. |

## Result
Modal file creation in `vi`, standard input redirection (`cat <`), and per-minute cron automation with `crond` were executed and verified successfully.

## Conclusion
Practical proficiency was gained in `vi` editor workflows, shell `stdin` redirection, and configuring recurring cron jobs.