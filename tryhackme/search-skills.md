# TryHackMe: Search Skills

**Room:** `searchskills` | **Phase:** 1 — IT Foundations | **Date:** 2026-12-26

## Key Concepts & Practical Walkthrough

### 1. Shodan (IoT & Internet-Exposed Asset Search)
- Shodan indexes banners and HTTP headers from internet-facing devices rather than web page content[cite: 2].
- **Core Query Filters:**
  - `country:` — Restricts results by two-letter country code (e.g., `country:IE`)[cite: 2].
  - `port:` — Filters by open network port (e.g., `port:22`)[cite: 2].
  - `org:` — Scopes searches to an organization or ASN (e.g., `AS7224`)[cite: 2].
  - `hostname:` — Matches specific domains or hostnames (e.g., `hostname:fakebank.thm`)[cite: 2].
- **Lab Finding:** Queried `apache` in the TryScanMe simulation and mapped IP `185.243.115.47` (`webserver-tryhackme`) to domain `tryhackme.thm`[cite: 3].

### 2. VirusTotal (Malware & IOC Triage)
- Aggregates detection verdicts from 70+ antivirus engines and sandboxes for files, URLs, domains, and cryptographic hashes[cite: 3].
- **Lab Finding:** Analyzed `invoice_payment.exe` in TryDetectMe to verify consensus vendor detections and threat classifications[cite: 3].

### 3. Vulnerability Databases (CVE & CVSS)
- Confirmed vulnerabilities are tracked via standardized `CVE-YEAR-NUMBER` identifiers and scored using the **Common Vulnerability Scoring System (CVSS)** across Impact, Complexity, and Availability[cite: 4].
- **Lab Finding:** Looked up `CVE-2026-1337` (Apache WebPortal SQL Injection, `CWE-89`), identifying a CVSS v2 base score of `10` (`HIGH` / `CRITICAL`)[cite: 4].

### 4. Technical Documentation (`man` Pages)
- Official tool documentation and Linux `man <command>` pages serve as the primary reference for flags and syntax[cite: 6].
- **Lab Finding:** Reviewed the `man nc` (Netcat) manual page to locate usage examples for TCP/UDP connections and listening sockets[cite: 6].

## Business Impact & Remediation
- **Business Impact:** Unmonitored internet-facing services (discoverable via Shodan) and unpatched critical vulnerabilities (`CVSS 10` SQL injection) expose organizations to automated reconnaissance, credential theft, and full database compromise[cite: 2, 4].
- **Remediation:**
  1. Continuously audit external attack surfaces using asset discovery tools and restrict unnecessary management ports (`22`, `3389`, admin panels) behind VPNs or firewall allowlists[cite: 2].
  2. Establish a CVSS-driven patch management SLA that prioritizes `Critical`/`High` (`7.0–10.0`) CVEs with public proof-of-concept exploits[cite: 4].
  3. Integrate automated file-hash and URL reputation checks (VirusTotal API / EDR) into email gateways and SOC triage workflows[cite: 3].
