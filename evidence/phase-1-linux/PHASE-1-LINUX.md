# Phase 1: Linux Infrastructure Foundation

## 1. Project Overview

Phase 1 focused on building and configuring the Linux infrastructure that will serve as the foundation for this DevOps and Cloud Engineering homelab.

The environment was deployed using VMware Workstation with Ubuntu Server 26.04.1 LTS.

## 2. Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Hypervisor | VMware Workstation |
| Server Operating System | Ubuntu Server 26.04.1 LTS |
| CPU | 4 vCPUs |
| Memory | 8 GB RAM |
| Virtual Disk | 100 GB |
| Filesystem | ext4 on LVM |
| Network Mode | VMware NAT |

## 3. Linux System Configuration

The Ubuntu Server installation was updated and configured with essential administration tools.

Tasks completed:

- Updated and upgraded system packages.
- Installed essential Linux administration utilities.
- Configured the system timezone to Africa/Johannesburg.
- Enabled and verified SSH service.
- Configured UFW firewall.
- Set default incoming traffic policy to deny.
- Allowed outgoing traffic.
- Allowed SSH connections.

## 4. Storage Management

The Ubuntu installation uses Logical Volume Manager (LVM).

The root logical volume was extended to utilise the available free volume group space.

Final storage allocation:

- Root logical volume: approximately 98 GB.
- Filesystem: ext4.
- Storage expansion verified using `df -h /`.

## 5. Network Configuration

The virtual machine uses VMware NAT networking.

| Network Component | Configuration |
|---|---|
| Network Interface | ens33 |
| IP Address | 192.168.70.136/24 |
| Gateway | 192.168.70.2 |
| DNS | 192.168.70.2 |

Network connectivity and DNS resolution were verified.

## 6. SSH Remote Administration

SSH was configured to allow secure remote administration.

Tasks completed:

- Enabled SSH service.
- Generated an Ed25519 SSH key.
- Configured public key authentication from Windows to Ubuntu.
- Configured SSH authentication from Ubuntu to GitHub.
- Verified GitHub SSH authentication successfully.

## 7. Firewall Configuration

UFW was enabled and verified.

Security configuration:

- Default incoming policy: Deny.
- Default outgoing policy: Allow.
- SSH access: Allowed.

## 8. Verification

The following Linux commands were used during infrastructure validation:

```bash
cat /etc/os-release
ip addr
ip route
resolvectl status
df -h /
lsblk
sudo ufw status verbose
sudo systemctl status ssh
```

## 9. Phase Outcome

The Ubuntu Server infrastructure is installed, configured and ready to support the next stages of the DevOps homelab.

**Status: COMPLETED**

## 10. Next Phase

Phase 3: Application Development.

The project will continue with application development, containerisation, infrastructure automation, CI/CD and cloud technologies.

---

This document records practical work completed in a personal learning environment. It does not represent production infrastructure experience.
