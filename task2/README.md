## Before vs. After Hardening Comparison

| Metric | Before Hardening | After Hardening | Verification / Proof |
| :--- | :--- | :--- | :--- |
| **Open Ports** | Baseline ports (see `evidence/before/open-ports.txt`) | Hardened ports (see `evidence/after/open-ports.txt`) | `ss -tulpn` |
| **Running Services** | 21 units | 20 units | `systemctl list-units --type=service --state=running` |
| **SSH Password Auth** | Enabled / unverified | `passwordauthentication no` | `sshd -T` (`evidence/sshd-config-check.txt`) |
| **UFW Firewall** | Inactive / missing | Active (default deny incoming) | `sudo ufw status verbose` |

Running services changed from 21 to 20 units (minimal delta) because the lab VM uses a lightweight baseline where only targeted hardening adjustments were applied.
Edited `/etc/ssh/sshd_config` to set `PasswordAuthentication no` and `PermitRootLogin prohibit-password`.
SSH refusal proof: `task2/evidence/after/ssh-password-refusal.txt`
