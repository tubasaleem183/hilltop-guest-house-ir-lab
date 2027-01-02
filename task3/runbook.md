# Hilltop Guest House — Incident Response Runbook

**Purpose:** A practical, plain-language guide for Hilltop Guest House staff and managers to prepare for, detect, and respond to common cyber security incidents.  
**Framework:** Based on NIST SP 800-61 (Preparation, Detection & Analysis, Containment/Eradication/Recovery, Post-Incident Activity).  
**Last Updated:** 2 January 2027 (Updated after Task 4 Tabletop Exercise)

---

## 1. Asset List

Key systems and devices used in the Hilltop Guest House network:

| Asset | Owner | Purpose | Location / Notes | Priority |
| --- | --- | --- | --- | --- |
| **Linux Lab / Management Host** (`kali ios`) | IT / Security Admin | Internal monitoring, log review, and SSH admin | Hardened in Task 2 (UFW enabled, SSH password auth disabled) | High |
| **Guest Wi-Fi Router / AP** | Hotel Manager | Provides internet access to guests | Lobby / hallways (must stay separate from staff network) | Medium |
| **Front-Desk Desktop / Account** | Front-Desk Supervisor | Handles guest check-ins, bookings, and emails | Reception desk | High |
| **Staff Laptop(s)** | Hotel Manager / Staff | Used for management, scheduling, and reports | Carried by staff / office | High |
| **Auth & Firewall Logs** | IT / Security Admin | Records login attempts and blocked connections | Linux host (`/var/log/auth.log`, UFW logs) | High |

---

## 2. Risk List

Top risks identified for a small guest house network based on the lab setup and sample logs:

| Risk | Likelihood | Impact | Related Asset | Mitigation / Control |
| --- | --- | --- | --- | --- |
| **Guest Wi-Fi Abuse** (e.g., illegal downloads, scanning hotel devices) | High | Medium | Guest Wi-Fi Router | Separate guest network from staff network; monitor router traffic |
| **Brute-Force / Unauthorized SSH Access** | High | High | Linux Host | Password authentication disabled (`PasswordAuthentication no`), UFW active |
| **Front-Desk Account Compromise** (phishing or weak/shared password) | Medium | High | Front-Desk Account | Strong unique passwords, lock screen when away, monitor login logs |
| **Lost or Stolen Staff Laptop** | Medium | High | Staff Laptop | Full-disk encryption, screen lock, immediate password reset and remote wipe |

---

## 3. Roles, Contact Tree & Backup Escalation

Simple responsibilities for a small hotel team during an incident:

| Role | Name / Placeholder | Responsibility | When to Contact |
| --- | --- | --- | --- |
| **Incident Lead (Owner)** | Hotel Manager | Makes final decisions, contacts guests/authorities if needed, approves service shutdowns | Any Medium or High severity incident |
| **Backup Lead *(Added after Task 4)*** | Assistant Manager / Night Supervisor | Approves immediate containment (locking an account or resetting Wi-Fi) if the Hotel Manager is unreachable | After hours, weekends, or if Manager does not answer within 10 mins |
| **IT / Security Responder** | IT / Security Admin (Intern) | Checks logs, runs verification commands, isolates affected devices, resets accounts | Immediately upon spotting suspicious activity |
| **Front-Desk Contact** | Front-Desk Receptionist | First to notice account issues or guest complaints; reports immediately, does not try to fix alone | First point of contact for staff/guests |
| **External Support** | ISP / Local IT Vendor | Helps reset router/firewall hardware or replace stolen devices | If internet/hardware is down or compromised |

### Contact Tree (Escalation Order)
1. **Staff / Receptionist** spots an issue → calls/messages **Hotel Manager** (or **Backup Lead** if unreachable within 10 mins).
2. **Incident Lead** immediately alerts **IT / Security Admin** to investigate logs and contain the issue.
3. If hardware, ISP, or law enforcement is needed → **Incident Lead** contacts **External Support / Authorities**.

---

## 4. Target Response Times (SLA) *(Added after Task 4)*

| Severity | Example | First Response | Containment Target |
| --- | --- | --- | --- |
| **High** | Front-desk account brute-force, lost staff laptop | Within 5 minutes | Within 15 minutes |
| **Medium** | Guest Wi-Fi abuse / slow network from scanning | Within 15 minutes | Within 30 minutes |
| **Low** | Minor suspicious email or single failed login | Within 1 hour | Same shift |

---

## 5. Evidence Naming & Storage Rule *(Added after Task 4)*

To avoid overwriting older incident files:
* Save all command outputs inside an `evidence/` folder using the format:  
  `YYYY-MM-DD-incident-type-command.txt`  
  *(Example: `2027-01-02-wifi-abuse-ufw.txt`, `2027-01-02-bruteforce-auth.txt`)*
* Never edit original log files; copy only the relevant lines.

---

## 6. Safe Guest Communication *(Added after Task 4)*

When changing the guest Wi-Fi password after an incident:
* Share the new password **in person at the front desk** or on a small printed check-in slip.
* **Never** post the new Wi-Fi password on public lobby boards, social media, or group chats.
