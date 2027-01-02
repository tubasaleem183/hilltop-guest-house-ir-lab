# Task 4 — Tabletop Exercise & Runbook Improvements

This folder documents the tabletop exercise conducted for **Hilltop Guest House** using our lab setup and sample logs (simulated data only).

## Files in This Folder
* **`tabletop-exercise.md`** — Full exercise record including the one-page scenario (simultaneous front-desk account brute-force and guest Wi-Fi abuse), simulated timeline, 7 decisions/gaps, and planned fixes.

## Runbook Updates Made (After Exercise)
Based on the gaps identified during the walkthrough, **`task3/runbook.md`** was updated with these concrete improvements:
1. **Backup Lead** added to the Roles & Contact Tree for after-hours / day-off coverage.
2. **Target Response Times (SLA)** added for High, Medium, and Low severity incidents.
3. **Evidence Naming & Storage Rule** (`YYYY-MM-DD-incident-type-command.txt` inside `evidence/`) added to prevent overwriting older files.
4. **Safe Guest Communication** instructions added for sharing new Wi-Fi passwords safely.

## How to Repeat This Exercise
Anyone on the team can rehearse this same scenario again using these steps:
1. **Open the scenario and runbook:** Read Section 1 (Scenario) in `task4/tabletop-exercise.md`, alongside `task3/runbook.md` and `task3/playbooks.md`.
2. **Assign roles:** Pick one person (or walk through solo) as the **Hotel Manager / Incident Lead**, **IT / Security Admin**, and **Front-Desk Receptionist**.
3. **Step through the timeline:** Follow the simulated events in Section 2 (`21:00` to `21:50`) one by one:
   * Check open ports (`ss -tulpn`) and firewall status (`sudo ufw status verbose`).
   * Check authentication logs (`grep -i "failed" /var/log/auth.log`).
   * Verify SSH password auth is disabled (`sudo sshd -T | grep -i passwordauthentication`).
   * Practice saving evidence using the `YYYY-MM-DD-incident-type-command.txt` naming rule.
4. **Record gaps and timing:** Note any step that took longer than the SLA, felt unclear for a non-technical manager, or missed a contact.
5. **Update the runbook:** Add any new improvements to `task3/runbook.md` and commit both files to GitHub.
