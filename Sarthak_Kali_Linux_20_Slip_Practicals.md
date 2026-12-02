# Kali Linux -- Linux System Administration Practical Exam (20 Slips)

**Prepared for:** Sarthak\
**Platform:** Kali Linux (Debian-based)\
**Coverage:** 20 slips / 40 practicals

> **Important:** The question set contains several RHEL/Rocky
> Linux-specific tasks (`dnf`, RPM, `httpd`, SELinux, `tuned`, `crond`).
> Kali is Debian-based, so the equivalent commands are used where
> possible. A few tasks cannot be reproduced exactly on a default Kali
> installation. Those limitations are clearly identified below.
>
> Run commands in a terminal. Commands beginning with `sudo` require
> your account to have sudo privileges. Use a VM snapshot before
> changing network settings. For NFS client/server tests, use two VMs on
> the same network.

------------------------------------------------------------------------

## 0. One-time exam workspace setup

Run this first. It creates a separate folder for each slip under
`~/sarthak/lab_exam`.

``` bash
mkdir -p "$HOME/sarthak/lab_exam"
for n in $(seq -w 1 20); do
    mkdir -p "$HOME/sarthak/lab_exam/slip$n"
done
cd "$HOME/sarthak/lab_exam"
pwd
find . -maxdepth 1 -type d | sort
```

### Install common Kali packages

``` bash
sudo apt update
sudo apt install -y vim nano tree acl attr sysstat at cron anacron \
  openssh-server openssh-client apache2 curl nfs-kernel-server nfs-common \
  firewalld bzip2 gzip tar htop iproute2 network-manager
```

Some packages may be unavailable in a particular Kali repository or
architecture. If `apt` reports that a package has no installation
candidate, skip that package and use the limitation note in the relevant
practical.

Enable commonly used services:

``` bash
sudo systemctl enable --now ssh
sudo systemctl enable --now cron
sudo systemctl enable --now NetworkManager
```

Check the machine:

``` bash
cat /etc/os-release
whoami
hostname
ip -br addr
systemctl --failed
```

------------------------------------------------------------------------

# SLIP NO. 01

## 1. Directory structure, files, output and error redirection

``` bash
cd "$HOME/sarthak/lab_exam/slip01"
sudo mkdir -p /tmp/lab_exam/docs
sudo touch /tmp/lab_exam/docs/file1.txt /tmp/lab_exam/docs/file2.txt
sudo ls -la /tmp/lab_exam/docs > /tmp/lab_exam/docs/log.txt
date | sudo tee -a /tmp/lab_exam/docs/log.txt
sudo ls -la /this_directory_does_not_exist 2> /tmp/lab_exam/docs/error.log
```

Verify:

``` bash
sudo cat /tmp/lab_exam/docs/log.txt
sudo cat /tmp/lab_exam/docs/error.log
sudo ls -la /tmp/lab_exam/docs
```

The last `ls` intentionally fails; its error is redirected to
`error.log`.

## 2. Create user and group; verify membership

``` bash
getent group audit_team >/dev/null || sudo groupadd audit_team
id sec_admin >/dev/null 2>&1 || sudo useradd -m -s /bin/bash sec_admin
sudo passwd sec_admin
sudo usermod -aG audit_team sec_admin
id sec_admin
groups sec_admin
getent group audit_team
```

Enter a password when prompted. The `getent` and `id` checks make the
creation commands safe to repeat.

------------------------------------------------------------------------

# SLIP NO. 02

## 1. Create 10 log lines; grep, sort and awk

``` bash
cd "$HOME/sarthak/lab_exam/slip02"
cat > sample.log <<'EOF'
INFO System started
ERROR Disk failure
WARNING High memory usage
INFO User logged in
ERROR Connection timeout
DEBUG Checking network
INFO Backup completed
WARNING CPU temperature high
ERROR Authentication failed
INFO System shutdown
EOF

cat sample.log
grep 'ERROR' sample.log
sort sample.log
awk '{print $1}' sample.log
```

## 2. Tuned profile and SSH service

Check whether `tuned-adm` is available:

``` bash
command -v tuned-adm
```

If available:

``` bash
sudo systemctl enable --now tuned
sudo tuned-adm active
sudo tuned-adm recommend
sudo tuned-adm list
```

If `balanced` appears in the available profiles:

``` bash
sudo tuned-adm profile balanced
sudo tuned-adm active
```

Check SSH (service name on Kali is `ssh`):

``` bash
sudo systemctl status ssh --no-pager
```

**Kali note:** `tuned` and its profiles are not guaranteed to be
available in Kali's repositories. Do not claim the profile was changed
if `tuned-adm` is unavailable or `balanced` is not listed. The SSH
service equivalent is `ssh`, not `sshd`.

------------------------------------------------------------------------

# SLIP NO. 03

## 1. Hard link and symbolic link; inode behaviour

``` bash
cd "$HOME/sarthak/lab_exam/slip03"
printf '%s\n' 'This is the Sarthak policy file.' > policy.txt
ln policy.txt policy_hard.txt
ln -s policy.txt policy_soft.txt
ls -li
```

Remove the original filename:

``` bash
rm policy.txt
```

Demonstrate the links:

``` bash
cat policy_hard.txt
ls -l policy_soft.txt
cat policy_soft.txt
```

Expected behaviour:

-   The hard link still contains the data because it refers to the same
    inode.
-   The symbolic link is dangling because its target pathname was
    removed.

## 2. CPU and memory monitoring

Install and enable sysstat:

``` bash
sudo apt install -y sysstat
```

On Kali/Debian, enable collection if the configuration file exists:

``` bash
if [ -f /etc/default/sysstat ]; then
    sudo sed -i 's/^ENABLED="false"/ENABLED="true"/' /etc/default/sysstat
fi
sudo systemctl enable --now sysstat
```

Run five CPU samples at one-second intervals:

``` bash
sar -u 1 5
```

Display RAM and swap:

``` bash
free -h
swapon --show
```

If `sar` reports that no data file exists, the live interval command
`sar -u 1 5` should still collect samples; check
`systemctl status sysstat` if it does not.

------------------------------------------------------------------------

# SLIP NO. 04

## 1. Archive and compress `/etc/ssh`, then extract

``` bash
cd "$HOME/sarthak/lab_exam/slip04"
sudo tar -czf /tmp/ssh_backup.tar.gz -C /etc ssh
sudo mkdir -p /tmp/ssh_backup
sudo tar -xzf /tmp/ssh_backup.tar.gz -C /tmp/ssh_backup
```

Verify:

``` bash
ls -lh /tmp/ssh_backup.tar.gz
sudo ls -la /tmp/ssh_backup/ssh
```

## 2. Configure a static IPv4 address using nmcli

**Warning:** Perform this from the VM console, not through an SSH
session. Use addresses that match your actual network. The values below
are examples only.

Inspect the active connection and device:

``` bash
nmcli device status
nmcli connection show --active
ip -4 route
```

Set the correct connection name and network values:

``` bash
CON="Wired connection 1"   # Replace with the exact connection name
STATIC_IP="192.168.1.150/24" # Replace with an unused address on your LAN
GATEWAY="192.168.1.1"       # Replace with your actual gateway
DNS="1.1.1.1 8.8.8.8"
```

Apply and activate:

``` bash
sudo nmcli connection modify "$CON" \
  ipv4.method manual \
  ipv4.addresses "$STATIC_IP" \
  ipv4.gateway "$GATEWAY" \
  ipv4.dns "$DNS"
sudo nmcli connection up "$CON"
```

Verify:

``` bash
ip -br addr
ip route
nmcli device show
```

If the connection name is not `Wired connection 1`, replace it with the
exact name shown by `nmcli connection show`.

------------------------------------------------------------------------

# SLIP NO. 05

## 1. Set mode 750 and grant a named user read/write ACL

``` bash
cd "$HOME/sarthak/lab_exam/slip05"
touch report.txt
chmod 750 report.txt
```

Create the secondary user if it does not already exist:

``` bash
id secondary_user >/dev/null 2>&1 || sudo useradd -m secondary_user
sudo setfacl -m u:secondary_user:rw report.txt
```

Verify:

``` bash
ls -l report.txt
getfacl report.txt
```

The ACL may cause `ls -l` to show a `+` after the permission bits. The
ACL's effective permissions are shown by `getfacl`.

## 2. Find and inspect installed OpenSSH packages

Kali uses Debian packages, not RPM. Use:

``` bash
dpkg -l 'openssh*'
apt show openssh-server
dpkg -L openssh-server
dpkg -s openssh-server
```

If the server package is not installed:

``` bash
sudo apt install -y openssh-server
```

**RHEL equivalent only:** `rpm -qa | grep openssh`,
`rpm -qi openssh-server`, and `rpm -ql openssh-server`.

------------------------------------------------------------------------

# SLIP NO. 06

## 1. Bash script: copy a test file if the directory exists

``` bash
cd "$HOME/sarthak/lab_exam/slip06"
printf '%s\n' 'Sarthak Linux practical test file' > test.txt
cat > copy_test.sh <<'EOF'
#!/bin/bash

if [ "$#" -ne 1 ]; then
    echo "Usage: $0 DIRECTORY"
    exit 1
fi

if [ -d "$1" ]; then
    cp -- test.txt "$1/"
    echo "File copied successfully to $1"
else
    echo "Error: Directory does not exist: $1"
    exit 1
fi
EOF

chmod +x copy_test.sh
./copy_test.sh /tmp
ls -l /tmp/test.txt
```

Test the error case:

``` bash
./copy_test.sh /directory_that_does_not_exist
```

## 2. SELinux status and enforcement mode

Check:

``` bash
command -v getenforce
```

If available:

``` bash
getenforce
sestatus
```

Only if SELinux is installed, enabled, and currently `Enforcing`,
temporarily switch and restore:

``` bash
sudo setenforce 0
getenforce
sudo setenforce 1
getenforce
```

**Kali note:** Kali normally uses AppArmor and does not enable SELinux
by default. If `getenforce` is missing or reports SELinux is disabled,
the requested Enforcing/Permissive demonstration cannot be performed on
this Kali installation. Do not present AppArmor commands as SELinux
commands.

------------------------------------------------------------------------

# SLIP NO. 07

## 1. Schedule a one-time `at` job for two minutes later

``` bash
sudo apt install -y at
sudo systemctl enable --now atd
echo 'echo "Exam In Progress" > /tmp/exam_status.txt' | at now + 2 minutes
atq
```

After two minutes:

``` bash
cat /tmp/exam_status.txt
```

If the job does not run, check:

``` bash
systemctl status atd --no-pager
```

## 2. Allow HTTP and SSH using firewalld

Check for firewall conflicts first:

``` bash
sudo systemctl status ufw --no-pager
sudo systemctl status firewalld --no-pager
```

If you choose to use firewalld, do not run UFW at the same time. Enable
firewalld:

``` bash
sudo systemctl enable --now firewalld
```

Add permanent services and reload:

``` bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

Verify:

``` bash
sudo firewall-cmd --list-all
```

If firewalld is unavailable or conflicts with the active firewall
manager, use the firewall manager configured by your lab administrator.
Do not disable a firewall remotely without console access.

------------------------------------------------------------------------

# SLIP NO. 08

## 1. Install Apache, host a page, allow HTTP and test with curl

Kali's Apache package and service are named `apache2`.

``` bash
sudo apt install -y apache2
sudo systemctl enable --now apache2
```

Create a custom page:

``` bash
sudo tee /var/www/html/index.html >/dev/null <<'EOF'
<!doctype html>
<html>
<head><title>Sarthak Linux Practical</title></head>
<body>
<h1>Welcome to Sarthak's Apache Web Server</h1>
<p>Apache is configured successfully.</p>
</body>
</html>
EOF
```

Restart and test:

``` bash
sudo systemctl restart apache2
curl -I http://127.0.0.1
curl http://127.0.0.1
```

If firewalld is active:

``` bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

## 2. Show top 10 CPU processes and terminate a background sleep process

``` bash
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -n 11
sleep 500 &
SLEEP_PID=$!
echo "Sleep PID: $SLEEP_PID"
ps -p "$SLEEP_PID"
kill "$SLEEP_PID"
ps -p "$SLEEP_PID" || echo "Sleep process terminated."
```

------------------------------------------------------------------------

# SLIP NO. 09

## 1. Configure an NFS server share

Install the server package:

``` bash
sudo apt install -y nfs-kernel-server
```

Create the share and sample file:

``` bash
sudo mkdir -p /srv/nfs_share
echo "Welcome to Sarthak NFS Server" | sudo tee /srv/nfs_share/server_test.txt
sudo chmod 0777 /srv/nfs_share
```

Find the VM subnet:

``` bash
ip -4 route
```

For example, if the actual VM subnet is `192.168.1.0/24`, add this
export:

``` bash
echo '/srv/nfs_share 192.168.1.0/24(rw,sync,no_subtree_check)' | sudo tee /etc/exports.d/sarthak.exports
```

**Replace the example subnet with the real subnet shown by
`ip -4 route`.** Do not use `0.0.0.0/0` for an exam share.

Apply and start:

``` bash
sudo exportfs -rav
sudo systemctl enable --now nfs-kernel-server
sudo exportfs -v
sudo systemctl status nfs-kernel-server --no-pager
```

If firewalld is active:

``` bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --permanent --add-service=mountd
sudo firewall-cmd --permanent --add-service=rpc-bind
sudo firewall-cmd --reload
```

## 2. Set umask 027 and verify new file/directory permissions

``` bash
cd "$HOME/sarthak/lab_exam/slip09"
umask 027
touch umask_file.txt
mkdir -p umask_directory
stat -c '%a %n' umask_file.txt umask_directory
```

Expected:

-   Regular file: `640` (`666 - 027`, with execute bits absent by
    default).
-   Directory: `750` (`777 - 027`).

------------------------------------------------------------------------

# SLIP NO. 10

## 1. Mount an NFS share from a client VM

On the **server VM**, find its IP:

``` bash
hostname -I
sudo exportfs -v
```

On the **client VM**:

``` bash
sudo apt install -y nfs-common
sudo mkdir -p /mnt/nfs_client
```

Replace `SERVER_IP` with the NFS server's actual IP:

``` bash
sudo mount -t nfs SERVER_IP:/srv/nfs_share /mnt/nfs_client
```

Create and verify a test file:

``` bash
echo "NFS client test by Sarthak" | sudo tee /mnt/nfs_client/client_test.txt
df -h /mnt/nfs_client
ls -l /mnt/nfs_client
cat /mnt/nfs_client/client_test.txt
```

Unmount when finished:

``` bash
sudo umount /mnt/nfs_client
```

If mounting fails, check server/client network connectivity, server
exports, NFS service status, and firewall rules.

## 2. Bash while loop: log memory five times, two seconds apart

``` bash
cd "$HOME/sarthak/lab_exam/slip10"
cat > memory_monitor.sh <<'EOF'
#!/bin/bash
count=1

while [ "$count" -le 5 ]; do
    echo "Memory reading $count - $(date)"
    free -h
    echo "-------------------------"
    count=$((count + 1))
    sleep 2
done
EOF

chmod +x memory_monitor.sh
./memory_monitor.sh
```

------------------------------------------------------------------------

# SLIP NO. 11

## 1. Create a dated compressed backup of `/home`

``` bash
cd "$HOME/sarthak/lab_exam/slip11"
sudo mkdir -p /backup
cat > backup.sh <<'EOF'
#!/bin/bash
set -e

DATE=$(date +%Y%m%d)
BACKUP_DIR="/backup"
BACKUP_FILE="$BACKUP_DIR/home_$DATE.tar.gz"

sudo mkdir -p "$BACKUP_DIR"
sudo tar -czf "$BACKUP_FILE" -C / home

echo "Backup created: $BACKUP_FILE"
EOF

chmod +x backup.sh
sudo ./backup.sh
sudo ls -lh /backup
```

## 2. Schedule a script daily at 9:00 AM

Create a script:

``` bash
cd "$HOME/sarthak/lab_exam/slip11"
cat > daily_task.sh <<'EOF'
#!/bin/bash
date >> "$HOME/sarthak/lab_exam/slip11/cron_log.txt"
EOF
chmod +x daily_task.sh
```

Find the absolute home path:

``` bash
echo "$HOME"
```

Edit your user's crontab:

``` bash
crontab -e
```

Add one line, replacing `/home/YOUR_USERNAME` with the actual path
printed by `echo "$HOME"`:

``` cron
0 9 * * * /home/YOUR_USERNAME/sarthak/lab_exam/slip11/daily_task.sh
```

Verify:

``` bash
crontab -l
systemctl status cron --no-pager
```

Cron uses the machine's configured timezone. A daily 9:00 AM job will
run at the next scheduled 9:00 AM, not immediately.

------------------------------------------------------------------------

# SLIP NO. 12

## 1. Find all `.conf` files under `/etc`

``` bash
cd "$HOME/sarthak/lab_exam/slip12"
sudo find /etc -type f -name '*.conf' 2>/dev/null > /tmp/conf_list.txt
head -n 5 /tmp/conf_list.txt
tail -n 5 /tmp/conf_list.txt
wc -l /tmp/conf_list.txt
```

## 2. Search for, inspect and install htop

``` bash
apt search htop
apt show htop
sudo apt install -y htop
htop
```

Press `q` to exit `htop`.

------------------------------------------------------------------------

# SLIP NO. 13

## 1. Demonstrate `>`, `>>`, and `2>&1`

``` bash
cd "$HOME/sarthak/lab_exam/slip13"
echo "First line" > output.txt
cat output.txt
echo "Second line" >> output.txt
cat output.txt
```

Capture both valid and invalid `ls` output in one file:

``` bash
ls /etc /directory_that_does_not_exist > combined.log 2>&1
cat combined.log
```

Explanation:

-   `>` writes standard output and overwrites an existing file.
-   `>>` appends standard output.
-   `2>` redirects standard error.
-   `2>&1` sends standard error to the same destination as standard
    output.

## 2. Add and verify a temporary static route

Inspect the current default gateway:

``` bash
ip route show default
```

Set the real gateway shown by that command:

``` bash
GATEWAY="192.168.1.1"  # Replace with your actual gateway
```

Add the route:

``` bash
sudo ip route add 192.168.50.0/24 via "$GATEWAY"
ip route show
```

Remove the route after the demonstration:

``` bash
sudo ip route del 192.168.50.0/24
```

The gateway must be reachable on one of the machine's connected
networks. The example gateway is not universal.

------------------------------------------------------------------------

# SLIP NO. 14

## 1. Start SSH and transfer a file using SFTP

``` bash
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```

Create a local file:

``` bash
cd "$HOME/sarthak/lab_exam/slip14"
echo "Sarthak SFTP practical" > upload.txt
```

Connect:

``` bash
sftp "$USER"@localhost
```

At the `sftp>` prompt, run:

``` text
pwd
ls
put upload.txt
get upload.txt downloaded.txt
ls
bye
```

Verify after exiting:

``` bash
ls -l downloaded.txt
cat downloaded.txt
```

If localhost authentication fails, check that the user has a password
and that the SSH service is running.

## 2. Inspect anacrontab and validate its syntax

``` bash
cat /etc/anacrontab
```

Install Anacron if needed:

``` bash
sudo apt install -y anacron
```

Validate:

``` bash
sudo anacron -T
```

------------------------------------------------------------------------

# SLIP NO. 15

## 1. Create users and group; set directory ownership

``` bash
getent group netsec >/dev/null || sudo groupadd netsec
id alice >/dev/null 2>&1 || sudo useradd -m alice
id bob >/dev/null 2>&1 || sudo useradd -m bob

sudo usermod -aG netsec alice
sudo usermod -aG netsec bob

sudo mkdir -p /opt/project
sudo chown alice:netsec /opt/project
```

Verify:

``` bash
ls -ld /opt/project
id alice
id bob
getent group netsec
```

Set passwords only if required by the practical:

``` bash
sudo passwd alice
sudo passwd bob
```

## 2. Bash script: copy source to destination using `cp -a`

``` bash
cd "$HOME/sarthak/lab_exam/slip15"
cat > copy_file.sh <<'EOF'
#!/bin/bash

if [ "$#" -ne 2 ]; then
    echo "Usage: $0 SOURCE DESTINATION"
    exit 1
fi

SOURCE="$1"
DESTINATION="$2"

if [ ! -e "$SOURCE" ]; then
    echo "Error: Source does not exist: $SOURCE"
    exit 1
fi

if [ -d "$DESTINATION" ]; then
    cp -a -- "$SOURCE" "$DESTINATION/"
else
    cp -a -- "$SOURCE" "$DESTINATION"
fi

echo "Copy completed successfully."
EOF

chmod +x copy_file.sh
echo "Sarthak copy test" > source.txt
./copy_file.sh source.txt destination.txt
cat destination.txt
```

Test missing arguments:

``` bash
./copy_file.sh
```

------------------------------------------------------------------------

# SLIP NO. 16

## 1. Compress and decompress using gzip and bzip2

``` bash
cd "$HOME/sarthak/lab_exam/slip16"
echo "Sarthak Linux compression practical" > sample.txt
```

Using gzip:

``` bash
gzip -k sample.txt
ls -lh sample.txt.gz
gzip -dk sample.txt.gz
```

Using bzip2:

``` bash
bzip2 -k sample.txt
ls -lh sample.txt.bz2
bzip2 -dk sample.txt.bz2
```

Verify:

``` bash
cat sample.txt
ls -lh
```

The `-k` option keeps the original compressed or uncompressed file.

## 2. Display virtual memory and disk I/O statistics

Install sysstat:

``` bash
sudo apt install -y sysstat
```

Run five one-second samples:

``` bash
vmstat 1 5
iostat 1 5
```

------------------------------------------------------------------------

# SLIP NO. 17

## 1. Create a five-line file using vi; display using input redirection

``` bash
cd "$HOME/sarthak/lab_exam/slip17"
vi myfile.txt
```

Press `i`, enter these five lines:

``` text
Linux Administration
User Management
File Management
Process Management
Network Management
```

Press `Esc`, type `:wq`, and press Enter.

Display using input redirection:

``` bash
cat < myfile.txt
```

## 2. Enable cron and append uptime every minute

``` bash
sudo systemctl enable --now cron
```

Edit the current user's crontab:

``` bash
crontab -e
```

Add:

``` cron
* * * * * /usr/bin/uptime >> /tmp/uptime.log 2>&1
```

Verify:

``` bash
crontab -l
systemctl status cron --no-pager
```

Wait at least one minute, then:

``` bash
cat /tmp/uptime.log
```

------------------------------------------------------------------------

# SLIP NO. 18

## 1. Check uptime; schedule and cancel reboot

``` bash
uptime
sudo shutdown -r +5
```

Cancel the scheduled reboot:

``` bash
sudo shutdown -c
```

Do not leave the reboot scheduled after the practical.

## 2. Grant and remove a read-only ACL

``` bash
cd "$HOME/sarthak/lab_exam/slip18"
sudo touch /tmp/shared_doc.txt
id acl_user >/dev/null 2>&1 || sudo useradd -m acl_user
sudo setfacl -m u:acl_user:r-- /tmp/shared_doc.txt
getfacl /tmp/shared_doc.txt
```

Remove the named user's ACL entry:

``` bash
sudo setfacl -x u:acl_user /tmp/shared_doc.txt
getfacl /tmp/shared_doc.txt
```

------------------------------------------------------------------------

# SLIP NO. 19

## 1. Use a for loop to create 10 files

``` bash
cd "$HOME/sarthak/lab_exam/slip19"
mkdir -p target
cat > create_files.sh <<'EOF'
#!/bin/bash

TARGET="$HOME/sarthak/lab_exam/slip19/target"
mkdir -p "$TARGET"

for i in {1..10}; do
    touch "$TARGET/file_$i.txt"
    echo "Created file_$i.txt"
done

echo "All 10 files created."
EOF

chmod +x create_files.sh
./create_files.sh
ls -l target
find target -maxdepth 1 -type f | wc -l
```

## 2. Display network details and configure DHCP

Inspect:

``` bash
ip -br addr
nmcli device status
nmcli connection show
```

Set the exact active connection name:

``` bash
CON="Wired connection 1"  # Replace with the actual connection name
```

Configure DHCP:

``` bash
sudo nmcli connection modify "$CON" ipv4.method auto
sudo nmcli connection up "$CON"
```

Verify:

``` bash
ip -br addr
ip route
nmcli connection show "$CON" | grep ipv4.method
```

Use the VM console for this operation because reconnecting the profile
can interrupt network access.

------------------------------------------------------------------------

# SLIP NO. 20

## 1. Configure Apache and firewall; test from a client

On the **server VM**:

``` bash
sudo apt install -y apache2
sudo systemctl enable --now apache2
```

Create a web page:

``` bash
sudo tee /var/www/html/index.html >/dev/null <<'EOF'
<!doctype html>
<html>
<body>
<h1>Sarthak Linux Practical Exam</h1>
<p>Apache web server is running successfully.</p>
</body>
</html>
EOF
```

Restart and test locally:

``` bash
sudo systemctl restart apache2
curl http://127.0.0.1
```

If firewalld is active and selected as the firewall manager:

``` bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Find the server IP:

``` bash
hostname -I
```

On the **client VM**, test using the server's actual IP:

``` bash
curl http://SERVER_IP
```

Replace `SERVER_IP` with the address printed on the server.

## 2. List installed packages and display kernel details

Kali uses `dpkg`/`apt`, not `dnf`/RPM.

List installed packages:

``` bash
dpkg -l
```

Filter kernel-related packages:

``` bash
dpkg -l | grep -i kernel
apt list --installed 2>/dev/null | grep -i linux-image
```

Display kernel details:

``` bash
uname -a
uname -r
```

**RHEL equivalent only:** `dnf list installed | grep kernel`.

------------------------------------------------------------------------

# Quick revision: Kali command equivalents

  -----------------------------------------------------------------------
  RHEL/Rocky Linux                    Kali Linux
  ----------------------------------- -----------------------------------
  `dnf install PACKAGE`               `sudo apt install PACKAGE`

  `dnf search PACKAGE`                `apt search PACKAGE`

  `rpm -qa`                           `dpkg -l`

  `rpm -qi PACKAGE`                   `apt show PACKAGE` or
                                      `dpkg -s PACKAGE`

  `rpm -ql PACKAGE`                   `dpkg -L PACKAGE`

  `httpd` service                     `apache2` service

  `systemctl status sshd`             `systemctl status ssh`

  `crond` service                     `cron` service

  `firewall-cmd`                      Available with `firewalld`
                                      installed and active

  SELinux `getenforce`                Not normally enabled on Kali;
                                      AppArmor is commonly used

  `tuned-adm`                         Only if tuned is installed and
                                      profiles are available
  -----------------------------------------------------------------------

# Final practical checklist

-   [ ] Sarthak exam directory created.
-   [ ] Required packages installed.
-   [ ] SSH and cron services checked.
-   [ ] User and group management practised.
-   [ ] File permissions and ACL practised.
-   [ ] Redirection, grep, sort, awk and find practised.
-   [ ] Hard links and symbolic links practised.
-   [ ] Bash scripts practised.
-   [ ] Archive, gzip and bzip2 practised.
-   [ ] CPU, memory and disk statistics practised.
-   [ ] Cron and at jobs practised.
-   [ ] Apache and HTTP testing practised.
-   [ ] NFS server and client practised using two VMs.
-   [ ] Static IP, DHCP and route commands practised.
-   [ ] Firewall commands practised.
-   [ ] RHEL-only differences (RPM, DNF, SELinux) understood.

**Exam reminder:** Replace example usernames, connection names, IP
addresses, gateways and subnet values with those actually present in
your VM. Do not claim a RHEL-only feature worked if it is unavailable on
Kali. Verify every practical using the commands provided.
