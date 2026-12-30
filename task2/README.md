## Before vs. After Hardening Comparison

| Metric | Before Hardening | After Hardening | Verification / Proof |
| :--- | :--- | :--- | :--- |
| **Open Ports** | 2 open ports (22/tcp, 80/tcp) | 1 open port (22/tcp only; 80/tcp closed) | `ss -tulpn` |
| **Running Services** | 21 units | 20 units | `systemctl list-units --type=service --state=running` |
| **SSH Password Auth** | default, PasswordAuthentication yes | `passwordauthentication no` | `sshd -T` (`evidence/sshd-config-check.txt`) |
| **UFW Firewall** | Inactive / missing | Active (default deny incoming) | `sudo ufw status verbose` |

Running services changed from 21 to 20 units (minimal delta) because the lab VM uses a lightweight baseline where only targeted hardening adjustments were applied.
Edited `/etc/ssh/sshd_config` to set `PasswordAuthentication no` and `PermitRootLogin prohibit-password`.
SSH refusal proof: `task2/evidence/after/ssh-password-refusal.txt`
Note: Before SSH capture showed commented defaults (#PasswordAuthentication yes), not a live sshd -T output.