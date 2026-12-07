# ThinkPad Linux Deployment

## Objective

Repurpose a Lenovo ThinkPad as a Linux-based home lab system to develop practical skills in operating system deployment, system administration, network configuration, troubleshooting, and remote access security.

## Procedures
### 1. Installation Media Preparation

- Downloaded the Debian 13 (Trixie) 64-bit XFCE live ISO.
- Verified the downloaded ISO checksum to confirm file integrity.
- Created a bootable USB drive using Rufus.
- Configured the ThinkPad to boot from the USB drive.
- Booted into the Debian live desktop environment.
- Verified installation media integrity before proceeding with installation.

Commands used:

```bash
cd /run/live/medium
sha256sum -c SHA256SUMS
echo $?
```

- `cd` - Changes the current working directory.
- `sha256sum -c` - Validates files against their recorded SHA-256 checksums.
- `echo $?` - Displays the exit status of the previous command.

An exit status of `0` confirmed successful checksum validation.

### 2. Operating System Installation

- Launched the Calamares installer from the Debian live desktop environment.
- Configured regional, time zone, and keyboard settings.
- Selected the internal SSD as the installation destination.
- Selected the erase disk option to replace the existing Windows operating system.
- Reviewed the proposed partition layout before confirming installation.
- Configured the system hostname, local user account, and authentication credentials.
- Completed the installation and rebooted into Debian 13 XFCE.

### 3. Storage and Partition Validation

Verified the storage configuration and partition layout following installation.

Commands used:

```bash
lsblk
lsblk -f
```

- `lsblk` - Displays block devices, partitions, sizes, and mount points.
- `-f` - Displays additional filesystem information.

Verified partition layout:

| Partition | Size | Filesystem | Purpose |
|---|---|---|---|
| /dev/sda1 | 300 MiB | FAT32 | EFI boot partition |
| /dev/sda2 | 230 GiB | ext4 | Root filesystem |
| /dev/sda3 | 8.2 GiB | Swap | Virtual memory |

Confirmed that Debian was installed on the internal SSD, all expected partitions were present, and the system successfully booted without the installation media.

### 4. Initial System Health Validation

Performed an initial system health assessment to identify hardware, driver, and kernel errors following the operating system installation.

Command used:

```bash
sudo dmesg -l err,crit,alert,emerg
```

- `sudo` - Executes the command with administrative privileges.
- `dmesg` - Displays kernel messages.
- `-l` - Filters messages by severity level.
- `err` - Error conditions.
- `crit` - Critical conditions.
- `alert` - Conditions requiring immediate attention.
- `emerg` - Emergency conditions.

Identified two kernel messages:

| Finding | Assessment |
|---|---|
| SGX disabled or unsupported by BIOS | Not required for intended home lab operations. |
| Bluetooth supported features failed (-16) | Potential Bluetooth initialization issue. |

No storage-related errors were identified during the initial kernel error inspection.

Further investigation of the SGX and Bluetooth messages was deferred because neither feature was required for the intended home lab operations.

The initial findings established a baseline for comparison following operating system updates.

### 5. Network Configuration and Validation

Configured wireless network connectivity using NetworkManager and performed layered connectivity testing to validate network functionality.

#### Wireless Network Configuration

Identified available network interfaces and wireless networks.

Commands used:

```bash
ip -br addr
nmcli device status
nmcli device wifi
```

- `ip -br addr` - Displays network interfaces and assigned IP addresses in a brief format.
- `nmcli device status` - Displays network device types and connection states.
- `nmcli device wifi` - Lists available wireless networks.

Established a wireless connection using NetworkManager.

```bash
nmcli --ask device wifi connect "<SSID>"
```

- `--ask` - Prompts for required authentication credentials without including the password in the command.
- `connect` - Establishes a connection to the specified wireless network.

Verified successful IP address assignment through DHCP.

#### Network Connectivity Validation

Performed sequential connectivity tests to validate local networking, external connectivity, and DNS resolution.

Commands used:

```bash
ip route
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
ping -c 4 google.com
```

- `ip route` - Displays the routing table and default gateway.
- `ping` - Tests network reachability using ICMP echo requests.
- `-c 4` - Limits the test to four requests.

Validation results:

| Test | Result |
|---|---|
| Wireless interface detection | Passed |
| Wireless network connection | Passed |
| DHCP address assignment | Passed |
| Default gateway configuration | Passed |
| Local network connectivity | Passed |
| External network connectivity | Passed |
| DNS resolution | Passed |

All connectivity tests completed successfully, confirming network functionality.

This layered validation approach allows network connectivity issues to be isolated to local networking, external connectivity, or name resolution.

### 6. System Clock Configuration

Inspected the system clock configuration and identified an incorrect system time and unavailable automatic time synchronization service.

Commands used:

```bash
timedatectl
sudo timedatectl set-time "YYYY-MM-DD HH:MM:SS"
sudo apt update
```

- `timedatectl` - Displays system time, time zone, and synchronization status.
- `set-time` - Manually adjusts the system clock.
- `apt update` - Refreshes package repository information.

After correcting the system clock, installed and configured automatic time synchronization to maintain accurate system time.

```bash
sudo apt install systemd-timesyncd
sudo systemctl enable --now systemd-timesyncd
timedatectl
```

- `systemd-timesyncd` - Lightweight network time synchronization service.
- `systemctl enable` - Configures a service to start automatically at boot.
- `--now` - Starts the service immediately.

Verified that the NTP service was active and the system clock was synchronized.

### 7. Operating System Updates

Refreshed package repository information, reviewed available package updates, and installed system updates.

Commands used:

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
sudo reboot
```

- `apt update` - Refreshes the local package index.
- `apt list --upgradable` - Displays packages with available updates.
- `apt upgrade` - Installs available updates without removing existing packages.
- `reboot` - Restarts the operating system.

#### Post-Update Validation

Performed another kernel error inspection following the system reboot.

```bash
sudo dmesg -l err,crit,alert,emerg
```

Compared the results against the initial system health baseline.

- No new kernel errors were identified.
- Previously identified SGX and Bluetooth messages remained unchanged.
- The operating system successfully restarted following package updates.

### 8. DHCP Reservation

Configured a DHCP reservation through the network router to ensure the ThinkPad consistently receives the same IPv4 address for remote administration.

#### Network Information Collection

Identified the wireless interface's assigned IPv4 address and MAC address.

Command used:

```bash
ip addr show wlp3s0
```

- `ip addr show` - Displays network interface addressing information.
- `wlp3s0` - Specifies the wireless network interface.
- `inet` - Identifies the assigned IPv4 address.
- `link/ether` - Identifies the interface's MAC address.

#### Router Configuration

- Accessed the router's administrative interface.
- Located the ThinkPad within the DHCP lease table.
- Converted the existing dynamic lease to a reserved lease.
- Saved the configuration.

#### Reservation Validation

Rebooted the system and verified that the assigned IPv4 address remained unchanged.

Commands used:

```bash
sudo reboot
ip -br addr
```

Successfully verified that the DHCP reservation persisted following a system reboot.

A DHCP reservation was selected instead of manually configuring a static IP address on the operating system to maintain centralized network address management and reduce the potential for IP address conflicts.

### 9. SSH Server Configuration

Installed and configured OpenSSH Server to enable remote administration of the ThinkPad from the primary Windows workstation.

#### Installation and Service Validation

Commands used:

```bash
sudo apt install openssh-server
systemctl status ssh
```

- `openssh-server` - Provides secure remote access to the Linux system.
- `systemctl status ssh` - Displays the SSH service status and startup configuration.

Verified that the SSH service was active, running, and enabled to start automatically at boot.

#### SSH Host Identity Verification

Retrieved the server's ED25519 public host key fingerprint before establishing the initial remote connection.

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

- `ssh-keygen` - SSH key management utility.
- `-l` - Displays the key fingerprint.
- `-f` - Specifies the key file.

#### Remote Connection Validation

Established an SSH connection from the Windows workstation using PowerShell.

```powershell
ssh <USERNAME>@<HOSTNAME>.local
```

Compared the fingerprint presented by the SSH client against the fingerprint retrieved directly from the ThinkPad before accepting the host identity.

Authenticated using the Linux user account credentials and verified the remote system's identity.

```bash
hostname
```

Successfully established and validated remote terminal access from the Windows workstation.

### 10. SSH Key Authentication

Configured public key authentication to provide secure remote access without relying on the Linux user account password.

#### Public Key Deployment

Reused the existing ED25519 key pair previously generated on the Windows workstation during the Raspberry Pi configuration project.

Transferred the public key to the ThinkPad using PowerShell.

```powershell
Get-Content ~/.ssh/id_ed25519.pub | ssh <USERNAME>@<HOSTNAME>.local "umask 077; mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

- `Get-Content` - Reads the contents of the public key file.
- `umask 077` - Restricts permissions on newly created files and directories.
- `mkdir -p` - Creates the specified directory if it does not already exist.
- `&&` - Executes the subsequent command only if the preceding command succeeds.
- `cat >>` - Appends the public key to the authorized keys file.
- `authorized_keys` - Stores public keys permitted to authenticate to the user account.

The private key remained securely stored on the Windows workstation and was not transferred to the remote system.

#### Authentication Validation

Established a new SSH connection using verbose output to verify the authentication method.

```powershell
ssh -v <USERNAME>@<HOSTNAME>.local
```

- `-v` - Enables verbose output for connection and authentication diagnostics.

Confirmed successful public key authentication through the SSH diagnostic output.

The existing SSH key pair was reused to simplify centralized administration of multiple home lab systems. The private key was protected by a passphrase.

Public key authentication was successfully validated before proceeding with SSH security hardening.

### 11. SSH Security Hardening

Implemented SSH security controls to restrict remote access to public key authentication and prevent direct root login.

#### Baseline Configuration

Inspected the effective SSH server configuration before implementing security changes.

```bash
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

- `sshd -T` - Displays the effective SSH server configuration.
- `grep -E` - Filters output using extended regular expressions.
- `^` - Matches the beginning of a line.

Inspected the supplemental configuration directory for existing configuration files.

```bash
ls -l /etc/ssh/sshd_config.d/
```

Confirmed that no existing supplemental configuration files were present.

#### Security Configuration

Created a separate SSH configuration file to implement security controls without modifying the original configuration file.

```bash
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```

Applied the following settings:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

| Configuration | Original Value | Configured Value |
|---|---|---|
| PubkeyAuthentication | yes | yes |
| PasswordAuthentication | yes | no |
| KbdInteractiveAuthentication | no | no |
| PermitRootLogin | without-password | no |

#### Configuration Validation

Validated the configuration syntax and verified that the intended security settings were reflected in the effective server configuration.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

- `sshd -t` - Validates SSH configuration syntax.
- `sshd -T` - Displays effective SSH configuration settings.

After successful validation, reloaded the SSH service.

```bash
sudo systemctl reload ssh
```

Maintained an existing SSH session throughout the configuration and testing process to prevent accidental loss of remote access.

#### Positive Authentication Test

Established a new SSH connection from the Windows workstation.

```powershell
ssh <USERNAME>@<HOSTNAME>.local
```

Confirmed that public key authentication remained functional after applying the security configuration.

#### Negative Authentication Test

Attempted to establish an SSH connection using password authentication while explicitly disabling public key authentication on the client.

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password <USERNAME>@<HOSTNAME>.local
```

- `-o` - Specifies a temporary SSH client configuration option.
- `PubkeyAuthentication=no` - Disables public key authentication for the connection attempt.
- `PreferredAuthentications=password` - Restricts the attempted authentication method to password authentication.

Received the expected authentication rejection.

#### Security Validation Results

| Security Control | Validation Method | Result |
|---|---|---|
| Public key authentication | Connection test | Passed |
| Password authentication disabled | Negative connection test | Passed |
| Keyboard-interactive authentication disabled | Configuration inspection | Passed |
| Direct root login disabled | Configuration inspection | Passed |
| Configuration syntax | Syntax validation | Passed |

Successfully hardened the SSH server while maintaining authorized remote access.

### 12. Final System Validation

Performed a comprehensive system assessment following operating system deployment, network configuration, and SSH security hardening.

Commands used:

```bash
hostnamectl
uptime
free -h
df -h
timedatectl
systemctl --failed
systemctl is-enabled ssh
```

| Command | Purpose |
|---|---|
| `hostnamectl` | Displays hostname, operating system, kernel, and architecture information. |
| `uptime` | Displays system uptime and load averages. |
| `free -h` | Displays memory and swap utilization in human-readable units. |
| `df -h` | Displays filesystem capacity and utilization in human-readable units. |
| `timedatectl` | Displays system time and synchronization status. |
| `systemctl --failed` | Identifies failed system services. |
| `systemctl is-enabled ssh` | Verifies SSH service startup configuration. |

#### Final Validation Results

| Validation Area | Result |
|---|---|
| Operating system configuration | Passed |
| System uptime and load | Passed |
| Memory and swap utilization | Passed |
| Filesystem utilization | Passed |
| Automatic time synchronization | Passed |
| System service health | Passed |
| SSH automatic startup | Passed |

No additional issues were identified during final system validation.

Previously identified SGX and Bluetooth kernel messages remained documented exceptions and did not interfere with intended home lab operations.

The ThinkPad was successfully deployed as an operational Linux home lab system with persistent network addressing, automatic time synchronization, and hardened remote access.

## Results

Successfully repurposed a Lenovo ThinkPad into a functional Linux-based home lab system capable of secure remote administration.

Key accomplishments:

- Replaced the existing Windows operating system with Debian 13 XFCE.
- Validated disk partitioning, filesystem configuration, and system health.
- Established wireless network connectivity and verified local networking, internet access, and DNS resolution.
- Diagnosed and resolved a package repository signature verification failure.
- Implemented automatic system time synchronization.
- Installed operating system updates and validated post-update system health.
- Configured a persistent IPv4 address through DHCP reservation.
- Established remote administration from a Windows workstation using SSH.
- Implemented ED25519 public key authentication.
- Disabled password authentication, keyboard-interactive authentication, and direct root login.
- Validated SSH security controls through configuration inspection and authentication testing.

The ThinkPad now serves as an additional Linux system within the home lab environment, providing a platform for future system administration, networking, cybersecurity, and automation projects.

Two non-blocking kernel messages related to Intel SGX and Bluetooth remain documented for future investigation if required.

## Troubleshooting

### Issue 1: Installation Media Read Errors

**Symptoms:**

- Repeated SQUASHFS read errors during the Debian live environment session.
- Input/output errors associated with the loop device.
- NetworkManager commands failed to execute due to input/output errors.

**Diagnosis:**

Kernel error messages indicated that the system was unable to reliably read data from the live installation media.

**Corrective Actions:**

- Recreated the bootable USB drive using Rufus.
- Rebooted into the Debian live environment.
- Repeated installation media integrity checks.
- Inspected kernel messages for additional filesystem and input/output errors.

**Validation Commands:**

```bash
sudo dmesg | grep -Ei 'squashfs|I/O error'
cd /run/live/medium
sha256sum -c SHA256SUMS
echo $?
```

**Resolution:**

Installation media checksum validation completed successfully with an exit status of 0. No additional SQUASHFS read or input/output errors were identified. NetworkManager commands executed successfully, allowing the operating system installation to proceed.

**Status:** Resolved

---

### Issue 2: Package Repository Signature Verification Failure

**Symptoms:**

- Package repository updates failed when executing `sudo apt update`.
- Repository signature verification reported that signatures were not yet valid.
- Available package updates could not be reliably determined.

**Diagnosis:**

Inspected the system clock using `timedatectl` and identified an incorrect system time. Automatic time synchronization was also unavailable.

The incorrect system clock caused valid repository signatures to appear as though they had been generated in the future.

**Corrective Actions:**

- Manually corrected the system date and time.
- Retried the package repository update.
- Installed the `systemd-timesyncd` service.
- Enabled automatic time synchronization and service startup at boot.
- Verified successful clock synchronization.

**Validation Commands:**

```bash
timedatectl
sudo apt update
```

**Resolution:**

Package repository signature verification completed successfully after correcting the system clock. Automatic time synchronization was implemented to prevent recurrence.

The issue was resolved without disabling or bypassing package repository security controls.

**Status:** Resolved

---

### Issue 3: SGX and Bluetooth Kernel Messages

**Symptoms:**

The following messages were identified during kernel error inspection:

- SGX disabled or unsupported by BIOS.
- Bluetooth supported features failed (-16).

**Diagnosis:**

- Intel Software Guard Extensions (SGX) was unavailable or disabled.
- The Bluetooth message indicated a potential device initialization issue.

**Corrective Actions:**

- Recorded both messages during initial system health validation.
- Installed available operating system updates.
- Rebooted the system and repeated kernel error inspection.
- Compared post-update results against the initial system health baseline.

**Validation Command:**

```bash
sudo dmesg -l err,crit,alert,emerg
```

**Outcome:**

Both messages remained present following operating system updates. Neither prevented the system from performing its intended home lab functions.

Further investigation was deferred because SGX and Bluetooth functionality were not required for current operations.

**Status:** Deferred - Non-blocking

## Skills Demonstrated

### Linux System Administration

- Operating system installation and configuration
- Disk partitioning and filesystem validation
- APT package management
- System service configuration and management
- Kernel log analysis
- System resource monitoring
- Network time synchronization (NTP)

### Networking

- Wireless network configuration using NetworkManager
- Network interface and routing table analysis
- DHCP reservation configuration
- TCP/IP connectivity validation
- DNS resolution testing
- Layered network troubleshooting

### Cybersecurity

- OpenSSH server configuration
- SSH host fingerprint verification
- ED25519 public key authentication
- SSH security hardening
- Authentication and access control management
- Security configuration validation
- Positive and negative authentication testing
- Installation media integrity verification

### Troubleshooting and Documentation

- Systematic problem identification and diagnosis
- Root cause analysis
- Baseline and post-change validation
- Corrective action implementation
- Risk assessment and issue prioritization
- Technical documentation
- Configuration and change management

