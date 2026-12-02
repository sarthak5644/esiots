# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 07 (SLIP NO. 07) — One-Time Task Scheduling (`at`, `atq`) & Host Firewall Configuration (`firewall-cmd`)**

---

## Aim
To schedule a deferred one-time command using the `at` daemon and inspect the pending job queue using `atq`, and to configure `firewalld` to permanently permit `http` and `ssh` services, reload rules, and list active firewall policies.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **Job Scheduling Utilities:** `at`, `atq`, `systemctl` (`atd`)
* **Firewall Management Utilities:** `firewall-cmd`, `systemctl` (`firewalld`)

## Theory
* **One-Time Scheduling (`at` & `atd`):** Unlike `cron`, which runs recurring tasks, the `at` utility schedules a command or script to execute once at a specified future time (e.g., `now + 2 minutes`). Pending jobs are managed by the `atd` service and viewed using `atq`.
* **Dynamic Firewall Management (`firewalld`):** `firewalld` manages `nftables`/`iptables` rules dynamically using network zones (such as `public`). Passing `--permanent` writes rules to persistent configuration files so they survive reboots and reloads, while `--reload` applies permanent rules to the active runtime firewall without dropping existing connections.

---

## Procedure

### Task 1: Schedule a One-Time Job Using `at` and Verify with `atq`

1. **Ensure the `at` package is installed and the `atd` service is running:**
   ```bash
   sudo dnf install -y at
   sudo systemctl enable --now atd
   ```

2. **Schedule a job to write `"Exam In Progress"` to `/tmp/exam_status.txt` after 2 minutes:**
   ```bash
   echo 'echo "Exam In Progress" > /tmp/exam_status.txt' | at now + 2 minutes
   ```

3. **Verify the pending job in the queue using `atq`:**
   ```bash
   atq
   ```

4. **After 2 minutes have elapsed, confirm the output file was created:**
   ```bash
   cat /tmp/exam_status.txt
   ```

---

### Task 2: Configure `firewalld` to Permanently Allow `http` and `ssh`

1. **Ensure `firewalld` is active and running:**
   ```bash
   sudo systemctl enable --now firewalld
   ```

2. **Permanently add `http` and `ssh` services to the default zone:**
   ```bash
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --permanent --add-service=ssh
   ```

3. **Reload `firewalld` to apply the permanent changes to the runtime configuration:**
   ```bash
   sudo firewall-cmd --reload
   ```

4. **Display all active firewall rules and allowed services:**
   ```bash
   sudo firewall-cmd --list-all
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Job Scheduling (`at now + 2 minutes`)** | Returned `job <ID> at <timestamp>` confirming submission to `atd`. |
| **Queue Inspection (`atq`)** | Displayed the scheduled job ID, execution timestamp, queue `a`, and submitting username; after 2 minutes, `/tmp/exam_status.txt` contained `Exam In Progress`. |
| **Firewall Rule Addition (`firewall-cmd --permanent`)** | Returned `success` for both `http` and `ssh` services. |
| **Active Rule Verification (`firewall-cmd --list-all`)** | Listed `services: cockpit dhcpv6-client http ssh` under the active `public` zone after `--reload`. |

## Result
Deferred one-time task scheduling with `at`/`atq` and persistent host firewall configuration for `http` and `ssh` using `firewall-cmd` were executed and verified successfully.

## Conclusion
Practical skills were acquired in scheduling one-time administrative tasks with `atd` and configuring persistent network service access rules using `firewalld`.