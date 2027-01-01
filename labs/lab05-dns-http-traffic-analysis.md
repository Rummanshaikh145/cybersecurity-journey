# Lab 05: DNS & HTTP Traffic Analysis with Wireshark

**Date:** 2027-01-01  
**Environment:** Kali Linux 2026.3 (VirtualBox), Wireshark 4.6.6, `dig`, Python 3.14.7 `http.server`, `curl` 8.21.0  
**Objective:** Capture and inspect unencrypted DNS resolution and HTTP client-server communication over loopback and external interfaces, reconstructing the full Layer 7 payload via TCP stream reassembly.

---

## 1. Methodology & Execution

1. **Interface & Display Filtering:**
   * Started a live capture on the Linux `any` pseudo-interface in Wireshark to capture both external DNS traffic and local loopback (`127.0.0.1`) HTTP traffic simultaneously.
   * Applied the display filter `dns || http` to isolate Domain Name System and Hypertext Transfer Protocol frames.

2. **DNS Resolution Capture:**
   * Executed `dig example.com` to generate an outbound UDP port 53 `A`-record query and inspect the resolver response.

3. **Local HTTP Server & Custom Header Request:**
   * Launched a local HTTP listener using `python3 -m http.server 8000`.
   * Sent an HTTP `GET` request containing a query parameter and custom header:
     ```bash
     curl -i -H "X-Lab-User: Analyst" "[http://127.0.0.1:8000/?user=admin](http://127.0.0.1:8000/?user=admin)"
     ```

4. **TCP Stream Reconstruction:**
   * Stopped the capture and selected **Follow → TCP Stream** (`tcp.stream eq 0`) on Frame 11 (`GET /?user=admin HTTP/1.1`) to inspect the complete client request and server response in cleartext.

---

## 2. Technical Findings

* **Cleartext Credential & Parameter Exposure:** Because the connection used unencrypted HTTP over TCP port 8000, the URL query string (`?user=admin`), `User-Agent` (`curl/8.21.0`), and custom application header were completely readable in the packet payload.
* **Server Banner Disclosure:** The HTTP response header `Server: SimpleHTTP/0.6 Python/3.14.7` exposed exact backend software and runtime versions, aiding attacker fingerprinting.
* **TCP Session Lifecycle:** Wireshark captured the full TCP three-way handshake (`SYN`, `SYN-ACK`, `ACK` across ephemeral port `56180` and destination port `8000`), HTTP data transfer, and four-way `FIN-ACK` connection teardown.

---

## 3. Evidence

![Wireshark Follow TCP Stream HTTP Analysis](../assets/lab05-wireshark-http-stream.png)

---

## 4. Business Impact & Remediation

* **Business Impact:** Transmitting sensitive query parameters, session identifiers, or custom authentication headers over unencrypted HTTP allows any adversary with network visibility (e.g., on shared Wi-Fi or compromised internal segments) to intercept credentials and hijack user sessions via passive packet sniffing. Verbose `Server` headers further reduce attacker reconnaissance effort.
* **Remediation:**
  * **Enforce Transport Layer Security (HTTPS/TLS 1.3):** Migrate all internal and external web services from HTTP to HTTPS and implement HTTP Strict Transport Security (`HSTS`) to prevent downgrade attacks.
  * **Avoid Sensitive Data in URLs:** Pass session tokens and sensitive identifiers in encrypted `POST` request bodies or `HttpOnly`/`Secure` cookies rather than URL query strings, which are logged in proxies and browser histories.
  * **Suppress Server Banners:** Configure reverse proxies and web servers to strip or obfuscate detailed `Server` version headers in production responses.
