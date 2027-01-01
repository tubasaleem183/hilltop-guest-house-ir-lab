# Hilltop Guest House — Incident Response Playbooks

These three short playbooks are written for a non-technical hotel manager to follow during the top three incidents identified for Hilltop Guest House. Each playbook links directly to the lab commands and log checks from Tasks 1 and 2.

---

## Playbook 1: Guest Wi-Fi Abuse
**Example:** A guest uses the hotel Wi-Fi to run port scans, send spam, or try to access internal hotel systems.

1. **Detection**
   * ISP complains about bad traffic, or guests report very slow Wi-Fi.
   * Check for unusual connections or blocked attempts on the lab/management host:
     * `ss -tulpn` (check open ports/listening services)
     * `sudo ufw status verbose` (confirm firewall is blocking unauthorized incoming traffic)
2. **Containment**
   * Verify the guest Wi-Fi is isolated from the front-desk/staff network.
   * Change the guest Wi-Fi password and disconnect the abusive device from the router admin panel.
   * Keep UFW active (`default deny incoming`) so guest traffic cannot reach management port `22/tcp`.
3. **Evidence**
   * Save the current firewall status and active port snapshot to a text file:
     * `sudo ufw status verbose > evidence-ufw.txt`
     * `ss -tulpn > evidence-ports.txt`
   * Note the date, time, and the offending device MAC/IP from the router logs.
4. **Recovery**
   * Share the new guest Wi-Fi password with current verified guests.
   * Review router settings to ensure guest isolation remains enabled and monitor logs for 24 hours.

---

## Playbook 2: Front-Desk Account Compromise
**Example:** Someone guesses the front-desk password, logs in after hours, or clicks a phishing link.

1. **Detection**
   * Staff see unexpected bookings, sent emails, or locked-out messages.
   * Check authentication logs for repeated failed or suspicious logins:
     * `grep -i "failed" /var/log/auth.log` (or review the lab failed-login log from Task 1)
     * `sudo sshd -T | grep -i passwordauthentication` (confirm SSH password logins are still disabled on the management host)
2. **Containment**
   * Immediately reset the compromised front-desk account password from an admin device.
   * Sign out all active sessions and temporarily lock the account if abuse continues.
   * Ensure remote SSH password login remains disabled (`PasswordAuthentication no`).
3. **Evidence**
   * Copy the suspicious login lines from `/var/log/auth.log` (timestamps, usernames, source IPs) without modifying the original log.
   * Take a screenshot of any suspicious emails or booking changes for the Hotel Manager.
4. **Recovery**
   * Issue a new strong, unique password to the authorized front-desk staff (do not share over WhatsApp or sticky notes).
   * Confirm only authorized services are running (`systemctl list-units --type=service --state=running`) and brief staff on spotting phishing emails.

---
## Playbook 3: Lost or Stolen Staff Laptop
**Example:** A manager or staff member misplaces a work laptop containing booking access or saved credentials.

1. **Detection**
   * Staff member reports the laptop missing immediately to the Hotel Manager.
   * Check the **Linux authentication log (`/var/log/auth.log`)** on the management host to see if anyone is trying to log in using the laptop's accounts or SSH keys after it went missing:
     * `grep -E "Accepted|Failed" /var/log/auth.log | tail -n 20`
     * **What to expect:** Any unexpected `Accepted publickey` / `Accepted password` or repeated `Failed password` lines after the time the laptop was lost, showing the username and source IP address.
2. **Containment**
   * Change passwords for all accounts that were logged in on that laptop (email, booking system, router admin).
   * Remove/revoke any SSH public keys tied to that laptop from `~/.ssh/authorized_keys` on the management host so it cannot reconnect.
   * If remote wipe/lock is available, trigger it immediately.
3. **Evidence**
   * Record when and where the laptop was last seen, its serial number, and which accounts it had access to.
   * Save the recent authentication log entries and active connections as proof:
     * `grep -E "Accepted|Failed" /var/log/auth.log | tail -n 50 > evidence-lost-laptop-auth.txt`
     * `ss -tulpn > evidence-lost-laptop-ports.txt`
4. **Recovery**
   * File a police report if theft is suspected.
   * Set up the replacement laptop with a screen lock, full-disk encryption, and fresh passwords/keys before reconnecting it to the hotel network.
