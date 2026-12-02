# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 13 (SLIP NO. 13) — Redirection Operators (`>`, `>>`, `2>&1`) & Temporary Static Routing (`ip route`)**

---

## Aim
To demonstrate the behavioral difference between overwrite (`>`) and append (`>>`) redirection operators combined with `2>&1` when capturing both valid and invalid `ls` outputs into a single file, and to add and verify a temporary static route to `192.168.50.0/24` using `ip route`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL / Kali Linux) on Oracle VM VirtualBox
* **Redirection & Inspection Utilities:** `ls`, `>`, `>>`, `2>&1`, `cat`
* **Network Routing Utilities:** `ip route`, `awk`

## Theory
* **Combined Output & Error Redirection (`>` vs `>>` with `2>&1`):**
  * `> file 2>&1` first points `stdout` (`1`) to `file` (truncating existing contents), and then redirects `stderr` (`2`) to the same destination as `stdout` (`&1`).
  * `>> file 2>&1` opens `file` in **append** mode for `stdout` and merges `stderr` (`2>&1`) into that appended stream so prior contents are preserved.
* **Temporary Static Routing (`ip route add`):** Adding a route with `ip route add 192.168.50.0/24 via <GATEWAY_IP>` inserts a runtime routing rule into the kernel FIB (Forwarding Information Base). Because it is not saved to NetworkManager profiles, it persists only until reboot or manual deletion (`ip route del`).

---

## Procedure

### Task 1: Demonstrate `>` vs `>>` with `2>&1` on Valid and Invalid `ls` Outputs

1. **Use `>` with `2>&1` to capture a valid `ls` output into `/tmp/combined.log` (overwriting any existing file):**
   ```bash
   ls -ld /etc/passwd > /tmp/combined.log 2>&1
   cat /tmp/combined.log
   ```

2. **Demonstrate that using `>` again overwrites the previous content:**
   ```bash
   ls -ld /tmp > /tmp/combined.log 2>&1
   cat /tmp/combined.log
   ```
   *(Notice `/etc/passwd` output was replaced by `/tmp`.)*

3. **Use `>>` with `2>&1` to append an invalid `ls` error alongside the valid output in `/tmp/combined.log`:**
   ```bash
   ls -ld /non_existent_path >> /tmp/combined.log 2>&1
   cat /tmp/combined.log
   ```
   *(Now both the valid `stdout` from step 2 and the `stderr` error message appear together in `/tmp/combined.log`.)*

---

### Task 2: Add a Temporary Static Route to `192.168.50.0/24` via Default Gateway

1. **Inspect the current routing table to identify your default gateway IP:**
   ```bash
   ip route
   ```

2. **Add a temporary static route for `192.168.50.0/24` via your default gateway (replace `<GATEWAY_IP>` or extract dynamically):**
   ```bash
   DEFAULT_GW=$(ip route | awk '/^default/ {print $3; exit}')
   sudo ip route add 192.168.50.0/24 via "$DEFAULT_GW"
   ```

3. **Verify the newly added static route in the routing table:**
   ```bash
   ip route
   ip route get 192.168.50.10
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Overwrite Redirection (`> ... 2>&1`)** | Truncated `/tmp/combined.log` and wrote only the latest command's output. |
| **Append Combined Redirection (`>> ... 2>&1`)** | Preserved `-drwxrwxrwt ... /tmp` on line 1 and appended `ls: cannot access '/non_existent_path': No such file or directory` on line 2. |
| **Static Route Addition (`ip route add`)** | Added `192.168.50.0/24 via <GATEWAY_IP> dev <interface>` to the active kernel routing table. |

## Result
Stream merging with `>` / `>>` and `2>&1` and runtime static route addition via `ip route` were executed and verified successfully.

## Conclusion
Practical understanding was achieved regarding shell file descriptor duplication (`2>&1`) and dynamic kernel routing manipulation using `iproute2`.