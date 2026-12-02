# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 03 — Hard Links, Symbolic (Soft) Links, Inode Verification & System Performance Monitoring (`sysstat`, `sar`, `free`)**

---

## Aim
To create and compare Hard Links and Symbolic (Soft) Links using `ln` and `ln -s`, inspect inode behavior before and after source file deletion (`ls -li`), verify `sysstat` utilities, monitor real-time CPU utilization using `sar`, and inspect human-readable RAM and swap usage using `free -h`.

## Tools Used
* **Operating System:** Linux Virtual Machine (Kali Linux / CentOS Stream) on Oracle VM VirtualBox
* **File Linking & Inode Inspection:** `ln`, `ln -s`, `ls -li`, `rm`, `cat`
* **Performance & Memory Monitoring:** `sysstat` (`sar`, `iostat`, `mpstat`, `pidstat`), `free`, `dpkg`/`rpm`

## Theory
* **Hard Links vs. Symbolic (Soft) Links:**
  * A **Hard Link (`ln`)** creates an additional directory entry pointing directly to the **exact same inode** and underlying data blocks on disk. Removing the original filename decrements the inode link count, and the data remains accessible through the hard link until the link count reaches zero.
  * A **Symbolic/Soft Link (`ln -s`)** creates a special pointer file with its **own distinct inode** that references the target's pathname. If the original file is deleted, the symlink becomes broken (dangling).
* **System Performance Monitoring (`sysstat` & `free`):**
  * The `sysstat` package provides performance monitoring utilities including `sar` (System Activity Reporter), `iostat`, `mpstat`, and `pidstat`. Running `sar 1 5` samples CPU metrics (`%user`, `%system`, `%iowait`, `%idle`) across 5 intervals of 1 second each.
  * `free -h` displays total, used, free, buffer/cache, and available physical RAM and swap memory in human-readable binary units (`Mi`, `Gi`).

---

## Procedure

### Task 1: Hard Links, Symbolic Links, and Inode Behavior

1. **Create the original file `policy.txt`:**
   ```bash
   echo "Confidential Security Policy v1.0" > policy.txt
   ```

2. **Create both a hard link and a soft (symbolic) link to `policy.txt`:**
   ```bash
   ln policy.txt policy_hard.txt
   ln -s policy.txt policy_soft.txt
   ```

3. **Verify inode numbers and link counts using `ls -li`:**
   ```bash
   ls -li policy.txt policy_hard.txt policy_soft.txt
   ```

4. **Delete the original file `policy.txt`:**
   ```bash
   rm policy.txt
   ```

5. **Demonstrate the behavior of both links after source deletion:**
   ```bash
   cat policy_hard.txt
   cat policy_soft.txt
   ```

---

### Task 2: `sysstat` Utilities, Real-Time CPU Monitoring (`sar`), and Memory Usage (`free`)

1. **Check installed `sysstat` utilities (install if missing):**
   * *On Kali Linux / Debian / Ubuntu:*
     ```bash
     dpkg -l sysstat || (sudo apt update && sudo apt install -y sysstat)
     dpkg -L sysstat | grep bin/
     ```
   * *On RHEL / Rocky / CentOS Stream:*
     ```bash
     rpm -q sysstat || sudo dnf install -y sysstat
     rpm -ql sysstat | grep bin/
     ```

2. **Monitor real-time CPU utilization for 5 intervals of 1 second using `sar`:**
   ```bash
   sar 1 5
   ```

3. **Display human-readable RAM and swap usage:**
   ```bash
   free -h
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Inode Comparison (`ls -li`)** | `policy.txt` and `policy_hard.txt` shared the exact same inode number with a link count of `2`, whereas `policy_soft.txt` had a separate inode number and permissions starting with `l`. |
| **Post-Deletion Hard Link (`cat policy_hard.txt`)** | Printed `Confidential Security Policy v1.0` successfully because the underlying inode and data blocks persisted. |
| **Post-Deletion Soft Link (`cat policy_soft.txt`)** | Returned `No such file or directory`, confirming the symbolic link became broken/dangling once `policy.txt` was removed. |
| **`sysstat` Utilities Check** | Listed installed monitoring binaries (`sar`, `iostat`, `mpstat`, `pidstat`, `sadf`, `cifsiostat`, `tapestat`). |
| **Real-Time CPU Monitoring (`sar 1 5`)** | Displayed 5 consecutive 1-second CPU utilization samples (`%user`, `%nice`, `%system`, `%iowait`, `%steal`, `%idle`) followed by the overall average. |
| **Memory & Swap Report (`free -h`)** | Displayed physical `Mem` and `Swap` totals, used, free, `buff/cache`, and `available` memory in `Gi`/`Mi`. |

## Result
Hard and symbolic link creation, inode verification, post-deletion link testing, `sysstat` utility verification, real-time `sar` CPU sampling, and `free -h` memory reporting were executed and verified successfully.

## Conclusion
Practical understanding was achieved regarding Linux filesystem inode mechanics for hard versus symbolic links, as well as real-time CPU and memory resource profiling using `sysstat` (`sar`) and `free`.