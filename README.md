# Hilltop Guest House — Incident Response Lab (Task 1)

All logs, IP addresses, and usernames in this lab are simulated for training and internship evaluation.

## Lab Environment
- **Platform:** Oracle VirtualBox (Isolated VM)
- **OS:** Kali Linux (`tuba@kali`)
- **Workspace:** `~/hilltop-lab/` (`logs/` and `evidence/`)

## Recreate the Lab & Log Generator
Run these commands in Kali Linux to recreate the workspace and generate a 50-line failed-login `logs/auth.log` with a repeated-source pattern:

```bash
mkdir -p ~/hilltop-lab/logs ~/hilltop-lab/evidence
cd ~/hilltop-lab

# Generate 50 failed login lines (repeated-source pattern) + 1 accepted baseline line
{
  for i in $(seq 1 30); do echo "Failed admin 192.168.56.105"; done
  for i in $(seq 1 15); do echo "Failed root 203.0.113.44"; done
  for i in $(seq 1 5);  do echo "Failed guest 198.51.100.23"; done
  echo "Accepted reception 192.168.56.10"
} > logs/auth.log

# Verify total failed lines (must equal 50)
grep -c "Failed" logs/auth.log
