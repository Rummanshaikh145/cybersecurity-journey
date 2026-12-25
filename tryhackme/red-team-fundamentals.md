# 🛡️ TryHackMe: Red Team Fundamentals

**Date:** December 25, 2026  
**Room:** [Red Team Fundamentals](https://tryhackme.com/room/redteamfundamentals)  
**Focus:** Adversary Emulation, Engagement Cells, Rules of Engagement (ROE), and the Lockheed Martin Cyber Kill Chain

---

## 1. Security Assessment Comparison
| Assessment Type | Primary Objective | Stealth / Evasion | Detection Testing |
| :--- | :--- | :--- | :--- |
| **Vulnerability Assessment** | Scan as many hosts as possible to inventory known technical flaws | None (scanners often allowlisted) | Does **not** test SOC detection or response |
| **Penetration Test** | Exploit vulnerabilities across a broad scope to prove technical impact | Low ("loud" scanning; time/budget bound) | Limited insight into real-world SOC response |
| **Red Team Engagement** | Emulate a motivated **APT** targeting specific **crown jewels** using real-world **TTPs** | High (evades EDR, IPS, firewalls, and SIEM) | Directly measures **Blue Team** detection & incident response |

---

## 2. Attack Surfaces & Engagement Modes
* **Expanded Attack Surfaces:** Unlike standard pentests focused mainly on IT infrastructure, red team operations incorporate **Technical Infrastructure**, **Social Engineering** (phishing, vishing), and **Physical Intrusion** (RFID cloning, lockpicking, tailgating).
* **Execution Models:**
  * **Full Engagement:** End-to-end simulation from initial external reconnaissance through objective completion.
  * **Assumed Breach:** Starts with internal credentials or workstation access to focus directly on lateral movement, privilege escalation, and internal detection.
  * **Table-Top Exercise:** Collaborative scenario walkthrough between Red and Blue teams to evaluate theoretical response playbooks without live exploitation.

---

## 3. Engagement Cells & Governance
* **Red Cell:** Offensive operators simulating threat actor **TTPs** (*Tactics, Techniques, and Procedures*). Structured across **Red Team Lead** (planning/delegation), **Assistant Lead** (operations/documentation), and **Operators** (execution).
* **Blue Cell:** Defenders (SOC analysts, Incident Responders, internal IT/management) defending the environment.
* **White Cell:** Neutral referees who manage the lab/environment, enforce **Rules of Engagement (ROE)**, correlate Red actions with Blue alerts, and ensure safe execution.

---

## 4. Adversary Emulation: Lockheed Martin Cyber Kill Chain
1. **Reconnaissance:** Target profiling and OSINT (email harvesting, domain mapping).
2. **Weaponization:** Pairing an exploit with a deliverable payload (e.g., malicious Office document with backdoor).
3. **Delivery:** Transmitting the payload to the target via phishing email, web, or USB.
4. **Exploitation:** Triggering the vulnerability to execute code on the target host (e.g., `MS17-010`, `Zero-Logon`).
5. **Installation:** Deploying post-exploitation tools or persistence mechanisms (e.g., `Mimikatz`, `Rubeus`).
6. **Command & Control (C2):** Establishing remote control channels (e.g., `Cobalt Strike`, `Empire`).
7. **Actions on Objectives:** Credential dumping, lateral movement, data exfiltration, or compromising **crown jewels**.

---

## 5. Verification Screenshot
![TryHackMe Red Team Fundamentals 100% Completion](../assets/thm-red-team-fundamentals.png)

---

## 💼 Executive Takeaway: Business Impact & Remediation
* **Business Impact:** Relying solely on periodic vulnerability scans or noisy penetration tests creates a false sense of security. If an organization only tests for unpatched CVEs with security controls relaxed or allowlisted, a stealthy **Advanced Persistent Threat (APT)** can establish persistence, dump credentials, and compromise critical business assets (**crown jewels**) undetected for months—leading to severe data breaches, regulatory fines, and operational disruption.
* **Remediation:**
  1. **Transition to Threat-Led Purple/Red Teaming:** Schedule periodic **Assumed Breach** and full-scope red team exercises mapped to the **Cyber Kill Chain** and **MITRE ATT&CK** to validate real-world SOC detection and response times (MTTD/MTTR).
  2. **Harden Multi-Vector Defenses:** Pair technical controls (EDR behavioral rules, network segmentation, MFA) with recurring employee anti-phishing simulations and physical access audits (badge/RFID controls).
  3. **Close the Feedback Loop:** Require formal **White Cell** debriefs after every engagement so Blue Team analysts convert missed TTPs directly into new SIEM correlation rules and incident response runbooks.
