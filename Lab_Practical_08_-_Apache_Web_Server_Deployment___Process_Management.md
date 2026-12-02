# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 08 (SLIP NO. 08) — Apache (`httpd`) Web Server Deployment & CPU Process Monitoring/Termination (`ps`, `kill`)**

---

## Aim
To install and configure an Apache (`httpd`) web server hosting a custom `index.html` page, permit HTTP traffic through `firewalld`, verify web accessibility via `curl`, and inspect top CPU-consuming processes and terminate a background `sleep` process using its PID.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **Web Server & Firewall Tools:** `dnf`, `httpd`, `systemctl`, `firewall-cmd`, `curl`
* **Process Management Utilities:** `ps`, `head`, `sleep`, `kill`, `pgrep`

## Theory
* **Apache HTTP Server (`httpd`):** `httpd` serves static and dynamic web content over TCP port `80` (HTTP) and port `443` (HTTPS). By default on RHEL/CentOS systems, its document root is `/var/www/html/`.
* **Process Inspection & Signal Termination (`ps`, `kill`):** `ps aux --sort=-%cpu` lists all running processes sorted in descending order of CPU utilization (`-%cpu`). Background jobs launched with `&` can be terminated cleanly using `kill <PID>` (default `SIGTERM` signal `15`) or forcefully with `kill -9 <PID>` (`SIGKILL`).

---

## Procedure

### Task 1: Install and Configure Apache (`httpd`) Web Server

1. **Install the `httpd` package:**
   ```bash
   sudo dnf install -y httpd
   ```

2. **Create a custom `index.html` page inside `/var/www/html/`:**
   ```bash
   echo "<h1>M.Tech Cyber Security - Apache Web Server Active</h1>" | sudo tee /var/www/html/index.html
   ```

3. **Start and enable the `httpd` service:**
   ```bash
   sudo systemctl enable --now httpd
   systemctl status httpd --no-pager
   ```

4. **Configure `firewalld` to allow HTTP traffic and reload:**
   ```bash
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --reload
   ```

5. **Test web page accessibility using `curl`:**
   ```bash
   curl http://localhost
   ```

---

### Task 2: Inspect Top 10 CPU Processes and Terminate a Background `sleep` Process

1. **Display the top 10 CPU-consuming processes sorted in descending order:**
   ```bash
   ps aux --sort=-%cpu | head -n 11
   ```
   *(Note: `head -n 11` prints the column header row plus the top 10 processes.)*

2. **Start a background `sleep` process and note its Process ID (PID):**
   ```bash
   sleep 500 &
   ```

3. **Verify the PID of the running `sleep` process:**
   ```bash
   ps -ef | grep "[s]leep 500"
   ```

4. **Terminate the `sleep` process using its PID and confirm termination:**
   ```bash
   kill <PID>
   ps -ef | grep "[s]leep 500"
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Apache Service (`systemctl status httpd`)** | Confirmed `httpd.service` is `active (running)` and listening on port `80`. |
| **HTTP Accessibility (`curl http://localhost`)** | Returned `<h1>M.Tech Cyber Security - Apache Web Server Active</h1>`. |
| **Top CPU Processes (`ps aux --sort=-%cpu`)** | Displayed the header followed by the 10 processes with the highest `%CPU` consumption in descending order. |
| **Process Termination (`kill <PID>`)** | Terminated the background `sleep 500` process cleanly (`[1]+ Terminated sleep 500`). |

## Result
Apache (`httpd`) web server deployment with firewall configuration and `curl` verification, along with descending CPU process ranking and PID-based process termination, were executed successfully.

## Conclusion
Practical proficiency was developed in deploying and exposing Linux web services and monitoring/controlling active system processes using `ps` and `kill`.