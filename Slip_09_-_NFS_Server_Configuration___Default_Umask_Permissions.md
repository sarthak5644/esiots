# LAB MANUAL – M.Tech Cyber Security
**Module:** Linux Administration & Virtualization  
**LAB NO. 09 (SLIP NO. 09) — Network File System (NFS) Server Export (`exportfs`) & File Creation Mask (`umask`)**

---

## Aim
To configure an NFS server exporting `/srv/nfs_share` with read/write permissions to a VM subnet along with required firewall rules, and to demonstrate default file and directory permissions when setting `umask` to `027`.

## Tools Used
* **Operating System:** Linux Virtual Machine (CentOS Stream / RHEL) on Oracle VM VirtualBox
* **NFS & Firewall Utilities:** `nfs-utils`, `exportfs`, `systemctl` (`nfs-server`), `firewall-cmd`
* **Permission Utilities:** `umask`, `mkdir`, `touch`, `ls -ld`

## Theory
* **Network File System (NFS):** NFS enables Linux systems to share directories across a network over TCP/UDP port `2049`. Shared directories and access options (such as `rw`, `sync`, `no_root_squash`) are defined in `/etc/exports` and activated via `exportfs -rav`. Clients require `nfs`, `rpc-bind`, and `mountd` services enabled in `firewalld`.
* **Default Permission Mask (`umask`):** `umask` subtracts permission bits from the system defaults (`666` for files, `777` for directories). With `umask 027`:
  * **New files:** `666 - 027 = 640` (`-rw-r-----`)
  * **New directories:** `777 - 027 = 750` (`drwxr-x---`)

---

## Procedure

### Task 1: Configure NFS Server Share `/srv/nfs_share` and Firewall Rules

1. **Install `nfs-utils` and create the shared directory:**
   ```bash
   sudo dnf install -y nfs-utils
   sudo mkdir -p /srv/nfs_share
   sudo chmod 777 /srv/nfs_share
   ```

2. **Configure `/etc/exports` to share `/srv/nfs_share` with read/write access to your VM subnet (e.g., `192.168.1.0/24`):**
   ```bash
   echo "/srv/nfs_share 192.168.1.0/24(rw,sync,no_root_squash)" | sudo tee -a /etc/exports
   ```

3. **Start and enable `nfs-server` and export the share:**
   ```bash
   sudo systemctl enable --now nfs-server
   sudo exportfs -rav
   sudo exportfs -v
   ```

4. **Configure `firewalld` to allow `nfs`, `rpc-bind`, and `mountd` services:**
   ```bash
   sudo firewall-cmd --permanent --add-service=nfs
   sudo firewall-cmd --permanent --add-service=rpc-bind
   sudo firewall-cmd --permanent --add-service=mountd
   sudo firewall-cmd --reload
   sudo firewall-cmd --list-services
   ```

---

### Task 2: Configure `umask 027` and Verify Resulting File/Directory Permissions

1. **Check the current `umask` and set it to `027`:**
   ```bash
   umask
   umask 027
   umask
   ```

2. **Create a new file and a new directory under `umask 027`:**
   ```bash
   touch /tmp/umask_file.txt
   mkdir /tmp/umask_dir
   ```

3. **Verify the resulting permissions using `ls -ld`:**
   ```bash
   ls -ld /tmp/umask_file.txt /tmp/umask_dir
   ```

---

## Observations

| Task / Utility | Observed Output & Behavior |
| :--- | :--- |
| **NFS Export (`exportfs -rav`, `exportfs -v`)** | Displayed `exporting 192.168.1.0/24:/srv/nfs_share` with `(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,no_root_squash)`. |
| **Firewall Configuration (`firewall-cmd`)** | Confirmed `nfs`, `rpc-bind`, and `mountd` were active in the firewall service list. |
| **File Permissions under `umask 027`** | `ls -ld /tmp/umask_file.txt` showed `-rw-r-----` (`640`). |
| **Directory Permissions under `umask 027`** | `ls -ld /tmp/umask_dir` showed `drwxr-x---` (`750`). |

## Result
NFS server export configuration with firewall rules and `umask 027` default permission verification were executed successfully.

## Conclusion
Practical skills were gained in provisioning networked storage exports over NFS and controlling default file/directory security masks with `umask`.