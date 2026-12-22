# TryHackMe — Defensive Security Intro

- **Path:** Pre Security → Introduction to Cyber Security
- **Date Completed:** 22 December 2026
- **Difficulty:** Info / Beginner

## Summary
Practiced the role of a SOC (Security Operations Center) defender by triaging a critical alert, investigating attacker activity across web endpoints, deploying defensive controls, and neutralizing an active reconnaissance attempt.

## Key Concepts & Indicators
- **Alert Triage:** Identifying high-priority critical alerts (`Someone is poking at the admin pages`) out of background noise.
- **Threat Intelligence & Attribution:**
  - **Attacker IP:** `32.122.195.63`
  - **ASN / Hosting:** `AS14061 DigitalOcean` (Netherlands / `NL`)
  - **MITRE ATT&CK Technique:** `T1595.001` (Active Scanning: Scanning IP Blocks)
  - **Confidence Score:** `0.94`

## Investigation & Response Walkthrough
1. **Alert Detection:** Monitored the **Security Hub** live dashboard (`api-gw-01`) and picked up a critical alert from SOC Lead Sam Osei showing directory/admin probing from `32.122.195.63`.
2. **Investigation:** Checked the targeted endpoints in the **Investigate** tab (`3` pages attempted, `0` breached):
   - `https://fakebank.thm/admin` *(most recent)*
   - `https://fakebank.thm/login`
   - `https://fakebank.thm/backup`
3. **Containment & Response:** Deployed all `3/3` defensive controls in the **Respond** tab to block `32.122.195.63` before any sensitive resource was compromised.
4. **Result:** Threat neutralized — retrieved flag `THM{threat_stopped}`.

## Takeaway
Comparing offensive directory enumeration (`dirb`) with defensive SIEM triage shows both sides of the same attack: automated scanning leaves noisy HTTP request patterns that a SOC analyst can detect via MITRE ATT&CK behavioral indicators (`T1595.001`) and block at the perimeter.
