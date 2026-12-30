## Before vs. After Open Ports & Services

| Area | Before Hardening (`evidence/before/`) | After Hardening (`evidence/after/`) | Verification Command |
| :--- | :--- | :--- | :--- |
| **Open Ports** | See `evidence/before/open-ports.txt` | See `evidence/after/open-ports.txt` | `ss -tulpn` |
| **Running Services** | See `evidence/before/running-services.txt` | See `evidence/after/running-services.txt` | `systemctl list-units --type=service --state=running` |
| **SSH Config** | Baseline config | `evidence/after/ssh-config.txt` | `sshd -T \| grep passwordauthentication` |
| **UFW Firewall** | Inactive / Baseline | `evidence/after/ufw-status.txt` | `sudo ufw status verbose` |
