## Before vs. After Hardening Comparison

| Metric | Before Hardening | After Hardening | Verification / Proof |
| :--- | :--- | :--- | :--- |
| **Open Ports** | 1 open port (22/tcp) | 1 open port (22/tcp) | `ss -tulpn` |
| **Running Services** | 21 units | 20 units | `systemctl list-units --type=service --state=running` |
| **SSH Password Auth** | default, PasswordAuthentication yes | `passwordauthentication no` | `sshd -T` (`evidence/sshd-config-check.txt`) |
| **UFW Firewall** | Inactive / missing | Active (default deny incoming) | `sudo ufw status verbose` |
**Stopped Service (21 → 20 units):** Stopped `[cups.service]` because it was not needed on a minimal lab host.
Edited `/etc/ssh/sshd_config` to set `PasswordAuthentication no` and `PermitRootLogin prohibit-password`.
SSH refusal proof: `task2/evidence/after/ssh-password-refusal.txt`
Note: Before SSH capture showed commented defaults (#PasswordAuthentication yes), not a live sshd -T output.