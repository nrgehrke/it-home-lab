
# Objective

The objective of this project is to improve the security of the Raspberry Pi by implementing SSH public key authentication, disabling password-based SSH authentication, and preventing direct remote root login.

# Procedures

## Initializing

1. Established an SSH connection to the Raspberry Pi using Windows PowerShell.
2. Inspected the local SSH directory to identify existing authentication keys.

| Command | Purpose |
|---|---|
| `Get-ChildItem -Force ~/.ssh` | Displays the contents of the local SSH directory, including hidden files. |
| `dir ~/.ssh` | Lists the contents of the SSH directory. |

3. Confirmed that no existing client authentication key pairs were present.

## Generating SSH Keys

1. Generated an ED25519 SSH key pair using OpenSSH.

   ```powershell
   ssh-keygen -t ed25519
   ```

2. Protected the private key with a passphrase.
3. Verified successful creation of both key files.

| File | Purpose |
|---|---|
| `id_ed25519` | Private key retained on the client workstation. |
| `id_ed25519.pub` | Public key transferred to the remote server. |
| `known_hosts` | Stores previously trusted SSH server identities. |

## Transferring the Public Key

1. Transferred the public key from the Windows workstation to the Raspberry Pi.

   ```powershell
   Get-Content ~/.ssh/id_ed25519.pub | ssh username@hostname.local "umask 077; mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
   ```

| Command Component | Purpose |
|---|---|
| `Get-Content` | Reads the public key file. |
| `\|` | Passes output to another command. |
| `ssh` | Establishes a remote connection. |
| `umask 077` | Restricts default permissions for newly created files and directories. |
| `mkdir -p` | Creates a directory if it does not already exist. |
| `&&` | Executes the next command if the preceding command succeeds. |
| `cat` | Reads the incoming public key data. |
| `>>` | Appends data to an existing file or creates the file if necessary. |
| `authorized_keys` | Stores public keys authorized to authenticate to the account. |

## Verifying File Permissions

1. Inspected the SSH directory and authorized keys file.

   ```bash
   ls -ld ~/.ssh
   ls -l ~/.ssh/authorized_keys
   ```

2. Verified appropriate ownership and permissions.

| Resource | Permissions | Access |
|---|---|---|
| `.ssh` | 700 | Owner read, write, and execute. |
| `authorized_keys` | 600 | Owner read and write. |

3. Confirmed that no permission modifications were necessary.

## Verifying Public Key Authentication

1. Established a new SSH connection using public key authentication exclusively.

   ```powershell
   ssh -v -o PreferredAuthentications=publickey username@hostname.local
   ```

2. Reviewed verbose diagnostic output.
3. Confirmed successful authentication using the public key.

   ```text
   Authenticated to hostname.local (...) using "publickey".
   ```

## Inspecting SSH Server Configuration

1. Reviewed the effective SSH server authentication settings.

   ```bash
   sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
   ```

2. Identified the following initial configuration.

| Configuration | Initial Value |
|---|---|
| PubkeyAuthentication | yes |
| PasswordAuthentication | yes |
| KbdInteractiveAuthentication | no |
| PermitRootLogin | without-password |

3. Inspected supplemental configuration files.

   ```bash
   ls -la /etc/ssh/sshd_config.d/
   ```

4. Identified an existing cloud-init configuration enabling password authentication.

   ```bash
   sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
   ```

5. Reviewed active settings in the primary SSH configuration file, excluding comments and blank lines.

   ```bash
   sudo grep -Ev '^\s*#|^\s*$' /etc/ssh/sshd_config
   ```

6. Confirmed that supplemental configuration files were included before other active settings.

## SSH Server Hardening

1. Created a supplemental configuration file to preserve the original system configuration.

   ```bash
   sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
   ```

2. Implemented the following security settings.

   ```text
   # SSH Security Hardening

   PubkeyAuthentication yes
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   PermitRootLogin no
   ```

| Configuration | Purpose |
|---|---|
| PubkeyAuthentication | Enables public key authentication. |
| PasswordAuthentication | Disables SSH account password authentication. |
| KbdInteractiveAuthentication | Disables keyboard-interactive authentication. |
| PermitRootLogin | Prevents direct remote root login. |

3. Used the filename `10-hardening.conf` to establish precedence over `50-cloud-init.conf`.

OpenSSH processes included configuration files in lexical order and generally uses the first obtained value for each setting. This allowed the security policy to take precedence without modifying the original configuration files.

## Configuration Validation

1. Validated SSH configuration syntax.

   ```bash
   sudo sshd -t
   ```

2. Verified the effective configuration.

   ```bash
   sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
   ```

3. Confirmed all settings matched the intended security policy.
4. Reloaded the SSH service.

   ```bash
   sudo systemctl reload ssh
   ```

5. Verified the service remained operational.

   ```bash
   sudo systemctl status ssh
   ```

Existing SSH sessions were maintained throughout the configuration process to provide continued administrative access if troubleshooting was required.

## Authentication Testing

### Positive Test

Established an SSH connection using public key authentication.

```powershell
ssh -o PreferredAuthentications=publickey username@hostname.local
```

Result: Successful authentication.

### Negative Test

Attempted to establish an SSH connection using password authentication exclusively.

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password username@hostname.local
```

Result: Authentication rejected.

```text
Permission denied (publickey).
```

## Private Key Passphrase Management

1. Updated the private key passphrase to ensure it was different from the Linux account password.

   ```powershell
   ssh-keygen -p -f ~/.ssh/id_ed25519
   ```

2. Confirmed that the existing key pair remained functional.
3. Successfully established an SSH connection using the updated passphrase.

# Results

Successfully implemented SSH public key authentication and hardened the Raspberry Pi's remote authentication configuration.

| Security Control | Initial State | Final State |
|---|---|---|
| Public Key Authentication | Enabled | Enabled |
| Password Authentication | Enabled | Disabled |
| Keyboard-Interactive Authentication | Disabled | Disabled |
| Direct Root Login | Key authentication permitted | Disabled |
| Private Key Protection | No client key pair | Passphrase protected |
| SSH Service | Operational | Operational |

The Raspberry Pi remains accessible through SSH using public key authentication while rejecting password-based remote authentication attempts.

# Troubleshooting

## Configuration Permission Denied

1. Attempted to inspect the effective SSH server configuration without elevated privileges.

   ```bash
   sshd -T
   ```

2. Received a permission denied error when accessing `50-cloud-init.conf`.
3. Identified that the configuration file was owned by root and restricted to permission level 600.
4. Resolved the issue by executing the command with elevated privileges.

   ```bash
   sudo sshd -T
   ```

## Preventing Administrative Lockout

- Maintained existing SSH sessions during configuration changes.
- Verified public key authentication before disabling password authentication.
- Validated configuration syntax before reloading the SSH service.
- Performed positive and negative authentication testing after applying changes.
- Preserved original configuration files to simplify potential rollback.

# Skills Demonstrated

- Linux system administration
- Windows PowerShell
- SSH remote administration
- Public key cryptography
- ED25519 key management
- Linux file permissions and ownership
- Authentication and access control
- Server security hardening
- Configuration file management
- Configuration precedence
- Systemd service management
- Positive and negative security testing
- Technical troubleshooting
- Technical documentation
