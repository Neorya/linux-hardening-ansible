# Linux Hardening & Automated Server Provisioning (Ansible + Vagrant)

CIS-aligned, reproducible Linux server hardening lab built with **Ansible** and **Vagrant** (Ubuntu 24.04 LTS). Provisions a clean VM into a hardened production server with automated SSH security, default-deny `iptables`, kernel & `systemd` sandboxing, `auditd` monitoring, and encrypted incremental backups via `restic` + `systemd` timers.

## Architecture

```mermaid
flowchart LR
    Host["Control Node (Ansible, nmap, ssh-audit)"] -->|SSH / Ansible| VM["srv-hardened (Ubuntu 24.04 VM)"]
    subgraph VM ["Target Server (192.168.56.10)"]
        FW["iptables / ip6tables (Default-Deny)"] --> SSH["OpenSSH (Key-only) + Fail2ban"]
        FW --> NGINX["Nginx (systemd sandboxed)"]
        SYS["sysctl Kernel Hardening"]
        AUD["auditd Security Rules"]
        BKP["restic Encrypted Backup (systemd timer)"]
    end
```

## Roles Included

| Role | What It Configures |
| :--- | :--- |
| `base` | Automatic security updates (`unattended-upgrades`), `chrony`, dedicated `sysadmin` user, `lynis` |
| `ssh_hardening` | Key-only SSH (Ed25519), no root/password login, modern ciphers (`ssh-audit` clean), `Fail2ban` |
| `firewall` | Persistent IPv4/IPv6 default-deny `iptables`, SSH rate-limiting, dropped packet logging |
| `kernel_systemd` | CIS `sysctl` kernel/network protections + strict `systemd` sandboxing override for `nginx` |
| `auditd` | Real-time audit rules on `/etc/passwd`, `/etc/shadow`, `/etc/sudoers`, SSH/firewall configs, `sudo` |
| `backup` | Encrypted incremental `restic` backups scheduled via `systemd` timer + retention/prune/check |

## Prerequisites (Fedora / Ubuntu)

On Fedora:
```bash
sudo dnf install -y ansible vagrant virtualbox nmap
pip install --user ssh-audit ansible-lint yamllint
```

> If you prefer **KVM/libvirt** on Fedora instead of VirtualBox, install `vagrant-libvirt` and update `ansible_ssh_private_key_file` in `inventory/hosts.ini`.

## Quickstart & Before/After Audit

1. **Boot a clean Ubuntu 24.04 VM:**
   ```bash
   vagrant up
   ```

2. **Capture the BEFORE baseline (before running Ansible):**
   ```bash
   # On the VM:
   vagrant ssh -c "sudo apt-get update && sudo apt-get install -y lynis && sudo lynis audit system --quick"

   # From the host:
   nmap -sV 192.168.56.10
   ssh-audit 192.168.56.10
   ```

3. **Run the hardening playbook:**
   ```bash
   ansible-playbook playbooks/site.yml
   ```

4. **Capture the AFTER results:**
   ```bash
   # On the VM:
   vagrant ssh -c "sudo lynis audit system --quick"
   vagrant ssh -c "systemd-analyze security nginx.service"
   vagrant ssh -c "sudo iptables -L -n -v"
   vagrant ssh -c "sudo systemctl list-timers restic-backup.timer"

   # From the host:
   nmap -sV 192.168.56.10
   ssh-audit 192.168.56.10
   ```

5. **Test encrypted backup & restore:**
   ```bash
   vagrant ssh -c "sudo systemctl start restic-backup.service && sudo restic -r /var/backups/restic-repo --password-file /root/.restic-password snapshots"
   ```

## Before vs After Audit Results *(fill after running your lab)*

| Check / Tool | Before Hardening | After Hardening |
| :--- | :--- | :--- |
| **Lynis Hardening Index** | `~60 / 100` | `80–85+ / 100` |
| **ssh-audit** | Legacy algorithms / warnings | `0` critical failures |
| **systemd-analyze security (nginx)** | `UNSAFE (~9.6)` | `OK / SAFE (~2.0)` |
| **nmap open ports** | Default / unfiltered | Only `22`, `80`, `443` (rate-limited) |
| **Backup & Restore** | None | Automated encrypted `restic` timer |
