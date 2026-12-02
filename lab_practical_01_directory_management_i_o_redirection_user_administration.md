# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 01 — Directory Structure, I/O Redirection, and User & Group Management**

---

## Aim
To create hierarchical directory structures, manage standard input/output/error redirection (`>`, `>>`, `2>`), and perform Linux user and supplementary group administration (`useradd`, `passwd`, `groupadd`, `usermod`, `id`, `groups`).

## Tools Used
* **Operating System:** Linux Virtual Machine (Kali Linux / CentOS Stream) on Oracle VM VirtualBox
* **Directory & File Utilities:** `mkdir`, `touch`, `ls`, `date`, `cat`
* **I/O Redirection Operators:** `>` (stdout overwrite), `>>` (stdout append), `2>` (stderr redirect)
* **User & Group Management Tools:** `useradd`, `passwd`, `groupadd`, `usermod`, `id`, `groups`

## Theory
* **Directory Hierarchy (`mkdir -p`):** The `-p` (parents) flag creates parent directories as needed without throwing an error if intermediate directories already exist.
* **Standard Streams & I/O Redirection:** Every Linux process uses three default file descriptors: Standard Input (`stdin` - `0`), Standard Output (`stdout` - `1`), and Standard Error (`stderr` - `2`).
  * `>` redirects `stdout` to a file, creating or overwriting it.
  * `>>` appends `stdout` to the end of an existing file without truncating prior content.
  * `2>` captures `stderr` messages (such as command errors) into a separate log file.
* **User & Group Administration:** `useradd -m` creates a new user account along with its home directory under `/home/`. `groupadd` defines a new group in `/etc/group`, and `usermod -aG` appends a user to supplementary groups without removing existing group memberships.

---

## Procedure

### Task 1: Directory Structure and I/O Redirection

1. **Create the directory structure `/tmp/lab_exam/docs`:**
   ```bash
   mkdir -p /tmp/lab_exam/docs
   ```

2. **Create two files inside `/tmp/lab_exam/docs`:**
   ```bash
   touch /tmp/lab_exam/docs/file1.txt /tmp/lab_exam/docs/file2.txt
   ```

3. **Redirect the output of `ls -la` into `output.log`:**
   ```bash
   ls -la /tmp/lab_exam/docs > /tmp/lab_exam/output.log
   ```

4. **Append the current system date to `output.log`:**
   ```bash
   date >> /tmp/lab_exam/output.log
   ```

5. **Redirect an intentional directory-listing error to `error.log`:**
   ```bash
   ls /tmp/lab_exam/non_existent_dir 2> /tmp/lab_exam/error.log
   ```

6. **Verify the contents of both log files:**
   ```bash
   cat /tmp/lab_exam/output.log
   cat /tmp/lab_exam/error.log
   ```

---

### Task 2: User and Group Management

1. **Create the user `sec_admin` with a home directory:**
   ```bash
   sudo useradd -m sec_admin
   ```

2. **Set a login password for `sec_admin`:**
   ```bash
   sudo passwd sec_admin
   ```

3. **Create the new group `audit_team`:**
   ```bash
   sudo groupadd audit_team
   ```

4. **Add `sec_admin` to `audit_team` as a supplementary group:**
   ```bash
   sudo usermod -aG audit_team sec_admin
   ```

5. **Verify user UID, GID, and group memberships using `id` and `groups`:**
   ```bash
   id sec_admin
   groups sec_admin
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **Directory & File Creation (`mkdir -p`, `touch`)** | Created `/tmp/lab_exam/docs` along with `file1.txt` and `file2.txt`. |
| **Output Redirection & Appending (`>`, `>>`)** | `cat /tmp/lab_exam/output.log` displayed the detailed `ls -la` directory listing followed by the system timestamp on the final line. |
| **Error Redirection (`2>`)** | `cat /tmp/lab_exam/error.log` captured `ls: cannot access '/tmp/lab_exam/non_existent_dir': No such file or directory` without printing it to the terminal. |
| **User & Group Verification (`id`, `groups`)** | Confirmed creation of `/home/sec_admin` and verified `sec_admin` belongs to both primary group `sec_admin` and supplementary group `audit_team`. |

## Result
Directory hierarchy creation, standard output/error redirection (`>`, `>>`, `2>`), and Linux user/group administration (`useradd`, `passwd`, `groupadd`, `usermod`) were executed and verified successfully.

## Conclusion
Practical proficiency was gained in managing Linux file descriptor redirection for logging and error capture, as well as configuring user accounts and supplementary group permissions.