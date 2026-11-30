# Linux Server Hardening on Ubuntu 22.04

A practical Linux security exercise using an Ubuntu Server virtual machine in VirtualBox. The project applies foundational host-hardening controls for account access, SSH, firewall rules, brute-force protection, and network exposure.

## Project objectives

- Keep the operating system updated.
- Apply least privilege for administrative access.
- Restrict remote administration through SSH configuration.
- Limit inbound network traffic with UFW.
- Enable Fail2Ban as a host-based brute-force protection service.
- Use Nmap to inspect exposed ports and validate the firewall configuration.

## Lab environment

| Item | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating system | Ubuntu Server 22.04 |
| Network mode | Bridged Adapter |
| Administration | SSH from the host machine |
| Firewall | UFW |
| Intrusion prevention | Fail2Ban |
| Port inspection | Nmap |

## Security architecture

```mermaid
flowchart TD
    HOST[Administrator workstation] -->|SSH key, TCP 2222| UFW[UFW firewall]
    INTERNET[Other network hosts] -->|Inbound traffic| UFW
    UFW --> SSH[SSH service]
    SSH --> USER[Non-root sudo user]
    F2B[Fail2Ban] -. monitors authentication logs .-> SSH
    NMAP[Nmap from test host] -->|Port scan| UFW
```

This is a single-VM lab. The diagram illustrates the intended control relationships, not a separate production network design.

## Hardening steps

### 1. Update installed packages

Updated package metadata and installed available package updates:

```bash
sudo apt update
sudo apt upgrade -y
```

Keeping the operating system patched helps address known vulnerabilities in installed packages.

### 2. Create a non-root administrative user

Created a dedicated user and added it to the sudo group:

```bash
sudo adduser solomon
sudo usermod -aG sudo solomon
```

This supports day-to-day administration without logging in directly as root. The user must sign out and back in for new group membership to apply to a fresh login session.

### 3. Harden SSH access

Edited the SSH daemon configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

The settings used in the lab included:

```text
PermitRootLogin no
Port 2222
PasswordAuthentication no
```

These settings disable direct root login, move the SSH listener to TCP port 2222, and disable password-based SSH authentication.

**Important operational precaution:** Before disabling password authentication, confirm that key-based login works for the intended user. Keep the current SSH session open while testing a second session. Also confirm that the firewall allows the new SSH port before reloading SSH.

Validate the SSH configuration before applying it:

```bash
sudo sshd -t
```

After a successful validation, reload the service:

```bash
sudo systemctl reload ssh
sudo systemctl status ssh
```

Connect from the host using the configured port and an authorized private key:

```bash
ssh -p 2222 solomon@SERVER_IP
```

Replace `SERVER_IP` with the VM's actual address. The private key should remain on the administrator's workstation and must not be committed to this repository.

### 4. Configure UFW

Allowed SSH traffic on the configured port and enabled the firewall:

```bash
sudo ufw allow 2222/tcp
sudo ufw enable
sudo ufw status verbose
```

The project notes describe allowing only required inbound services. If the server needs to host a website, add HTTP and HTTPS rules deliberately:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Do not open ports that are not required by the workload. Review the active rules after making changes.

![UFW status](screenshots/UFW%20status.png)

### 5. Install and enable Fail2Ban

Installed Fail2Ban and enabled its service:

```bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl status fail2ban
```

Fail2Ban monitors configured log sources and can temporarily ban source addresses after repeated authentication failures. Installing and enabling the service is only the first step: a production configuration should verify the active jail, log backend, thresholds, ban duration, and SSH port.

Inspect the active jail status where configured:

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

The `sshd` jail command is relevant only if that jail is enabled in the local Fail2Ban configuration.

![Fail2Ban status](screenshots/fail2ban%20status.png)

### 6. Scan exposed ports with Nmap

Installed Nmap:

```bash
sudo apt install nmap -y
```

Scanned the VM from the host or another machine on the lab network:

```bash
nmap SERVER_IP
```

Replace `SERVER_IP` with the Ubuntu VM's IP address. Compare the discovered ports with the services intentionally exposed through UFW. A scan from another host is useful because it tests what is reachable over the network rather than only inspecting local firewall rules.

![Nmap scan](screenshots/nmap%20scan.png)

### 7. Verify SSH access from the host

The repository includes evidence of SSH access from the host to the VM:

![SSH login from host to VM](screenshots/ssh%20login%20from%20host%20to%20VM.png)

## Validation checklist

| Control | Validation |
|---|---|
| Package updates | Run `sudo apt update` and review pending updates |
| Non-root administrator | Confirm the user is in the sudo group with `id solomon` |
| SSH configuration | Run `sudo sshd -t` |
| SSH service | Check `sudo systemctl status ssh` |
| UFW | Run `sudo ufw status verbose` |
| Fail2Ban | Check `sudo fail2ban-client status` |
| Network exposure | Run Nmap from another host and review open ports |

## Troubleshooting and safety notes

- **SSH connection refused or timed out:** Check the VM IP, VirtualBox network mode, SSH service status, and UFW rule for TCP 2222.
- **SSH authentication fails:** Confirm the correct public key is in the user's `~/.ssh/authorized_keys`, check file ownership and permissions, and inspect `/var/log/auth.log`.
- **Risk of losing remote access:** Keep an existing session open until a second SSH connection succeeds after the configuration change.
- **Fail2Ban does not show an SSH jail:** Check the installed jail configuration and whether the `sshd` jail is enabled; enabling the service alone does not prove that SSH protection is active.
- **Unexpected open ports:** Identify the listening process with `sudo ss -tulpn` and remove or restrict services that are not needed.

## Security practices and possible improvements

- Use SSH keys and protect private keys with appropriate local permissions.
- Keep the SSH server and operating system patched.
- Restrict SSH access to trusted source IP ranges where practical.
- Configure and test the Fail2Ban SSH jail explicitly.
- Enable centralized logging and monitoring for security events.
- Consider unattended security updates after testing their operational impact.
- Back up important configuration files before making changes.
- For production systems, use cloud network controls or a VPN/bastion design where appropriate, in addition to host-level controls.

## Skills demonstrated

- Ubuntu Linux administration
- User and sudo privilege management
- SSH daemon configuration
- UFW host firewall
- Fail2Ban service management
- Nmap port scanning
- Basic security validation and troubleshooting

## Key learning

Linux server hardening is a layered process. Account controls, SSH configuration, firewall rules, intrusion-prevention tools, patching, and network testing complement one another. A secure configuration should be validated from both the server and an external client, while preserving a recovery path to avoid accidental administrative lockout.
