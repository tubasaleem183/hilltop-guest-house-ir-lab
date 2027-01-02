# Task 4 — Tabletop Exercise Record

**Client:** Hilltop Guest House (Simulated / Lab Data Only)  
**Exercise Date:** 2 January 2027  
**Facilitator:** Tuba Saleem  
**Duration:** ~45 minutes  
**Runbook Tested:** `task3/runbook.md` & `task3/playbooks.md`  
**Note:** All scenarios, IPs, accounts, and logs are simulated. No real guest data or live hotel systems were contacted.

---

## 1. Scenario (One-Page Summary)

**Title:** Simultaneous Front-Desk Account Brute-Force & Guest Wi-Fi Abuse  

On a busy evening at Hilltop Guest House, two things happen around the same time:
1. **Guest Wi-Fi Abuse:** Guests complain that the lobby Wi-Fi is very slow. The router shows heavy outbound traffic and port-scanning attempts coming from an unknown device connected to the guest Wi-Fi.
2. **Front-Desk Account Brute-Force:** Around 10 minutes later, repeated failed login attempts appear in the authentication log (`/var/log/auth.log`) targeting the front-desk / management account from a suspicious IP address (similar to the failed-login pattern found in Task 1).

**Goal of the Exercise:** Walk through `task3/runbook.md` and `task3/playbooks.md` step by step to see if a non-technical hotel manager and receptionist can detect, contain, collect evidence, and recover without missing critical steps.

---

## 2. Exercise Timeline

| Time (Simulated) | Event / Inject | Action Taken (Runbook Step) | Estimated Time |
| --- | --- | --- | --- |
| **21:00** | Guests report very slow Wi-Fi in the lobby. | Front-Desk Contact reports issue to Hotel Manager (Contact Tree Step 1). | 3 mins |
| **21:05** | Hotel Manager alerts IT/Security Admin. | IT Admin checks active ports (`ss -tulpn`) and firewall status (`sudo ufw status verbose`) from **Playbook 1**. | 5 mins |
| **21:12** | Admin notices heavy traffic from an unknown guest device and checks `/var/log/auth.log`. | Runs `grep -i "failed" /var/log/auth.log` from **Playbook 2** and spots repeated brute-force login attempts. | 5 mins |
| **21:18** | Brute-force continues against the front-desk account while Wi-Fi remains slow. | **Containment Decision:** Disconnect abusive device from guest router, change guest Wi-Fi password, and confirm `PasswordAuthentication no` via `sudo sshd -T \| grep -i passwordauthentication`. | 10 mins |
| **21:30** | Threats are contained; evidence needs to be saved. | Saves `sudo ufw status verbose > evidence-ufw.txt`, `ss -tulpn > evidence-ports.txt`, and copies suspicious `auth.log` lines. | 8 mins |
| **21:40** | Recovery & Guest Communication. | Resets front-desk password, shares new Wi-Fi password with verified guests, and verifies running services (`systemctl list-units --type=service --state=running`). | 10 mins |
| **21:50** | Post-Incident Debrief. | Reviews gaps discovered during the walkthrough and records runbook updates. | 10 mins |

---

## 3. Decisions & Gaps Identified (7 Total)

1. **Decision 1 — Handle Front-Desk Brute-Force First (Priority):** Because a compromised front-desk account puts booking records at higher risk than slow guest Wi-Fi, we decided to lock/reset the account and confirm SSH hardening before resetting the guest Wi-Fi password.
2. **Decision 2 — Keep UFW `default deny incoming` Enabled:** Confirmed the firewall was blocking guest traffic from reaching management port `22/tcp` before making any router changes.
3. **Gap 1 — No Exact Time Limits (SLA) in Runbook:** `task3/runbook.md` did not state how fast the Hotel Manager or IT Admin must respond (e.g., 15 minutes to contain a brute-force attack).
4. **Gap 2 — Missing Evidence Naming & Storage Location:** The playbooks save files like `evidence-ufw.txt`, which could overwrite old files in a second incident. Files need a date-stamped naming format and a dedicated evidence folder.
5. **Gap 3 — No Clear Step for Updating Guests:** Playbook 1 says "share the new guest Wi-Fi password with verified guests," but does not tell the receptionist *how* to do it safely (e.g., printed slip at check-in desk, not posted on social media or public lobby signs).
6. **Gap 4 — No Backup Contact When Manager Is Away:** The Contact Tree only lists one Hotel Manager; at 2 AM or on a day off, staff would not know who approves changing the Wi-Fi password or locking an account.
7. **Gap 5 — No Simple Checklist for Recovery Verification:** Playbook 2 did not include a quick final check (e.g., wait 15 minutes and re-run `grep -i "failed" /var/log/auth.log | tail -n 20`) to confirm the attack actually stopped.

---

## 4. Improvements Planned for the Runbook

Based on the gaps above, the following concrete improvements will be added to `task3/runbook.md`:
1. **Add Target Response Times (SLA)** for Low, Medium, and High severity incidents.
2. **Add Backup Escalation Contact** in the Contact Tree for after-hours/day-off coverage.
3. **Add Evidence Naming Convention** (`YYYY-MM-DD-incident-name.txt`) and a dedicated `evidence/` storage rule.
4. **Add Safe Guest Communication Note** for distributing updated Wi-Fi passwords safely.
