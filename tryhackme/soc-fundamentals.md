# TryHackMe: SOC Fundamentals

**Date:** 2026-12-23  
**Phase:** Phase 1 — IT Foundations & Defensive Basics  
**Room:** SOC Fundamentals (Free Walkthrough)  

---

## 1. Core SOC Capabilities
* **Detection:** Monitoring networks and endpoints to identify software vulnerabilities, unauthorized account logins, security policy violations, and intrusions.
* **Response:** Supporting Incident Response (IR) to contain threats, limit operational disruption, and execute Root Cause Analysis (RCA).

---

## 2. The Three Pillars of a SOC
1. **People:** Human analysts investigate alerts, filter out false positives, and make context-driven escalation decisions.
   * **SOC Hierarchy:** CISO -> SOC Manager -> SOC Analysts (**Level 1:** Alert Triage, **Level 2:** Deep Investigation, **Level 3:** Threat Hunting & Advanced IR), Security Engineer, and Detection Engineer.
2. **Process:** Standardized procedures that keep incident handling repeatable and auditable.
   * **Alert Triage (The 5 Ws):**
     * **What:** The specific activity or event that triggered the alert.
     * **When:** Exact timestamp of the detected activity.
     * **Where:** Affected host IP, hostname, or file directory.
     * **Who:** Associated user account or source host.
     * **Why:** Root intent behind the activity (**Intended/Authorized** vs. **Malicious**).
   * **Reporting & Escalation:** Documenting all 5 Ws with screenshot evidence into incident tickets for Tier 2/IR escalation and forensic artifact analysis.
3. **Technology:** Centralized defensive stack for visibility, correlation, and enforcement.
   * **SIEM (Security Information and Event Management):** Aggregates logs from multiple sources and triggers alerts via correlation rules and UEBA (Detection-focused).
   * **EDR (Endpoint Detection and Response):** Provides real-time/historical endpoint process visibility and automated host containment.
   * **Firewall:** Filters inbound and outbound traffic at network boundaries based on security policies.

---

## 3. Practical SIEM Lab Summary
* **Scenario:** Investigated an internal port-scanning alert originating from `10.0.0.8`.
* **Outcome:** Cross-referenced internal notifications and confirmed the scan was an **Intended** authorized assessment run by the Vulnerability Assessment team rather than a malicious intrusion.

---

## 4. Executive Business Impact & Remediation Takeaway
* **Business Impact:** Uncoordinated internal vulnerability scans trigger false-positive alerts that overwhelm Tier 1 SOC analysts (alert fatigue), increasing the risk that genuine lateral movement or reconnaissance goes unnoticed.
* **Remediation:** Establish formal change-control communication between Vulnerability Assessment and SOC teams, maintain an updated authorized-scanner IP allowlist in the **SIEM**, and enforce mandatory **5-W** triage documentation before escalating tickets.
