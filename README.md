# Linux Cheat Sheet

A practical command reference for Ubuntu Linux system administration, cloud infrastructure, DevOps, and troubleshooting.

**Environment:** Ubuntu Server 22.04, 24.04 and 26.04; most commands also apply to other systemd-based Linux distributions. Examples are intended for Bash. Some utilities require additional packages or elevated privileges.

> Start with read-only diagnostic commands. Commands that modify files, accounts, services, packages, networking or disks should be reviewed before execution, especially on production servers. Replace example names and paths with your own values.

## Table of Contents

- [System Information](#system-information)
- [File Navigation](#file-navigation)
- [File Management](#file-management)
- [File Inspection and Text Processing](#file-inspection-and-text-processing)
- [Package Management](#package-management)
- [Process Management](#process-management)
- [Services and Logs](#services-and-logs)
- [Users and Groups](#users-and-groups)
- [Permissions and Ownership](#permissions-and-ownership)
- [Storage and Disks](#storage-and-disks)
- [Networking](#networking)
- [SSH and File Transfers](#ssh-and-file-transfers)
- [Security](#security)
- [System Performance](#system-performance)
- [Archives and Compression](#archives-and-compression)
- [Bash Fundamentals](#bash-fundamentals)
- [Scheduled Tasks](#scheduled-tasks)
- [Azure VM Administration](#azure-vm-administration)
- [Troubleshooting Workflows](#troubleshooting-workflows)
- [Post-Deployment Validation](#post-deployment-validation)
- [Command Flag Reference](#command-flag-reference)
- [References](#references)

## System Information

| Command | Description |
| --- | --- |
`hostnamectl` | Display hostname, OS and architecture
`cat /etc/os-release` | Display distribution and release
`uname -r` | Display kernel version
`uname -a` | Display kernel and system information
`uptime` | Display uptime and load averages
`date` | Display system time
`timedatectl` | Inspect time zone and synchronization
`whoami` | Display current user
`who` | Display logged-in users
`last` | Display login history, where supported

## File Navigation

| Command | Description |
| --- | --- |
`pwd` | Print working directory
`ls -lah` | List all files with permissions and human-readable sizes
`ls -lt` | Sort by modification time
`cd /var/log` | Change directory
`cd ..` | Move to parent directory
`cd -` | Return to previous directory
`tree -L 2` | Display directory tree two levels deep (tree package)
`find /etc -type f -name '*.conf'` | Find configuration files
`find /var/log -type f -mtime -7` | Find files modified in the last seven days
`command -v python3` | Locate a command

## File Management

| Command | Description |
| --- | --- |
`mkdir -p ~/lab/config` | Create nested directories
`touch notes.txt` | Create an empty file or update timestamps
`cp -i source.txt backup.txt` | Copy with overwrite prompt
`cp -a source/ backup/` | Copy recursively while preserving attributes
`mv -i old.txt new.txt` | Rename or move with overwrite prompt
`rm -i notes.txt` | Delete with confirmation
`rmdir emptydir` | Remove an empty directory
`ln -s /path/to/target link` | Create symbolic link
`stat notes.txt` | Inspect file metadata
`file notes.txt` | Identify file type

## File Inspection and Text Processing

| Command | Description |
| --- | --- |
`cat file.txt` | Display file contents
`less file.txt` | Browse a file (q to quit)
`head -n 20 file.txt` | Display first 20 lines
`tail -n 50 file.txt` | Display last 50 lines
`tail -F /var/log/syslog` | Follow a log file across rotation, if present
`grep -in 'error' file.txt` | Case-insensitive search with line numbers
`grep -Rin 'error' ./logs` | Recursively search files
`grep -Ev '^#|^$' config.txt` | Exclude comments and empty lines
`awk '{print $1}' file.txt` | Print first whitespace-separated field
`sed -n '1,20p' file.txt` | Print lines 1–20
`sed 's/old/new/g' file.txt` | Replace text in output without editing source
`cut -d: -f1 /etc/passwd` | Extract usernames
`sort file.txt` | Sort lines
`sort file.txt \| uniq -c` | Count repeated lines
`wc -l file.txt` | Count newline characters
`diff -u old.txt new.txt` | Compare files
`sha256sum file.txt` | Calculate SHA-256 checksum

## Package Management

| Command | Description |
| --- | --- |
`apt list --installed` | List installed APT packages
`apt-mark showmanual` | List manually marked packages, including image defaults
`dpkg -l` | List package database entries and states
`dpkg -L nessusagent` | List files belonging to a package
`dpkg -S /usr/bin/ssh` | Find package owning a file
`apt search nginx` | Search packages
`apt show nginx` | Inspect package details
`apt-cache policy nginx` | Inspect installed and candidate versions
`sudo apt update` | Refresh package indexes
`apt list --upgradable` | List available upgrades
`apt -s upgrade` | Simulate an upgrade
`sudo apt install nginx` | Install a package
`sudo apt upgrade` | Apply available upgrades; review prompts
`sudo apt remove nginx` | Remove package, generally retaining configuration
`sudo apt purge nginx` | Remove package and package-managed configuration
`apt -s autoremove` | Preview removal of unused dependencies
`sudo apt install ./package.deb` | Install local Debian package with dependency resolution
`snap list` | List installed snaps, if snapd is installed
`less /var/log/apt/history.log` | Inspect APT transaction history

## Process Management

| Command | Description |
| --- | --- |
`ps aux` | List running processes
`ps -ef` | List processes in full format
`pstree -p` | Display process hierarchy and PIDs
`ps aux --sort=-%cpu` | Sort by CPU usage
`ps aux --sort=-%mem` | Sort by memory usage
`pgrep -af nessus` | Find matching processes and command lines
`top` | Monitor processes interactively
`htop` | Interactive process monitor (htop package)
`kill -TERM 1234` | Request graceful termination of PID 1234
`kill -KILL 1234` | Force termination only as a last resort
`jobs -l` | List jobs in current shell
`bg` | Resume a stopped shell job in background
`fg` | Bring shell job to foreground

## Services and Logs

| Command | Description |
| --- | --- |
`systemctl list-units --type=service --state=running` | List running services
`systemctl list-unit-files --type=service --state=enabled` | List enabled service units
`systemctl --failed` | List failed units
`systemctl status nessusagent` | Inspect service status, PID and recent logs
`systemctl cat nessusagent` | Display unit definition and drop-ins
`systemctl is-active nessusagent` | Check current activity
`systemctl is-enabled nessusagent` | Check startup configuration
`sudo systemctl start nginx` | Start service
`sudo systemctl stop nginx` | Stop service
`sudo systemctl restart nginx` | Restart service (may interrupt traffic)
`sudo systemctl reload nginx` | Reload configuration if supported
`sudo systemctl enable nginx` | Enable startup at boot
`sudo systemctl disable nginx` | Disable automatic startup
`sudo systemctl daemon-reload` | Reload systemd unit definitions after edits
`journalctl -u nessusagent -n 50 --no-pager` | Show recent service logs
`journalctl -u nessusagent -f` | Follow service logs
`journalctl -b` | Show current boot logs
`journalctl -b -1` | Show previous boot logs, if retained
`journalctl -p err -b` | Show errors and higher priorities this boot
`journalctl --since '1 hour ago'` | Show recent journal entries
`sudo dmesg -T` | Inspect kernel messages

## Users and Groups

| Command | Description |
| --- | --- |
`id` | Display UID, GID and group memberships
`id username` | Inspect another user
`getent passwd username` | Look up user account
`getent group sudo` | Inspect sudo group
`groups username` | List user groups
`sudo adduser username` | Create Ubuntu user interactively
`sudo usermod -aG sudo username` | Append sudo group membership (grants administrative access)
`sudo passwd username` | Change user password
`sudo -l` | List allowed sudo commands
`sudo visudo` | Safely edit sudoers configuration
`sudo -iu username` | Start login shell as another user

## Permissions and Ownership

| Command | Description |
| --- | --- |
`ls -l` | Inspect permissions and ownership
`chmod 640 file.txt` | Owner read/write, group read, others none
`chmod 750 script.sh` | Owner full access, group read/execute, others none
`chmod u+x script.sh` | Add owner execute permission
`sudo chown username:groupname file.txt` | Change owner and group
`chgrp groupname file.txt` | Change group
`umask` | Display default permission mask
`namei -l /path/to/file` | Inspect permissions along a path
`getfacl file.txt` | Inspect ACLs (acl package)

## Storage and Disks

| Command | Description |
| --- | --- |
`df -hT` | Display filesystem capacity and type
`df -i` | Display inode usage
`du -sh /var/log` | Display directory size
`sudo du -xhd1 /var` | Display sizes one level deep on same filesystem
`lsblk -f` | List block devices and filesystems
`sudo blkid` | Display device UUIDs and filesystem types
`findmnt` | List mounted filesystems
`findmnt --verify` | Check fstab configuration
`cat /etc/fstab` | Inspect persistent mount configuration
`sudo mount /dev/sdb1 /mnt/data` | Mount example existing filesystem after verifying device and mountpoint
`sudo umount /mnt/data` | Unmount filesystem when not in use
`sudo lsof +L1` | Find open deleted files that may consume disk space

## Networking

| Command | Description |
| --- | --- |
`ip -br addr` | Display concise IP addresses
`ip link` | Inspect interfaces
`ip route` | Display routing table
`ip route get 1.1.1.1` | Inspect selected route
`ip neigh` | Display neighbor table
`sudo ss -tulpn` | List listening TCP/UDP sockets and processes
`ss -tan` | Display TCP sockets
`ping -c 4 1.1.1.1` | Test ICMP reachability
`getent hosts example.com` | Test system name resolution
`resolvectl status` | Inspect DNS configuration when systemd-resolved is used
`dig example.com` | Query DNS (dnsutils package)
`curl -I https://example.com` | Request HTTP headers
`curl -v --connect-timeout 5 https://example.com` | Diagnose connection and TLS negotiation
`nc -vz -w 5 example.com 443` | Test TCP port connectivity (netcat-openbsd)
`traceroute example.com` | Trace network path (traceroute package)
`sudo lsof -i :443` | Identify processes using port 443
`sudo tcpdump -ni any -c 20 port 443` | Capture limited packet headers (tcpdump; authorized diagnostics only)

## SSH and File Transfers

| Command | Description |
| --- | --- |
`ssh username@server` | Connect to remote server
`ssh -i ~/.ssh/id_ed25519 username@server` | Connect using private key
`ssh -v username@server` | Diagnose SSH connection
`ssh-keygen -t ed25519` | Generate SSH key pair; do not overwrite existing keys
`ssh-copy-id username@server` | Install public key using existing authorized access
`scp file.txt username@server:/tmp/` | Copy file to remote server
`scp username@server:/tmp/file.txt .` | Download remote file
`rsync -avhn source/ destination/` | Preview directory synchronization
`rsync -avh source/ destination/` | Synchronize directory contents
`sudo sshd -t` | Validate SSH server configuration
`journalctl -u ssh -n 50` | Inspect SSH service logs

## Security

| Command | Description |
| --- | --- |
`sudo ufw status verbose` | Inspect Ubuntu firewall
`sudo nft list ruleset` | Inspect nftables rules
`sudo -l` | Inspect sudo permissions
`journalctl -u ssh --since today` | Inspect recent SSH logs
`lastb` | Inspect failed login history where available (may require sudo)
`sudo ss -tulpn` | Audit listening ports
`apt list --upgradable` | Identify available package updates

## System Performance

| Command | Description |
| --- | --- |
`free -h` | Display RAM and swap usage
`lscpu` | Display CPU topology
`nproc` | Display available logical CPUs
`uptime` | Inspect load averages
`vmstat 1 5` | Sample CPU, memory and I/O activity
`iostat -xz 1 5` | Inspect disk performance (sysstat package)
`mpstat -P ALL 1 5` | Inspect per-CPU usage (sysstat package)
`pidstat 1 5` | Inspect process resource usage (sysstat package)
`swapon --show` | Inspect active swap
`cat /proc/meminfo` | Inspect detailed memory statistics

## Archives and Compression

| Command | Description |
| --- | --- |
`tar -czf backup.tar.gz config/` | Create compressed archive
`tar -tzf backup.tar.gz` | List archive contents
`tar -xzf backup.tar.gz -C ./restore` | Extract trusted archive into existing directory
`gzip -k file.txt` | Compress while keeping original
`gunzip -k file.txt.gz` | Decompress while keeping archive
`zip -r backup.zip config/` | Create ZIP archive (zip package)
`unzip -l backup.zip` | List ZIP contents
`unzip backup.zip -d ./restore` | Extract trusted ZIP archive

## Bash Fundamentals

| Command | Description |
| --- | --- |
`echo "$HOME"` | Display environment variable
`printenv` | List environment variables (may contain secrets)
`export APP_ENV=dev` | Set variable for child processes
`history` | Display shell history (may contain secrets)
`command1 \| command2` | Pipe standard output to another command
`command > output.txt` | Redirect output, overwriting file
`command >> output.txt` | Append output
`command 2> errors.txt` | Redirect standard error
`command > output.txt 2>&1` | Redirect output and errors
`command1 && command2` | Run second command only if first succeeds
`command1 \|\| command2` | Run second command only if first fails
`echo $?` | Display previous command exit status
`man systemctl` | Read manual
`systemctl --help` | Display command help

## Scheduled Tasks

| Command | Description |
| --- | --- |
`crontab -l` | List current user's cron jobs
`crontab -e` | Edit current user's cron jobs
`sudo crontab -l` | List root cron jobs
`systemctl list-timers --all` | Inspect systemd timers
`systemctl status cron` | Inspect cron service
`journalctl -u cron -n 50` | Inspect cron logs

## Azure VM Administration

| Command | Description |
| --- | --- |
`systemctl status walinuxagent` | Inspect Azure Linux Agent, if installed
`sudo ls -la /var/lib/waagent/` | Inspect agent and extension directories
`sudo tail -n 50 /var/log/waagent.log` | Inspect Azure agent log, if present
`sudo ls -la /var/log/azure/` | Inspect extension log directories, if present
`cloud-init status --long` | Inspect provisioning status
`sudo tail -n 50 /var/log/cloud-init-output.log` | Inspect provisioning output
`dpkg -l \| grep -Ei 'azure\|waagent\|nessus\|mdatp\|cloud-init'` | Find related package entries
`sudo /opt/nessus_agent/sbin/nessuscli agent status` | Inspect Nessus Agent registration and connectivity

### Azure Instance Metadata Service (IMDS)

From inside an Azure VM, retrieve compute metadata without requesting credentials or tokens:

```bash
curl --noproxy '*' -sS -H Metadata:true \
  'http://169.254.169.254/metadata/instance/compute?api-version=2021-02-01'
```

Do not publish internal metadata, private addresses, logs or credentials in public repositories.

## Troubleshooting Workflows

### Service is not running

```bash
systemctl status nginx
systemctl cat nginx
journalctl -u nginx -b -n 100 --no-pager
sudo ss -tulpn
```

Check configuration, dependencies and logs before restarting. For Nginx, `sudo nginx -t` validates its configuration.

### Disk is full

```bash
df -hT
df -i
lsblk -f
sudo du -xhd1 /var | sort -h
sudo lsof +L1
```

Identify the affected filesystem first. Deleted files held open by a process can explain differences between `df` and `du`. Do not delete logs or application data blindly.

### High CPU or memory usage

```bash
uptime
free -h
ps aux --sort=-%cpu | head -n 16
ps aux --sort=-%mem | head -n 16
vmstat 1 5
```

Use the available memory field rather than free memory alone. Compare load averages against CPU capacity and investigate sustained resource pressure.

### Application cannot connect to a remote endpoint

```bash
ip -br addr
ip route
getent hosts example.com
nc -vz -w 5 example.com 443
curl -v --connect-timeout 5 https://example.com
```

Work through interface configuration, routing, DNS, TCP and TLS/application behavior. In Azure, also inspect NSGs, effective routes and applicable firewalls. A failed ping does not necessarily indicate a failed TCP connection.

## Post-Deployment Validation

Use this checklist after provisioning a new Ubuntu VM. The commands inspect state rather than intentionally changing configuration.

- [ ] Confirm operating system and kernel.
- [ ] Confirm cloud-init provisioning completed successfully.
- [ ] Inventory installed packages.
- [ ] Verify running and enabled services.
- [ ] Investigate failed systemd units.
- [ ] Check listening network ports.
- [ ] Verify disk capacity, mounts and memory.
- [ ] Confirm security agent registration and connectivity.

```bash
hostnamectl
cloud-init status --long
apt-mark showmanual
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service --state=enabled
systemctl --failed
sudo ss -tulpn
df -hT
lsblk -f
free -h
```

### Example: Nessus Agent deployed through Azure Compute Gallery

```bash
apt list --installed 2>/dev/null | grep -i nessus
systemctl status nessusagent
systemctl is-active nessusagent
systemctl is-enabled nessusagent
sudo /opt/nessus_agent/sbin/nessuscli agent status
sudo journalctl -u nessusagent -n 50 --no-pager
```

Validation layers:

```mermaid
flowchart TD
    A[Azure VM Application] --> B[Installed package]
    B --> C[Systemd service definition]
    C --> D[Running process]
    D --> E[Agent registration and connectivity]
```

A package being installed does not prove its service is running. A running service does not prove that the agent is linked or communicating successfully. An enabled service is configured for automatic startup but does not prove a successful future boot.

## Command Flag Reference

### Common flags (meaning depends on command)

| Example | Meaning |
| --- | --- |
| `ls -a` | Include hidden files |
| `ls -l` | Long listing |
| `ls -h` | Human-readable sizes |
| `grep -i` | Ignore case |
| `grep -r` | Recursive search |
| `grep -n` | Show line numbers |
| `grep -v` | Invert match |
| `ss -tulpn` | TCP, UDP, listening, processes, numeric |
| `journalctl -u` | Filter by systemd unit |
| `journalctl -f` | Follow logs |
| `journalctl -b` | Filter by boot |
| `rsync -n` | Dry run |
| `apt -s` | Simulate operation |

### Linux permission numbers

| Number | Permission |
| --- | --- |
| 0 | None |
| 1 | Execute |
| 2 | Write |
| 4 | Read |
| 5 | Read + execute |
| 6 | Read + write |
| 7 | Read + write + execute |

Example: `chmod 640 file.txt` gives the owner read/write, the group read, and others no access. Directory execute permission permits traversal; directory read permission permits listing names.

## References

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Ubuntu manual pages](https://manpages.ubuntu.com/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Azure Linux VM documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/)
- [Azure Instance Metadata Service](https://learn.microsoft.com/en-us/azure/virtual-machines/instance-metadata-service)
- [Tenable Nessus Agent documentation](https://docs.tenable.com/nessus-agent/)

---

This is a living reference. Verify commands against the target distribution, installed package versions, and your organization's operational policies before use.

---

## System Updates & Patch Management

Ubuntu uses the Advanced Package Tool (APT) to manage software packages, system updates, and security patches.

### Update and Upgrade Commands

| Command | Description |
|---|---|
| `sudo apt update` | Refresh the local package index from configured repositories. |
| `apt list --upgradable` | Display packages with available updates. |
| `sudo apt upgrade` | Install available updates without removing existing packages. |
| `sudo apt upgrade -y` | Install available updates without confirmation prompts. |
| `sudo apt full-upgrade` | Upgrade packages and resolve changing dependencies, allowing package removals. |
| `sudo apt upgrade --dry-run` | Simulate an upgrade without installing updates. |
| `sudo apt install --only-upgrade <package>` | Upgrade a specific installed package. |
| `sudo apt autoremove` | Remove automatically installed dependencies that are no longer required. |
| `sudo apt autoclean` | Remove obsolete package files from the local cache. |
| `sudo apt clean` | Clear the downloaded package cache. |
| `apt-mark showhold` | Display packages held back from upgrades. |
| `sudo apt-mark hold <package>` | Prevent a package from being upgraded. |
| `sudo apt-mark unhold <package>` | Allow a previously held package to be upgraded. |

### Standard System Update Workflow

```bash
# Refresh the package index
sudo apt update

# Review available updates
apt list --upgradable

# Simulate the upgrade
sudo apt upgrade --dry-run

# Install available updates
sudo apt upgrade

# Review and remove unnecessary dependencies
sudo apt autoremove

# Verify remaining available updates
apt list --upgradable
```

### Reboot Management

| Command | Description |
|---|---|
| `cat /var/run/reboot-required` | Check the reboot notification, if present. |
| `cat /var/run/reboot-required.pkgs` | Display packages that requested a reboot, if available. |
| `sudo reboot` | Reboot the operating system immediately. |
| `sudo shutdown -r +10` | Schedule a reboot in 10 minutes. |
| `sudo shutdown -c` | Cancel a scheduled shutdown or reboot. |
| `who -b` | Display the last system boot time. |
| `uptime` | Display how long the system has been running. |
| `uname -r` | Display the currently running kernel version. |

#### Check if a Reboot Is Required

```bash
if [ -f /var/run/reboot-required ]; then
    echo "Reboot required"
    cat /var/run/reboot-required
else
    echo "No reboot required"
fi
```

### Update and Patching History

| Command | Description |
|---|---|
| `sudo cat /var/log/apt/history.log` | Display recent APT transaction history. |
| `sudo cat /var/log/apt/term.log` | Display APT installation terminal output. |
| `sudo cat /var/log/dpkg.log` | Display package installation and upgrade activity. |
| `grep " upgrade " /var/log/dpkg.log` | Display recently upgraded packages. |
| `grep " install " /var/log/dpkg.log` | Display recently installed packages. |
| `sudo zgrep " upgrade " /var/log/dpkg.log*` | Search current and rotated package logs for upgrades. |

### Automatic Updates and Security Patching

Ubuntu supports automatic package updates through the `unattended-upgrades` package and systemd timers.

| Command | Description |
|---|---|
| `systemctl status unattended-upgrades` | Check the unattended upgrades service. |
| `systemctl status apt-daily.timer` | Check the automatic package index refresh timer. |
| `systemctl status apt-daily-upgrade.timer` | Check the automatic upgrade timer. |
| `systemctl list-timers --all` | Display all scheduled systemd timers. |
| `sudo unattended-upgrade --dry-run --debug` | Simulate automatic updates with detailed output. |
| `sudo unattended-upgrade -v` | Manually execute unattended upgrades with verbose output. |
| `sudo journalctl -u apt-daily-upgrade.service` | Review automatic upgrade service logs. |

#### Configuration Files

| File | Description |
|---|---|
| `/etc/apt/apt.conf.d/20auto-upgrades` | Controls automatic update and upgrade frequency. |
| `/etc/apt/apt.conf.d/50unattended-upgrades` | Configures unattended upgrade behavior and allowed repositories. |
| `/var/log/unattended-upgrades/unattended-upgrades.log` | Contains unattended upgrade activity logs. |
| `/var/log/unattended-upgrades/unattended-upgrades-dpkg.log` | Contains package-level unattended upgrade logs. |

### Troubleshooting Package Updates

| Command | Description |
|---|---|
| `sudo apt check` | Check for broken package dependencies. |
| `sudo dpkg --audit` | Identify partially installed or inconsistent packages. |
| `sudo dpkg --configure -a` | Configure unpacked packages that have not been configured. |
| `sudo apt --fix-broken install` | Attempt to repair broken package dependencies. |
| `apt-cache policy <package>` | Display installed and candidate package versions and repositories. |
| `sudo journalctl -p err -b` | Display error-level and more severe logs from the current boot. |

### Post-Patching Validation

After installing updates and completing any required reboot, validate the operating system and application health.

```bash
# Verify operating system version
cat /etc/os-release

# Verify running kernel version
uname -r

# Verify system uptime
uptime

# Check for failed services
systemctl --failed

# Display running services
systemctl list-units --type=service --state=running

# Verify listening network ports
sudo ss -tulpn

# Check available disk space
df -h

# Check memory utilization
free -h

# Verify remaining available updates
apt list --upgradable

# Review system errors since the last boot
sudo journalctl -p err -b --no-pager
```

#### Post-Patching Checklist

- [ ] Package index refreshed.
- [ ] Available updates reviewed.
- [ ] Updates successfully installed.
- [ ] Reboot requirements checked.
- [ ] Server rebooted if required.
- [ ] Running kernel version verified.
- [ ] Critical application services verified.
- [ ] Security and monitoring agents verified.
- [ ] Failed systemd services investigated.
- [ ] Network connectivity verified.
- [ ] Patching history reviewed.

### Ubuntu Release Upgrades

Release upgrades are different from regular package updates. A release upgrade migrates the operating system to a newer Ubuntu release.

| Command | Description |
|---|---|
| `lsb_release -a` | Display the current Ubuntu release information. |
| `sudo do-release-upgrade -c` | Check whether a new Ubuntu release is available. |
| `sudo do-release-upgrade` | Upgrade to an available, supported Ubuntu release. |

> [!WARNING]
> Operating system release upgrades are major infrastructure changes. Verify application compatibility, backups, recovery procedures, and supported upgrade paths before proceeding.

### Production and Azure Considerations

> [!IMPORTANT]
> Always review available updates before installing them in production environments. Package upgrades may restart application services or require an operating system reboot.

When managing Ubuntu virtual machines in Microsoft Azure:

- Coordinate patching with approved maintenance windows.
- Verify backup and recovery procedures before major updates.
- Coordinate native Ubuntu automatic updates with Azure Update Manager.
- Review package dependencies before using `apt full-upgrade`.
- Avoid unattended reboots outside approved maintenance windows.
- Validate Azure Linux Agent, monitoring agents, and security agents after patching.
- Document patching results and investigate failed updates.

#### Azure Agent and Security Agent Validation

```bash
# Verify Azure Linux Agent
systemctl status walinuxagent

# Verify Azure Monitor Agent, if installed
systemctl status azuremonitoragent

# Verify Nessus Agent, if installed
systemctl status nessusagent

# Verify Nessus Agent connectivity
sudo /opt/nessus_agent/sbin/nessuscli agent status
```
