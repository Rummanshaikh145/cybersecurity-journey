# Lab 04: Active Reconnaissance & Web Vulnerability Assessment (Nmap & OWASP ZAP)

**Date:** December 31, 2026  
**Environment:** Kali Linux (VirtualBox)  
**Tools Used:** Nmap 7.99, Python `http.server`, OWASP ZAP 2.17.1  
**Target:** Localhost (`127.0.0.1:8000`)

---

## 1. Objective
- Perform active port scanning, service enumeration, and HTTP header inspection against a local web service using **Nmap** and NSE scripts.
- Install and configure **OWASP ZAP** on Kali Linux to execute automated spidering and passive vulnerability scanning.
- Analyze identified security misconfigurations and missing HTTP response headers.

---

## 2. Target Setup & Nmap Reconnaissance

### Local Target Initialization
Started a local HTTP server on port `8000` using Python 3:
```bash
python3 -m http.server 8000
