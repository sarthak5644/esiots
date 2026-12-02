# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 12 (SLIP NO. 12) — Recursive File Search (`find`, `head`, `tail`) & Software Package Management (`dnf`)**

---

## Aim
To search `/etc` recursively for all `.conf` configuration files using `find`, redirect the output to `/tmp/conf_list.txt`, inspect the first 5 and last 5 lines, and search, inspect, install, and run `htop` using `dnf`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **File Search & Inspection Utilities:** `find`, `head`, `tail`, `wc -l`
* **Package Management & Monitoring Utilities:** `dnf` (`search`, `info`, `install`), `htop`

## Theory
* **Recursive File Search (`find`):** `find /etc -type f -name "*.conf"` traverses `/etc` and all subdirectories to locate regular files (`-type f`) matching the glob pattern `*.conf`. Redirecting (`>`) saves the file paths to `/tmp/conf_list.txt`, while `head -n 5` and `tail -n 5` display the top and bottom boundaries of the list.
* **DNF Package Manager (`dnf`):** `dnf` resolves dependencies and manages RPM repositories. `dnf search` queries package names/summaries, `dnf info` displays version, repository, and size details, and `dnf install -y` installs the software package non-interactively.

---

## Procedure

### Task 1: Search `/etc` for `.conf` Files and Inspect Boundaries

1. **Search `/etc` for all `.conf` files and redirect the list to `/tmp/conf_list.txt`:**
   ```bash
   sudo find /etc -type f -name "*.conf" > /tmp/conf_list.txt
   ```

2. **Display the first 5 lines of `/tmp/conf_list.txt`:**
   ```bash
   head -n 5 /tmp/conf_list.txt
   ```

3. **Display the last 5 lines of `/tmp/conf_list.txt`:**
   ```bash
   tail -n 5 /tmp/conf_list.txt
   ```

---

### Task 2: Search, Inspect, Install, and Run `htop` via `dnf`

1. **Enable EPEL repository (if required on RHEL/CentOS Stream) and search for `htop`:**
   ```bash
   sudo dnf install -y epel-release
   dnf search htop
   ```

2. **Inspect detailed package metadata for `htop`:**
   ```bash
   dnf info htop
   ```

3. **Install the `htop` package:**
   ```bash
   sudo dnf install -y htop
   ```

4. **Launch `htop` for an interactive process check (press `q` or `F10` to exit):**
   ```bash
   htop
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Configuration File Search (`find /etc -name "*.conf"`)** | Populated `/tmp/conf_list.txt` with all `.conf` paths found under `/etc`. |
| **Boundary Inspection (`head -n 5`, `tail -n 5`)** | Displayed the first 5 and last 5 configuration file paths cleanly. |
| **Package Search & Info (`dnf search`, `dnf info htop`)** | Located `htop.x86_64` in the EPEL repository and displayed its version, license (`GPLv2+`), size, and summary. |
| **Interactive Process Check (`htop`)** | Installed `htop` and launched the real-time color-coded CPU, memory, and process viewer. |

## Result
Recursive `.conf` file discovery using `find` with `head`/`tail` inspection and full `dnf` package lifecycle management (`search`, `info`, `install`) for `htop` were completed successfully.

## Conclusion
Practical proficiency was acquired in locating system configuration files with `find` and managing third-party administrative packages using `dnf`.