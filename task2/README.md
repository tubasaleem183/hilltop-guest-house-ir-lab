# Hilltop Guest House — Task 2: Host Hardening

- **Host:** Kali Linux (`tuba@kali`)
- **Rollback Snapshot:** `Task2-Before-Hardening`
- **APT / UFW Note:** Base image had no configured APT sources; added `kali-rolling` to `/etc/apt/sources.list`, updated, and installed `ufw` (`0.36.2-10`).

## Changes Applied
- **UFW Firewall:** Enabled (`default deny incoming`, `default allow outgoing`, allowed `22/tcp` SSH).
- **SSH Hardening:** Backed up `/etc/ssh/sshd_config` to `/etc/ssh/sshd_config.bak`, set `PasswordAuthentication no` and `PermitRootLogin no`, verified with `sshd -t`.

## Evidence
- Before: `evidence/before/` (`open-ports.txt`, `running-services.txt`, `ssh-config.txt`, `ufw-status.txt`)
- After: `evidence/after/` (`open-ports.txt`, `running-services.txt`, `ssh-config.txt`, `ufw-status.txt`)
