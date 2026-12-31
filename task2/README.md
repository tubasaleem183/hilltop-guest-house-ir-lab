# Task 2 — Host Hardening Evidence

## Before vs. After Hardening Comparison

| Metric | Before | After | Verification Command |
| --- | --- | --- | --- |
| **Open Ports** | 2 open ports (22/tcp, 80/tcp) | 1 open port (22/tcp) | `ss -tulpn` |
| **UFW Firewall** | Inactive / missing | Active (default deny incoming) | `sudo ufw status verbose` |
| **SSH Password Auth** | Commented default (`#PasswordAuthentication yes`) | `passwordauthentication no` (verified live on Kali VM) | `sudo sshd -T \| grep -i passwordauthentication` |
| **Running Services** | 21 units | 20 units | `systemctl list-units --type=service --state=running` |

**Stopped Service (21 → 20 units):** Stopped `cups.service` because it was not needed on a minimal lab host.

**Note:** Before SSH capture showed commented defaults (`#PasswordAuthentication yes`), not a live `sshd -T` output. SSH refusal proof is saved in `task2/evidence/after/ssh-password-refusal.txt`.
