# Objective

The objective of this project is to update and configure the Raspberry Pi for headless utilization in future home lab projects.

# Procedures

## Initializing

1. Established an SSH connection to the Raspberry Pi to inspect its existing configuration.

2. Ran system diagnostic commands to identify the current operating system, memory, storage, and hardware specifications.

   | Command | Purpose |
   |---|---|
   | `cat /etc/os-release` | Identifies the installed operating system and version |
   | `df -h` | Displays storage utilization in a human-readable format |
   | `free -h` | Displays available and utilized memory |
   | `hostname -I` | Displays assigned IP addresses |
   | `cat /proc/device-tree/model` | Identifies the Raspberry Pi hardware model |
   | `vcgencmd measure_temp` | Displays CPU temperature |
   | `vcgencmd get_throttled` | Identifies power and thermal throttling conditions |

3. Inspection resulted in the decision to replace the outdated operating system and switch to Raspberry Pi OS Lite to conserve system resources.

## Updating OS

1. Downloaded [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

2. Attempted to access the microSD card using the laptop's integrated SD card reader. Windows failed to recognize the storage device.

3. Performed troubleshooting using the following:
   - Windows Disk Management
   - Windows Device Manager
   - PowerShell hardware detection commands
   - Windows and manufacturer driver updates

4. Bypassed the integrated card reader using an external USB microSD card reader. Verified successful storage detection using Disk Management.

5. Utilized Raspberry Pi Imager to perform a clean installation, replacing Debian 10 (Buster) with Raspberry Pi OS Lite (64-bit), based on Debian 13 (Trixie).

6. Configured the following settings prior to writing the OS image:

   | Setting | Configuration |
   |---|---|
   | Device | Raspberry Pi 4 |
   | Operating System | Raspberry Pi OS Lite (64-bit) |
   | Storage | 32 GB microSD |
   | Hostname | Custom hostname configured |
   | Time Zone | America/Chicago |
   | Keyboard Layout | US |
   | Network | Wi-Fi |
   | SSH | Enabled |
   | Raspberry Pi Connect | Disabled |

7. Successfully wrote the OS image to the microSD card, inserted the card into the Raspberry Pi, and powered on the device.

## SSH Connection

1. Established a remote connection using Windows PowerShell.

   ```powershell
   ssh <username>@<hostname>.local
   ```

2. Accepted the SSH host key and authenticated using the configured user credentials.

3. Verified successful remote access through the Linux command-line interface.

4. Confirmed network connectivity and the assigned IP address.

   ```bash
   hostname -I
   ```

## System Updates

1. Refreshed the package repository index.

   ```bash
   sudo apt update
   ```

2. Identified 14 packages requiring updates.

   ```bash
   apt list --upgradable
   ```

3. Installed available package updates.

   ```bash
   sudo apt upgrade
   ```

4. Rebooted the Raspberry Pi and reestablished the SSH connection.

   ```bash
   sudo reboot
   ```

5. Verified that no additional package updates were available.

   ```bash
   apt list --upgradable
   ```

6. Verified the Raspberry Pi EEPROM bootloader and USB controller firmware were up to date.

   ```bash
   sudo rpi-eeprom-update
   ```

7. Inspected the current bootloader configuration.

   ```bash
   vcgencmd bootloader_config
   ```

## System Validation

Performed diagnostic checks to establish a baseline for future home lab projects.

| Component | Result |
|---|---|
| Hardware | Raspberry Pi 4 Model B Rev 1.1 |
| Operating System | Raspberry Pi OS Lite (64-bit) |
| Distribution | Debian 13 (Trixie) |
| Architecture | ARM64 |
| Installed RAM | 2 GB |
| Available RAM | 1.6 GiB |
| Storage Capacity | 32 GB |
| Root Filesystem Utilization | 14% |
| Available Root Storage | 24 GB |
| CPU Temperature | 34.5°C |
| Throttling Status | 0x0 - No throttling detected |
| Bootloader Firmware | Up to date |
| USB Controller Firmware | Up to date |
| Remote Access | Operational |

## DHCP Reservation

1. Identified the current network configuration using the following commands:

   | Command | Purpose |
   |---|---|
   | `ip a` | Displays detailed network interface information |
   | `ip -br addr` | Displays summarized interface status and IP addresses |
   | `ip link show wlan0` | Identifies the wireless interface and MAC address |
   | `ip route` | Identifies the default gateway and routing information |

2. Accessed the router's administrative interface using the default gateway address.
3. Navigated to Advanced > Network Settings > IPv4 Address Distribution > Connection List.
4. Identified the Raspberry Pi by matching its IPv4 and MAC addresses.
5. Modified the existing DHCP lease by enabling Static Lease Type.
6. Verified that the lease type changed to Static and the expiration changed to Never.
7. Rebooted the Raspberry Pi using `sudo reboot`.
8. Verified that the reserved IPv4 address and default gateway remained unchanged.
9. Validated SSH connectivity using both the hostname and reserved IPv4 address.

# Results

Successfully configured a Raspberry Pi 4 Model B for headless utilization in future home lab projects.

- Installed Raspberry Pi OS Lite (64-bit).
- Updated operating system packages and verified bootloader firmware.
- Verified system memory, storage, temperature, and power health.
- Configured and validated remote access through SSH.
- Established a DHCP reservation for consistent IPv4 addressing.
- Verified network configuration following a system reboot.
- Diagnosed and resolved an SSH host key mismatch while maintaining host authentication security.

The Raspberry Pi is now operational and ready for future home lab projects.

## Troubleshooting
### SSH Host Key Mismatch
1. Attempted to establish an SSH connection using the reserved IPv4 address.
2. Received a "REMOTE HOST IDENTIFICATION HAS CHANGED" warning.
3. Identified the operating system reinstallation as the likely cause of the outdated SSH host keys.
4. Established an SSH connection using the previously trusted hostname.
5. Retrieved the current ED25519 host key fingerprint using:
   - `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`
6. Compared the retrieved fingerprint against the fingerprint displayed in the SSH warning.
7. Removed the outdated host key entries from the Windows known_hosts file using:
   - `ssh-keygen -R <IP_ADDRESS>`
8. Reestablished the SSH connection using the reserved IPv4 address.
9. Verified and accepted the new host key fingerprint.
10. Successfully authenticated and established remote access.

## Skills Demonstrated

- Linux system administration
- Windows hardware and driver troubleshooting
- Operating system installation and configuration
- SSH remote administration
- Linux package management
- Firmware verification
- System health monitoring
- Technical documentation
