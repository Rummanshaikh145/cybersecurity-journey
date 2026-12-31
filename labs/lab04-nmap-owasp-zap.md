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
```

### Default Script & SYN Scan (`-sS -sC`)
Executed a SYN scan with default NSE scripts against `127.0.0.1` on port `8000`:
```bash
sudo nmap -sS -sC -p 8000 -oN nmap-recon.txt 127.0.0.1
```

**Output (`nmap-recon.txt`):**
```text
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00021s latency).

PORT     STATE SERVICE
8000/tcp open  http-alt
|_http-title: Directory listing for /

# Nmap done at Thu Dec 31 12:21:08 2026 -- 1 IP address (1 host up) scanned in 0.73 seconds
```

### Version Detection & HTTP Header Enumeration (`-sV --script=http-headers`)
Enumerated the exact server version and inspected raw HTTP response headers:
```bash
nmap -sV --script=http-headers -p 8000 -oN nmap-headers.txt 127.0.0.1
```

**Output (`nmap-headers.txt`):**
```text
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00011s latency).

PORT     STATE SERVICE VERSION
8000/tcp open  http    SimpleHTTPServer 0.6 (Python 3.14.7)
|_http-server-header: SimpleHTTPServer/0.6 Python/3.14.7
| http-headers: 
|   Server: SimpleHTTP/0.6 Python/3.14.7
|   Date: Thu, 31 Dec 2026 17:24:09 GMT
|   Content-type: text/html; charset=utf-8
|   Content-Length: 2683
|   
|_  (Request type: HEAD)

Service detection performed. Please report any incorrect results at [https://nmap.org/submit/](https://nmap.org/submit/) .
# Nmap done at Thu Dec 31 12:24:10 2026 -- 1 IP address (1 host up) scanned in 6.59 seconds
```

**Key Nmap Findings:**
- **Exposed Directory Listing:** `http-title` confirmed directory indexing is enabled by default (`Directory listing for /`).
- **Server Banner Disclosure:** The `Server` header explicitly leaks the underlying software stack (`SimpleHTTP/0.6 Python/3.14.7`).
- **Missing Security Headers:** `http-headers` revealed the absence of protective headers (`Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`).

---

## 3. Web Application Spidering & Passive Scan (OWASP ZAP)

### Installation & Launch
Installed OWASP ZAP (`zaproxy`) via `apt` and launched the GUI against `http://127.0.0.1:8000`:
```bash
sudo apt update && sudo apt install -y zaproxy
zaproxy &
```

### Spidering & Alert Summary
Ran an Automated Scan (Traditional + Client Spider) against `http://127.0.0.1:8000`, generating **13 passive scan alerts**, including:
- **Absence of Anti-CSRF Tokens (4)**
- **Application Error Disclosure (2)**
- **Content Security Policy (CSP) Header Not Set (Systemic)**
- **Missing Anti-clickjacking Header (`X-Frame-Options`) (Systemic)**
- **Sub Resource Integrity (SRI) Attribute Missing (Systemic)**
- **Information Disclosure - Suspicious Comments & Timestamp Disclosure**

![OWASP ZAP Alerts](../assets/lab04-owasp-zap-alerts.png)

---

## 4. Business Impact & Remediation Takeaways
- **Business Impact:** Exposed directory listings and verbose server banners provide attackers with immediate reconnaissance on file structures and software versions, while missing CSP and anti-clickjacking headers leave users vulnerable to XSS and UI redressing (clickjacking) attacks.
- **Remediation:**
  1. **Disable Directory Indexing:** Never expose raw directory listings in production web servers.
  2. **Suppress Server Banners:** Strip or obfuscate the `Server` HTTP response header to prevent version fingerprinting.
  3. **Enforce Security Headers:** Configure `Content-Security-Policy`, `X-Frame-Options: DENY` (or `frame-ancestors`), and `X-Content-Type-Options: nosniff` at the reverse proxy or application layer.
  4. **Scope Web Roots Properly:** Serve web assets from an isolated directory rather than a user home directory to avoid exposing hidden configuration files (such as `.ZAP/`).
