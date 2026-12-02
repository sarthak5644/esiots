# M.Tech Cyber Security – Linux System Administration Practical Manual

**Platform:** CentOS Stream 8/9  
**Virtualization:** VirtualBox / VMware  
**Source:** Converted from the uploaded `Linux Admin.pdf` (31 pages)

> Note: Commands are primarily based on CentOS Stream 8/9. Use `dnf` for package
> management; `yum` is also available as a compatible command on many CentOS versions.
> Replace sample usernames, IP addresses and paths with your actual VM configuration.

## Contents

- Practicals 01–10
- Important Linux Command Reference
- Practical Examination Slips 01–20

---

<!-- Source PDF page 1 -->

## Source PDF – Page 1

M.Tech Cyber Security – Linux System Administration Practical Manual
CentOS | VirtualBox / VMware

Note: Commands are primarily based on CentOS Stream 8/9. Use dnf for package
management; yum is also available as a compatible command on many CentOS versions.
Replace sample usernames, IP addresses and paths with your actual VM configuration.

PRACTICAL NO. 01
Name: Installation of CentOS Operating System on VirtualBox/VMware, System Shutdown
and Reboot.

Objective: To install CentOS in a virtual machine and learn basic system power management
commands.

Steps:

    1. Open VirtualBox or VMware.

    2. Create a new virtual machine.
    3. Allocate RAM, CPU and virtual hard disk.
    4. Attach the CentOS ISO image.
    5. Start the virtual machine and select Install CentOS.
    6. Configure language, disk partition, hostname, root password and user account.
    7. Complete installation and restart the VM.
    8. Log in and execute the following commands.

Commands and Meaning:

  None‎
  # Shutdown the system immediately
  sudo shutdown -h now

Meaning: Shuts down the operating system immediately. The -h option indicates halt.

  None‎
  # Restart the system
  sudo reboot

Meaning: Restarts the operating system.

  None‎
  # Restart using the shutdown command
  sudo shutdown -r now

Meaning: Restarts the system immediately. The -r option indicates reboot.

---

<!-- Source PDF page 2 -->

## Source PDF – Page 2

PRACTICAL NO. 02
Name: File and Directory Management Using Linux Commands and Input/Output
Redirection.

Objective: To create, copy, move and delete files and directories and understand input,
output and error redirection.

A. Creating and Managing Files

  None‎
  # Create an empty file
  touch file1.txt

  # Display file contents or create a file
  cat > file2.txt

  # Create a directory
  mkdir testdir

  # Copy a file
  cp file1.txt testdir/

  # Move or rename a file
 mv file1.txt file_backup.txt

  # Delete a file
  rm file_backup.txt

  # Delete an empty directory
  rmdir testdir

  # Delete a directory with its contents
  rm -r testdir

Meaning of Commands:

   Command                       Meaning
touch                Creates an empty file or updates its timestamp.
cat                  Displays or combines file contents.
mkdir               Creates a new directory.
cp                 Copies files or directories.
mv              Moves or renames files and directories.
rm               Removes files.
rmdir             Removes an empty directory.
rm -r             Removes a directory and its contents recursively.

---

<!-- Source PDF page 3 -->

## Source PDF – Page 3

B. Input and Output Redirection

  None‎
  # Input redirection
  cat < file2.txt

  # Output redirection
   ls > output.txt

  # Append output to an existing file
  date >> output.txt

  # Error redirection
   ls /invalidpath 2> error.txt

  # Combined output and error redirection
   ls /invalidpath > output.txt 2>&1

Meaning of Redirection:

Symbol                     Meaning
<      Takes input from a file instead of the keyboard.
>       Redirects output to a file, replacing its previous contents.
>>    Appends output to the end of a file.
2>      Redirects error messages (standard error) to a file.
2>&1  Redirects error output to the same destination as standard output.

---

<!-- Source PDF page 4 -->

## Source PDF – Page 4

PRACTICAL NO. 03
Name: Text File Editing, File Searching, Processing, Compression and Link Management.

Objective: To edit text files, process file contents, search data, compress files and create hard
and soft links.

A. Creating and Editing Files

  None‎
  # Create a file
  touch sample.txt
 # Open file using vi editor
  vi sample.txt
 # Open file using nano editor
  nano sample.txt

Meaning:

   ●  vi: Opens a command-line text editor. Press i to enter insert mode, Esc to exit insert
     mode and :wq to save and quit.

   ● nano: Opens a simple text editor. Press Ctrl + O to save and Ctrl + X to exit.

B. File Searching and Processing

  None‎
  # Search files by name
  find /home -type f -name "*.txt"
 # Search for a word in a file
  grep "Linux" sample.txt
 # Sort file contents alphabetically
  sort sample.txt
 # Display the first column of a file
  awk '{print $1}' sample.txt
 # Display first five lines
  head -n 5 sample.txt
 # Display last five lines
   tail -n 5 sample.txt

Meaning of Commands:

 Command                             Meaning
find          Searches for files and directories based on specified conditions.
grep          Searches for a particular word or pattern in a file.
sort          Arranges lines alphabetically or numerically.
awk          Processes text and extracts selected fields or columns.
head          Displays the beginning of a file.
tail           Displays the end of a file.

---

<!-- Source PDF page 5 -->

## Source PDF – Page 5

C. Archiving and Compression

  None‎
  # Create an archive
  tar -cvf backup.tar sample.txt
 # Extract an archive
  tar -xvf backup.tar
 # Compress using gzip
  gzip sample.txt
 # Decompress gzip file
  gunzip sample.txt.gz
 # Compress using bzip2
  bzip2 sample.txt
 # Decompress bzip2 file
  bunzip2 sample.txt.bz2

Meaning of Commands:

  Command                         Meaning
tar            Combines multiple files into a single archive.
-c               Creates a new archive.
-x               Extracts files from an archive.
-v              Displays the files being processed.
-f                Specifies the archive filename.
gzip           Compresses a file using the gzip format.
gunzip         Decompresses a gzip file.
bzip2          Compresses a file using bzip2.
bunzip2        Decompresses a bzip2 file.
D. Hard Links and Soft Links

  None‎
  # Create original file
  echo "Linux Administration" > original.txt
 # Create hard link
  ln original.txt hardlink.txt
 # Create soft link
  ln -s original.txt softlink.txt
 # Verify links
   ls -li

Meaning:

   ● Hard Link: Creates another directory entry referring to the same file data (inode).
      Changes to the file contents are reflected through both names.

   ● Soft Link: Creates a separate symbolic reference pointing to another file or directory.
          It can point across filesystems and may become broken if the target is removed.

---

<!-- Source PDF page 6 -->

## Source PDF – Page 6

PRACTICAL NO. 04
Name: User and Group Management, File Permissions and Access Control Lists (ACL).

Objective: To create users and groups, manage passwords, change file ownership and
configure access permissions.

A. User and Group Management

  None‎
  # Create a new user with home directory
  sudo useradd -m user1

  # Set user password
  sudo passwd user1

  # Create a group
  sudo groupadd developers

  # Add user to an additional group
  sudo usermod -aG developers user1

  # Display user and group information
  id user1

  # Display user's groups
  groups user1

  # View user database
  cat /etc/passwd

  # View group database
  cat /etc/group

Meaning of Commands:

   Command                          Meaning
useradd           Creates a new user account.
-m                Creates a home directory for the user.
passwd            Sets or changes a user's password.
groupadd          Creates a new group.
usermod          Modifies an existing user account.
               Adds the user to an additional group without removing existing
-aG
                  supplementary groups.
id                Displays user ID, group ID and group membership.
groups            Displays groups associated with a user.
B. File Ownership Management

  None‎
  # Change file owner
  sudo chown user1 file.txt

---

<!-- Source PDF page 7 -->

## Source PDF – Page 7

# Change file group
  sudo chgrp developers file.txt

  # Change owner and group together
  sudo chown user1:developers file.txt

Meaning:

   ● chown: Changes the owner of a file or directory.

   ● chgrp: Changes the group ownership.
   ● chown user:group: Changes both owner and group.

C. File Permissions

  None‎
  # Give owner full permissions, group and others read/execute
  chmod 755 file.txt

  # Give owner read/write and others read-only
  chmod 644 file.txt

  # Add execute permission to owner
  chmod u+x file.txt

  # Display default permission mask
  umask

  # Set default permission mask
  umask 027

Meaning:

Linux permissions are divided into three categories:

 Symbol          Meaning
r        Read permission (4)
w         Write permission (2)
x         Execute permission (1)
Example: chmod 755 file.txt

   ● Owner: 7 = Read + Write + Execute.

   ● Group: 5 = Read + Execute.
   ● Others: 5 = Read + Execute.

umask determines which default permissions are removed when new files and directories are
created. For example, umask 027 generally produces file permissions of 640 and directory
permissions of 750.

---

<!-- Source PDF page 8 -->

## Source PDF – Page 8

D. Access Control Lists (ACL)

  None‎
  # Give user1 read and write permissions
  sudo setfacl -m u:user1:rw file.txt

  # Display ACL permissions
  getfacl file.txt

  # Remove user1 ACL entry
  sudo setfacl -x u:user1 file.txt

Meaning:

   ●  setfacl: Adds, modifies or removes additional access permissions.

   ●  getfacl: Displays ACL permissions of a file or directory.
   ● ACL allows permissions to be assigned to specific users and groups beyond the
      normal owner-group-others model.

---

<!-- Source PDF page 9 -->

## Source PDF – Page 9

PRACTICAL NO. 05
Name: Process and System Performance Monitoring, Tuned Profiles and Service
Management.

Objective: To monitor system processes, CPU, memory and disk performance and manage
Linux services.

A. Process Monitoring

  None‎
  # Display running processes
  ps aux

  # Monitor processes in real time
  top

  # Interactive process monitoring
  htop

  # Display process information by name
  pgrep -a bash

  # Terminate a process using its PID
   kill PID

Meaning:

  Command                                Meaning
ps aux         Displays currently running processes and their resource usage.
top            Provides real-time CPU, memory and process information.
htop           Provides an interactive process-monitoring interface.
pgrep          Searches for processes using their names or other attributes.
kill           Sends a signal to a process, commonly to terminate it.
PID           Process Identification Number.
B. System Performance Monitoring

  None‎
  # Monitor CPU utilization
  sar -u 1 5

  # Monitor memory, processes and system activity
  vmstat 1 5

  # Monitor disk input/output statistics
  iostat -xz 1 5

  # Display memory utilization
  free -h

  # Display active swap space

---

<!-- Source PDF page 10 -->

## Source PDF – Page 10

swapon --show

Meaning:

 Command                          Meaning
sar            Collects and displays system activity reports.
vmstat        Displays virtual memory and system performance statistics.
iostat         Displays CPU and disk input/output statistics.
free          Displays used and available RAM and swap memory.
swapon       Displays or activates swap devices and files.
-h            Displays values in human-readable format.
Note: Install the required utilities before use: sudo dnf install sysstat htop. The sysstat
package provides sar and iostat.

C. Tuned Profiles

  None‎
  # Start and enable Tuned service
  sudo systemctl enable --now tuned

  # Display available profiles
  tuned-adm list

  # Display active profile
  tuned-adm active

  # Recommend a suitable profile
  tuned-adm recommend

  # Apply balanced profile
  sudo tuned-adm profile balanced

Meaning:

   ● tuned: A service that optimizes system performance based on selected profiles.

   ● tuned-adm list: Displays available performance profiles.
   ● tuned-adm active: Displays the currently active profile.
   ● tuned-adm recommend: Suggests a suitable system profile.
   ● tuned-adm profile: Applies the selected performance profile.
   ● balanced: Profile designed to balance system performance and power consumption.

D. Service Management Using systemctl

  None‎
  # Check service status
  systemctl status sshd

  # Start a service

---

<!-- Source PDF page 11 -->

## Source PDF – Page 11

sudo systemctl start sshd

  # Stop a service
  sudo systemctl stop sshd

  # Restart a service
  sudo systemctl restart sshd

  # Enable service at boot
  sudo systemctl enable sshd

  # Disable service at boot
  sudo systemctl disable sshd

Meaning:

 Command                   Meaning
systemctl    Controls system services using systemd.
status      Checks the current service status.
start          Starts a service.
stop        Stops a service.
restart       Restarts a service.
enable      Configures a service to start automatically at boot.
disable      Prevents automatic startup at boot.

---

<!-- Source PDF page 12 -->

## Source PDF – Page 12

PRACTICAL NO. 06
Name: Package Management Using RPM, YUM and DNF.

Objective: To install, query, verify, upgrade and remove software packages in CentOS Linux.

A. RPM Package Management

  None‎
  # Install an RPM package
  sudo rpm -ivh package.rpm

  # Upgrade or install an RPM package
  sudo rpm -Uvh package.rpm

  # Check whether a package is installed
  rpm -q package_name

  # Display all installed packages
  rpm -qa

  # Display package information
  rpm -qi package_name

  # Display files installed by a package
  rpm -ql package_name

  # Verify package files
  rpm -V package_name

  # Remove an installed package
  sudo rpm -e package_name

Meaning of Commands:

   Command                   Meaning
               Red Hat Package Manager, used to manage RPM
rpm
                   packages.
-i                     Installs a new package.
-U               Upgrades or installs a package.
-v                 Displays detailed installation information.
-h                 Displays progress using hash marks.
-q                Queries package information.
-qa                  Lists all installed packages.
-qi                Displays detailed package information.
-ql                  Lists files installed by a package.
-V                  Verifies installed package files.
-e              Removes an installed package.

---

<!-- Source PDF page 13 -->

## Source PDF – Page 13

B. DNF/YUM Package Management

  None‎
  # Search for a package
  sudo dnf search package_name

  # Display package information
  sudo dnf info package_name

  # Install a package
  sudo dnf install package_name

  # Update installed packages
  sudo dnf update

  # Remove a package
  sudo dnf remove package_name

  # Display installed packages
  sudo dnf list installed

  # Install a local RPM package with dependencies
  sudo dnf install ./package.rpm

Meaning:

   ●  dnf: Installs, updates and removes software packages while resolving dependencies.

   ● yum: Older package-management command, commonly available on CentOS and
       compatible with DNF on newer versions.
   ●  search: Searches software repositories.
   ●  info: Displays package details.
   ●  install: Installs software.
   ● update: Updates installed packages.
   ● remove: Uninstalls software.
   ●  list installed: Displays installed packages.

Important Difference:

RPM directly manages individual RPM package files, whereas DNF/YUM can download
packages from repositories and automatically resolve dependencies.

---

<!-- Source PDF page 14 -->

## Source PDF – Page 14

PRACTICAL NO. 07
Name: Network Interface Configuration, Routing, SSH, SFTP, Firewalld and SELinux
Management.

Objective: To configure network interfaces, manage IP addresses and routing, establish
remote connections and configure security services.

A. Network Interface Configuration

  None‎
  # Display IP address information
  ip addr

  # Display brief IP information
  ip -br addr

  # Display network devices
  nmcli device status

  # Display network connections
  nmcli connection show

Meaning:

   ●  ip addr: Displays configured IPv4 and IPv6 addresses.

   ●  ip -br addr: Displays network information in brief format.
   ● nmcli: Command-line tool for managing network connections.
   ● nmcli device status: Displays network interface status.
   ● nmcli connection show: Displays available network connection profiles.

B. Configure IPv4 Network Interface at Boot

First, identify your connection name:

  None‎
  nmcli connection show

For automatic IP configuration using DHCP:

  None‎
  # Set IPv4 to automatic configuration
  sudo nmcli connection modify "CONNECTION_NAME" ipv4.method auto

  # Activate the connection
  sudo nmcli connection up "CONNECTION_NAME"

  # Verify the IP address
  ip addr

For static IP configuration:

---

<!-- Source PDF page 15 -->

## Source PDF – Page 15

None‎
  sudo nmcli connection modify "CONNECTION_NAME" \
  ipv4.addresses 192.168.1.10/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns 8.8.8.8 \
  ipv4.method manual

  # Activate the connection
  sudo nmcli connection up "CONNECTION_NAME"

Meaning:

   ● ipv4.method auto: Obtains an IP address automatically using DHCP.

   ● ipv4.method manual: Configures a static IP address.
   ●  ipv4.addresses: Specifies the IP address and subnet prefix.
   ● ipv4.gateway: Specifies the default gateway.
   ●  ipv4.dns: Specifies the DNS server.
   ● connection up: Activates the network profile.

Replace the sample IP addresses and connection name with those appropriate for your VM
network.

C. Routing Information

  None‎
  # Display routing table
  ip route

  # Add a static route temporarily
  sudo ip route add 192.168.20.0/24 via 192.168.1.1

  # Display routing information
  ip route show

Meaning:

   ●  ip route: Displays routing information.

   ●  ip route add: Adds a new route.
   ● 192.168.20.0/24: Destination network.
   ●  via 192.168.1.1: Gateway used to reach the destination network.

The ip route add command creates a temporary route. It does not automatically persist after
reboot.

D. SSH Configuration

  None‎
  # Install SSH server
  sudo dnf install openssh-server

---

<!-- Source PDF page 16 -->

## Source PDF – Page 16

# Start and enable SSH
  sudo systemctl enable --now sshd

  # Check SSH service status
  sudo systemctl status sshd

  # Connect to a remote Linux server
  ssh username@server_ip

Meaning:

   ● SSH: Secure Shell, used to access another computer remotely.

   ● openssh-server: Provides SSH server functionality.
   ●  sshd: SSH daemon that accepts remote connections.
   ● ssh username@server_ip: Establishes an encrypted connection to the remote system.

E. SFTP Configuration

  None‎
  # Connect to remote server using SFTP
  sftp username@server_ip

  # Upload a file
  put file.txt

  # Download a file
  get file.txt

  # Exit SFTP
  exit

Meaning:

   ● SFTP: Secure File Transfer Protocol, used to transfer files securely over SSH.

   ●  put: Uploads a file to the remote server.
   ●  get: Downloads a file from the remote server.
   ●  exit: Closes the SFTP session.

F. Firewalld Configuration

  None‎
  # Enable and start firewall
  sudo systemctl enable --now firewalld

  # Check firewall status
  sudo firewall-cmd --state

---

<!-- Source PDF page 17 -->

## Source PDF – Page 17

# Allow SSH connections permanently
  sudo firewall-cmd --permanent --add-service=ssh

  # Reload firewall configuration
  sudo firewall-cmd --reload

  # Display firewall rules
  sudo firewall-cmd --list-all

Meaning:

   ●  firewalld: Linux firewall management service.

   ●  --state: Checks whether the firewall is running.
   ● --permanent: Saves firewall changes permanently.
   ●  --add-service=ssh: Allows incoming SSH connections.
   ●  --reload: Applies saved firewall rules.
   ●  --list-all: Displays active firewall configuration.

G. SELinux Status and Configuration

  None‎
  # Display SELinux mode
  getenforce

  # Display detailed SELinux information
  sestatus

  # Change SELinux to permissive mode temporarily
  sudo setenforce 0

  # Change SELinux to enforcing mode temporarily
  sudo setenforce 1

Meaning:

SELinux (Security-Enhanced Linux) is a security mechanism that enforces access-control
policies on processes and resources.

   Mode                            Meaning
Enforcing    Enforces security policies and blocks unauthorized actions.
Permissive   Logs policy violations without blocking them.
Disabled    SELinux security enforcement is disabled.
setenforce changes the mode temporarily. Permanent configuration is managed through /etc/
selinux/config.

---

<!-- Source PDF page 18 -->

## Source PDF – Page 18

PRACTICAL NO. 08
Name: Job Scheduling and Automation Using at, Anacron and Cron.

Objective: To schedule one-time and repetitive tasks automatically in Linux.

A. Job Scheduling Using at

  None‎
  # Install at package
  sudo dnf install at

  # Start at service
  sudo systemctl enable --now atd

  # Schedule a job after one minute
  at now + 1 minute

  # Enter the command to be executed
  echo "Linux Administration Lab" > /tmp/at_job.txt

  # Press Ctrl + D to save the scheduled job

Meaning:

   ●  at: Schedules a command to execute once at a specified time.

   ●  atd: Background service responsible for executing scheduled at jobs.
   ● now + 1 minute: Specifies when the task should execute.
   ●  Ctrl + D: Submits the job and exits the interactive prompt.

B. Managing at Jobs

  None‎
  # Display scheduled jobs
  atq

  # Remove a scheduled job
  atrm JOB_ID

Meaning:

   ●  atq: Displays pending scheduled jobs.

   ● atrm: Removes a scheduled job using its job ID.

C. Repetitive Job Scheduling Using Cron

  None‎
  # Open user's cron configuration
  crontab -e

---

<!-- Source PDF page 19 -->

## Source PDF – Page 19

# Execute a task every minute
  * * * * * date >> /tmp/date_log.txt

  # Execute a script daily at 9 AM
  0 9 * * * /home/user1/script.sh

  # Display scheduled cron jobs
  crontab -l

Meaning:

   ●  cron: Background service that executes repetitive tasks automatically.

   ● crontab -e: Opens the cron configuration for editing.
   ● crontab -l: Lists scheduled cron jobs.
   ● * * * * *: Specifies the time and frequency of execution.

Cron Timing Format:

    Field               Meaning
First *       Minute (0–59)
Second *    Hour (0–23)
Third *     Day of the month (1–31)
Fourth *     Month (1–12)
Fifth *      Day of the week (0–7)
D. Job Scheduling Using Anacron

  None‎
  # Open Anacron configuration
  sudo vi /etc/anacrontab
 # Check Anacron configuration syntax
  sudo anacron -T

Meaning:

   ● anacron: Executes scheduled jobs periodically, even when the computer was switched
        off at the scheduled time.

   ●  /etc/anacrontab: Contains Anacron scheduling configuration.
   ● anacron -T: Checks the configuration for syntax errors.

E. Enable Cron Service

  None‎
  # Enable and start cron service
  sudo systemctl enable --now crond
 # Check cron service status
  sudo systemctl status crond

Meaning: crond is the background service that checks and executes scheduled cron jobs.

---

<!-- Source PDF page 20 -->

## Source PDF – Page 20

PRACTICAL NO. 09
Name: Installation and Configuration of NFS and HTTPD Servers with Client-Server
Testing.

Objective: To configure a network file-sharing server and a web server and test their
functionality using separate virtual machines.

A. NFS Server Configuration
NFS: Network File System allows computers to access shared files and directories over a
network.

Steps:

    1. Create two virtual machines: one as an NFS server and the other as a client.

    2. Connect both VMs to the same virtual network.
    3. Identify the server's IP address.
    4. Install NFS utilities and configure the shared directory.

Commands:

  None‎
  # Install NFS utilities
  sudo dnf install nfs-utils

  # Create shared directory
  sudo mkdir -p /srv/nfs

  # Set directory permissions
  sudo chmod 755 /srv/nfs

  # Open NFS export configuration
  sudo vi /etc/exports

Add the following line inside /etc/exports:

  None‎
  /srv/nfs 192.168.1.0/24(rw,sync)

Meaning:

   ●  /srv/nfs: Directory to be shared.

   ● 192.168.1.0/24: Network allowed to access the shared directory; replace it with the
        actual client network.
   ● rw: Allows read and write access.
   ● sync: Ensures changes are written to storage before replying to the client.

Continue with the server configuration:

---

<!-- Source PDF page 21 -->

## Source PDF – Page 21

None‎
  # Start and enable NFS server
  sudo systemctl enable --now nfs-server

  # Export configured directories
  sudo exportfs -rav

  # Display exported directories
  sudo exportfs -v

  # Allow NFS services through firewall
  sudo firewall-cmd --permanent --add-service=nfs
  sudo firewall-cmd --permanent --add-service=mountd
  sudo firewall-cmd --permanent --add-service=rpc-bind

  # Reload firewall
  sudo firewall-cmd --reload

Meaning:

   ●  nfs-server: NFS server service.

   ●  exportfs: Manages directories shared through NFS.
   ●  -r: Re-exports configured directories.
   ●  -a: Applies the operation to all configured exports.
   ●  -v: Displays detailed information.
   ● Firewall commands permit NFS communication.

B. NFS Client Configuration
Steps:

    1. Open the second VM.

    2. Install NFS utilities.
    3. Discover the shared directory.
    4. Mount the remote directory.
    5. Test file sharing.

Commands:

  None‎
  # Install NFS utilities
  sudo dnf install nfs-utils

  # Display available shared directories
  showmount -e SERVER_IP

  # Create client mount point
  sudo mkdir -p /mnt/nfs

  # Mount server directory

---

<!-- Source PDF page 22 -->

## Source PDF – Page 22

sudo mount SERVER_IP:/srv/nfs /mnt/nfs

  # Verify mounted directory
  df -h

  # Test shared directory
   ls -l /mnt/nfs

Meaning:

   ● showmount -e: Displays directories exported by the NFS server.

   ● mount: Connects the remote shared directory to the local filesystem.
   ● df -h: Displays mounted filesystem storage information.
   ●  /mnt/nfs: Local directory through which the client accesses the shared folder.

Test file creation, provided the server's directory permissions allow the client user to write:

  None‎
  touch /mnt/nfs/testfile.txt
   ls -l /mnt/nfs

Meaning: Creates a test file in the shared directory and verifies that it is visible through the
NFS connection.

C. HTTPD Web Server Configuration
HTTPD: Apache HTTP Server software used to host and serve web pages to clients.

Steps:

    1. Install the HTTPD package on the server VM.

    2. Create a sample web page.
    3. Start the HTTPD service.
    4. Configure the firewall.
    5. Access the website from the client VM.

Commands:

  None‎
  # Install HTTPD
  sudo dnf install httpd

  # Create a sample web page
  echo "Welcome to Linux Web Server" | sudo tee /var/www/html/index.html

  # Enable and start HTTPD
  sudo systemctl enable --now httpd

  # Check HTTPD service status

---

<!-- Source PDF page 23 -->

## Source PDF – Page 23

sudo systemctl status httpd

  # Allow HTTP traffic through firewall
  sudo firewall-cmd --permanent --add-service=http

  # Reload firewall
  sudo firewall-cmd --reload

  # Test web server locally
  curl http://localhost

  # Test web server using its IP address
  curl http://SERVER_IP

Meaning:

       Command                          Meaning
httpd                      Apache HTTP Web Server service.
dnf install httpd                  Installs the Apache web server.
/var/www/html                Default directory for website files.
index.html                    Default homepage of the website.
systemctl enable --now        Enables and starts the service.
firewall-cmd --add-service=http Allows HTTP traffic through the firewall.
curl                        Sends requests to a web server and displays its response.
                              Refers to the same computer on which the command is
localhost
                               executed.
Expected Result: The client VM should be able to access the web page hosted on the server
VM using its IP address.

---

<!-- Source PDF page 24 -->

## Source PDF – Page 24

PRACTICAL NO. 10
Name: Bash Scripting for System Administration Using Arguments, Conditions, Loops and
Automation.

Objective: To develop Bash scripts and automate common Linux administration tasks such
as file management, process monitoring and backups.

A. Bash Script Using Arguments and Conditions
Step 1: Create a script file.

  None‎
  nano check_directory.sh

Step 2: Write the following program.

  None‎
  #!/bin/bash

  # Display script name
  echo "Script Name: $0"

  # Display first argument
  echo "First Argument: $1"

  # Check whether argument is provided
   if [ $# -eq 0 ]; then
    echo "Please provide a directory path"

  # Check whether the directory exists
   elif [ -d "$1" ]; then
    echo "Directory exists"

  else
    echo "Directory does not exist"
   fi

Step 3: Execute the script.

  None‎
  chmod +x check_directory.sh
  ./check_directory.sh /home

Meaning:

  Term                Meaning
#!/bin/bash Specifies Bash as the script interpreter.
$0         Represents the script filename.
$1         Represents the first command-line argument.
$#         Represents the number of arguments supplied.
if         Checks a condition.
-eq        Checks whether two numbers are equal.

---

<!-- Source PDF page 25 -->

## Source PDF – Page 25

-d         Checks whether a directory exists.
elif        Checks another condition.
else        Executes when previous conditions are false.
fi         Marks the end of an if condition.
chmod +x  Gives the script execution permission.
B. Bash Script Using Loops
Program:

  None‎
  #!/bin/bash

  # For loop
  for i in {1..10}
  do
    echo "Number: $i"
  done

  # While loop
  count=1

  while [ $count -le 5 ]
  do
    echo "Count: $count"
    count=$((count + 1))
  done

Meaning:

   ●  for: Repeats commands for a specified sequence of values.

   ● while: Repeats commands as long as a condition is true.
   ● do: Marks the beginning of loop instructions.
   ● done: Marks the end of the loop.
   ● $count: Accesses the value stored in the count variable.
   ●  -le: Means less than or equal to.
   ●  $(( )): Performs arithmetic calculations.

C. File Management Automation
Program:

  None‎
  #!/bin/bash

  # Check whether two arguments are provided
   if [ $# -ne 2 ]; then
    echo "Usage: $0 source destination"
     exit 1
   fi

  # Check whether source exists

---

<!-- Source PDF page 26 -->

## Source PDF – Page 26

if [ -e "$1" ]; then
    cp -a "$1" "$2"
    echo "File or directory copied successfully"
  else
    echo "Source file or directory not found"
   fi

Execute:

  None‎
  chmod +x file_copy.sh
  ./file_copy.sh file1.txt /tmp/

Meaning:

   ●  -ne: Checks whether two numbers are not equal.

   ●  -e: Checks whether a file or directory exists.
   ● cp -a: Copies files or directories while preserving attributes.
   ●  exit 1: Terminates the script with an error status.

D. Process Monitoring Automation
Program:

  None‎
  #!/bin/bash

  # Display running processes
  echo "Current Running Processes:"
  ps aux --sort=-%cpu | head -n 10

  # Display memory utilization
  echo "Memory Usage:"
  free -h

Meaning:

   ● ps aux: Displays running processes.

   ● --sort=-%cpu: Sorts processes by CPU usage in descending order.
   ●   |: Pipe operator, sends the output of one command to another command.
   ● head -n 10: Displays the first ten lines.
   ●  free -h: Displays memory usage in a human-readable format.

E. Backup Automation
Program:

  None‎
  #!/bin/bash

---

<!-- Source PDF page 27 -->

## Source PDF – Page 27

# Define source and destination directories
  SOURCE="/home/user1"
  DEST="/backup"

  # Generate current date
  DATE=$(date +%Y%m%d)

  # Create backup directory
  mkdir -p "$DEST"

  # Create compressed backup
  tar -czvf "$DEST/backup_$DATE.tar.gz" "$SOURCE"

  # Display completion message
  echo "Backup completed successfully"

Execute:

  None‎
  chmod +x backup.sh
  sudo ./backup.sh

Meaning:

   ● SOURCE: Specifies the directory to be backed up.

   ● DEST: Specifies the backup storage location.
   ●  date: Generates the current date.
   ● $( ): Executes a command and stores its output in a variable.
   ● mkdir -p: Creates a directory, including missing parent directories.
   ●  tar -czvf: Creates a compressed archive using gzip.
   ● sudo: Executes the script with administrative privileges.

---

<!-- Source PDF page 28 -->

## Source PDF – Page 28

F. General Steps to Execute Bash Scripts

  None‎
  # Create a script
  nano script.sh

  # Give execution permission
  chmod +x script.sh

  # Execute the script
  ./script.sh

Important Linux Command Reference for Students
Command              Basic Purpose
pwd       Displays the present working directory.
ls          Lists files and directories.
cd       Changes the current directory.
whoami   Displays the current username.
date       Displays system date and time.
hostname  Displays the system hostname.
uname -a  Displays system and kernel information.
df -h      Displays disk space utilization.
du -sh     Displays directory storage usage.
man       Displays the manual/help page of a command.
clear      Clears the terminal screen.
history    Displays previously executed commands.
sudo      Executes a command with elevated privileges.
echo      Displays text or variable values.
Note for practical examination: Students should understand the purpose of each command,
execute it in the CentOS virtual machine, observe the output and maintain screenshots
wherever required in their practical journal.

---

<!-- Source PDF page 29 -->

## Source PDF – Page 29

M.Tech Cyber Security – Linux System Administration Lab
Max Marks: 100 | Duration: 2 Hours | OS: CentOS Stream 8/9

SLIP NO. 01
    1. Create a directory structure /tmp/lab_exam/docs, create two files inside it,
       redirect the output of ls -la into a log file, and append the current system date
       to it. Redirect an intentional directory-listing error to error.log.
    2. Create a user sec_admin with a home directory, set a password, add the user
       to a newly created group audit_team, and verify using id and groups.

SLIP NO. 02
    1. Create a text file containing 10 lines of sample log data using vi or nano.
      Search for a specific keyword using grep, sort the contents alphabetically, and
       extract the first column using awk.
    2. Check the currently active tuned profile, view the recommended profile, switch
       to the balanced profile, and verify the status of the sshd service.

SLIP NO. 03
    1. Create a file policy.txt. Create both a hard link and a soft (symbolic) link to it.
       Verify their inode numbers using ls -li, delete the original file, and demonstrate
      the behavior of both links.
    2. Check installed sysstat utilities. Monitor real-time CPU utilization for 5
       intervals of 1 second using sar, and display human-readable RAM and swap
      usage.

SLIP NO. 04
    1. Archive and compress /etc/ssh into a .tar.gz file inside /tmp, then extract it into
     a new directory /tmp/ssh_backup.
    2. Configure a static IPv4 address, gateway, and DNS on your network interface
      using nmcli, activate the connection, and verify the routing table.

SLIP NO. 05
    1. Create a file report.txt and assign permissions so the owner has full access,
      the group has read/execute, and others have no permissions (750). Configure
     an ACL to grant read/write access specifically to a secondary user.
    2. Query all installed RPM packages containing openssh, inspect the detailed
      package info, and verify its installed files.

SLIP NO. 06
    1. Write a Bash script that accepts a directory path as a command-line
      argument. If the directory exists, copy a test file into it; otherwise, display an
       appropriate error message.
    2. Check the current SELinux enforcement status, temporarily switch it to
      Permissive mode, verify the change, and revert it back to Enforcing.

SLIP NO. 07
    1. Schedule a one-time job using at to write "Exam In Progress" to /tmp/
      exam_status.txt after 2 minutes. Verify the job queue using atq.
    2. Configure firewalld to permanently allow http and ssh services, reload the
        firewall, and display all active rules.

SLIP NO. 08

---

<!-- Source PDF page 30 -->

## Source PDF – Page 30

1. Install and configure an Apache (httpd) web server. Host a custom index.html
      page, configure the firewall to allow HTTP traffic, and test accessibility using
        curl.
    2. Display the top 10 CPU-consuming processes sorted in descending order and
      terminate a background sleep process using its PID.

SLIP NO. 09
    1. Configure an NFS server to share /srv/nfs_share with read/write permissions
       to your VM subnet. Export the directory and configure the required firewall
       rules.
    2. Set the default permission mask (umask) to 027, create a new file and a new
       directory, and verify their resulting permissions.

SLIP NO. 10
    1. Mount a remote NFS share onto /mnt/nfs_client on a client VM, create a test
         file inside the mounted directory, and verify it using df -h.
    2. Write a Bash script using a while loop to log system memory usage (free -h) 5
      times at 2-second intervals.

SLIP NO. 11
    1. Write an automated backup Bash script that compresses /home into /backup/
     home_YYYYMMDD.tar.gz using dynamic date formatting.
    2. Create a cron job using crontab -e to execute a script every day at 9:00 AM
     and verify the entry using crontab -l.

SLIP NO. 12
    1. Search /etc for all .conf files using find, redirect the list to /tmp/conf_list.txt,
     and display the first 5 and last 5 lines of the resulting file.
    2. Search for the htop package using dnf, inspect its package information, install
            it, and run an interactive process check.

SLIP NO. 13
    1. Demonstrate the difference between > and >> redirection operators alongside
     2>&1 by capturing both valid and invalid ls outputs into a single file.
    2. Add a temporary static route to network 192.168.50.0/24 via your default
      gateway using ip route and verify the routing table.

SLIP NO. 14
    1. Start and enable the sshd daemon. Connect to localhost (or a peer VM) via
        sftp, upload a local file, download a file, and exit cleanly.
    2. Inspect /etc/anacrontab and verify its configuration syntax using anacron -T.

SLIP NO. 15
    1. Create two users (alice and bob) and a group netsec. Change ownership of a
       directory /opt/project to alice:netsec and verify using ls -ld.
    2. Write a Bash script that takes two arguments (source and destination), checks
            if the source exists, copies it preserving attributes (cp -a), and handles
      missing arguments gracefully.

SLIP NO. 16
    1. Compress a sample text file using gzip, verify it, decompress it, and then
      repeat the compression/decompression cycle using bzip2.

---

<!-- Source PDF page 31 -->

## Source PDF – Page 31

2. Display virtual memory statistics (vmstat) and disk I/O statistics (iostat) for 5
       intervals of 1 second each.

SLIP NO. 17
    1. Use vi to create a file, insert 5 lines of text, save and exit. Then use cat with
       input redirection (<) to display its contents.
    2. Enable and start crond, schedule a cron job that appends the output of uptime
       to /tmp/uptime.log every minute, and verify execution.

SLIP NO. 18
    1. Demonstrate system power management commands by checking uptime,
      scheduling a reboot in 5 minutes using shutdown -r +5, and cancelling it using
      shutdown -c.
    2. Apply an ACL to /tmp/shared_doc.txt allowing read-only (r) access to a
       specific user, verify with getfacl, and then remove the ACL entry.

SLIP NO. 19
    1. Write a Bash script using a for loop to iterate through numbers 1 to 10,
       creating files file_1.txt through file_10.txt inside a target directory.
    2. Check brief IP address details (ip -br addr) and network device status (nmcli
      device status), then configure your connection to use DHCP (ipv4.method
       auto).

SLIP NO. 20
    1. Configure both an Apache (httpd) web server and a firewall rule on a server
     VM, then verify web page retrieval from a client VM (or local IP) using curl.
    2. List all installed packages using dnf list installed, filter for kernel packages
      using grep, and display system kernel details via uname -a.

---
