# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 20 (SLIP NO. 20) — Apache (`httpd`) & Firewall Web Retrieval (`curl`) & Installed Kernel Package Inspection (`dnf`, `uname`)**

---

## Aim
To configure an Apache (`httpd`) web server and `firewalld` HTTP rule on a server VM and verify web page retrieval via `curl`, and to list installed packages using `dnf list installed`, filter for `kernel` packages using `grep`, and inspect running kernel details via `uname -a`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **Web Server & Firewall Utilities:** `httpd`, `systemctl`, `firewall-cmd`, `curl`, `ip -br addr`
* **Package & Kernel Inspection Utilities:** `dnf list installed`, `grep`, `uname -a`

## Theory
* **End-to-End Web Service Verification (`httpd` + `firewalld` + `curl`):** Hosting a web service requires both an active daemon (`httpd` bound to `0.0.0.0:80`) and an open host firewall rule (`firewall-cmd --add-service=http`). Querying the server's IPv4 address from a client VM (or local interface) using `curl http://<SERVER_IP>` verifies full network-layer and application-layer reachability.
* **Kernel Package & Version Auditing (`dnf` & `uname`):** `dnf list installed | grep kernel` enumerates all installed kernel images, core modules, headers, and tools. `uname -a` prints the active kernel name, hostname, kernel release version, build timestamp, and hardware architecture (`x86_64`).

---

## Procedure

### Task 1: Configure Apache (`httpd`) and Firewall Rule, and Verify via `curl`

1. **Install `httpd`, deploy an `index.html` page, and start the service:**
   ```bash
   sudo dnf install -y httpd
   echo "<h1>Lab 20: Apache Server Reachable</h1>" | sudo tee /var/www/html/index.html
   sudo systemctl enable --now httpd
   ```

2. **Configure `firewalld` to allow HTTP traffic and reload:**
   ```bash
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --reload
   ```

3. **Find the server VM's IP address and test retrieval using `curl` (from a client VM or local IP):**
   ```bash
   ip -br addr
   curl -i http://<SERVER_IP>
   ```

---

### Task 2: Filter Installed Kernel Packages (`dnf`, `grep`) and Display Kernel Details (`uname -a`)

1. **List all installed packages and filter for `kernel` packages using `grep`:**
   ```bash
   dnf list installed | grep kernel
   ```

2. **Display complete running system kernel details via `uname -a`:**
   ```bash
   uname -a
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Web Retrieval (`curl -i http://<SERVER_IP>`)** | Returned `HTTP/1.1 200 OK` along with `<h1>Lab 20: Apache Server Reachable</h1>`. |
| **Installed Kernel Packages (`dnf list installed \| grep kernel`)** | Listed installed packages such as `kernel`, `kernel-core`, `kernel-modules`, and `kernel-tools` along with their versions and repositories. |
| **System Kernel Details (`uname -a`)** | Displayed the active Linux kernel release string, build date, and `x86_64` CPU architecture. |

## Result
Apache (`httpd`) web server and firewall configuration with remote/local `curl` verification, along with `dnf` kernel package filtering and `uname -a` inspection, were completed successfully.

## Conclusion
Practical proficiency was gained in validating network-accessible web services across VM boundaries and auditing installed versus active Linux kernel versions.