# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 16 (SLIP NO. 16) — Lossless File Compression (`gzip`, `bzip2`) & System Resource Profiling (`vmstat`, `iostat`)**

---

## Aim
To perform full compression, integrity verification, and decompression cycles using `gzip` and `bzip2`, and to monitor virtual memory statistics (`vmstat`) and disk I/O statistics (`iostat`) across 5 intervals of 1 second each.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Compression Utilities:** `gzip`, `gunzip`, `bzip2`, `bunzip2`, `ls -lh`
* **Performance Monitoring Utilities:** `vmstat` (`procps-ng`), `iostat` (`sysstat`)

## Theory
* **`gzip` vs. `bzip2` Compression:**
  * `gzip` (DEFLATE algorithm) offers fast compression and decompression, producing `.gz` files. `gzip -t` tests archive integrity and `gzip -l` displays compression ratios; `gunzip` (or `gzip -d`) restores the original file.
  * `bzip2` (Burrows-Wheeler block-sorting algorithm) typically achieves higher compression ratios than `gzip` at slightly lower speed, producing `.bz2` files. `bzip2 -t` tests integrity and `bunzip2` (or `bzip2 -d`) decompresses the file.
* **System Telemetry (`vmstat` & `iostat`):**
  * `vmstat 1 5` reports process queue (`r`, `b`), memory (`swpd`, `free`, `buff`, `cache`), swap (`si`, `so`), I/O (`bi`, `bo`), interrupts (`in`, `cs`), and CPU usage every 1 second for 5 iterations.
  * `iostat 1 5` (from the `sysstat` package) reports CPU utilization and per-device storage throughput (`tps`, `kB_read/s`, `kB_wrtn/s`).

---

## Procedure

### Task 1: Compress, Verify, and Decompress Using `gzip` and `bzip2`

1. **Create a sample text file (`dataset.txt`) with repeatable text for compression:**
   ```bash
   for i in {1..500}; do echo "Line $i: M.Tech Cyber Security Linux Compression Test"; done > dataset.txt
   ls -lh dataset.txt
   ```

2. **Compress, verify, and decompress using `gzip`:**
   ```bash
   gzip dataset.txt
   ls -lh dataset.txt.gz
   gzip -t dataset.txt.gz && echo "gzip integrity verified"
   gzip -l dataset.txt.gz
   gunzip dataset.txt.gz
   ls -lh dataset.txt
   ```

3. **Repeat the compress, verify, and decompress cycle using `bzip2`:**
   ```bash
   bzip2 dataset.txt
   ls -lh dataset.txt.bz2
   bzip2 -t dataset.txt.bz2 && echo "bzip2 integrity verified"
   bunzip2 dataset.txt.bz2
   ls -lh dataset.txt
   ```

---

### Task 2: Monitor Virtual Memory (`vmstat`) and Disk I/O (`iostat`) for 5 Intervals of 1 Second

1. **Ensure `sysstat` is installed (provides `iostat`):**
   ```bash
   sudo dnf install -y sysstat 2>/dev/null || (sudo apt update && sudo apt install -y sysstat)
   ```

2. **Display virtual memory statistics for 5 intervals of 1 second:**
   ```bash
   vmstat 1 5
   ```

3. **Display disk I/O statistics for 5 intervals of 1 second:**
   ```bash
   iostat 1 5
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **`gzip` Cycle (`gzip`, `gzip -t`, `gunzip`)** | Compressed `dataset.txt` (`~26 KB`) down to `dataset.txt.gz` (`~1.5 KB`), verified integrity (`gzip -t` returned `0`), and restored `dataset.txt`. |
| **`bzip2` Cycle (`bzip2`, `bzip2 -t`, `bunzip2`)** | Compressed `dataset.txt` down to `dataset.txt.bz2` (`~1.1 KB`), verified integrity (`bzip2 -t`), and restored `dataset.txt`. |
| **Virtual Memory Profiling (`vmstat 1 5`)** | Printed 5 1-second snapshots detailing runnable processes, free/cached memory, swap activity, and CPU idle percentages. |
| **Disk I/O Profiling (`iostat 1 5`)** | Printed 5 1-second snapshots showing CPU load and per-disk read/write rates (`kB_read/s`, `kB_wrtn/s`). |

## Result
Lossless compression, integrity verification, and decompression cycles with `gzip` and `bzip2`, along with 5-interval real-time `vmstat` and `iostat` monitoring, were executed successfully.

## Conclusion
Practical proficiency was acquired in evaluating Linux compression utilities and profiling virtual memory and storage subsystem performance.