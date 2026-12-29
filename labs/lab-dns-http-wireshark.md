# Lab 03: Live DNS & HTTP Packet Analysis + Linux File Permissions

- **Date:** 2026-12-29
- **Phase:** Phase 1 — IT Foundations (Networking & Linux Administration)
- **Environment:** Windows 11 Host (Wireshark), Kali Linux VM (VirtualBox)

## Objective
1. Capture and inspect live DNS resolution (`UDP/53` and `TCP/53`) and plaintext HTTP (`TCP/80`) traffic in Wireshark to observe unencrypted protocol behavior.
2. Practice configuring least-privilege file permissions (`chmod`) and auditing active network sockets (`ss`) on Kali Linux.

---

## Part 1: Wireshark DNS & HTTP Packet Capture

### Commands Executed
```bash
nslookup example.com
curl -I [http://example.com](http://example.com)
```

### Wireshark Display Filter
```text
dns || http
```

### Key Packet Observations
| Protocol | Transport / Port | Key Fields Observed | Security Implication |
| :--- | :--- | :--- | :--- |
| **DNS** | UDP / TCP Port 53 | Transaction ID, Standard Query (`A` / `AAAA` for `example.com`), Query Response with resolved IP addresses & TTL | Queries and responses travel in cleartext unless DoH (DNS over HTTPS) or DoT (DNS over TLS) is enforced. |
| **HTTP** | TCP / Port 80 | Three-way handshake (`SYN`, `SYN-ACK`, `ACK`), `HEAD / HTTP/1.1` request, `HTTP/1.1 200 OK` response headers | Full request paths, headers, and payloads are readable in plaintext by any on-path observer. |

### Exact Capture Highlights (`dns || http`)
- **Frames 1555–1562 (`nslookup example.com`):** Resolved `example.com` to IPv4 `A` records (`104.20.23.154`, `172.66.147.243`) and IPv6 `AAAA` record (`2606:4700:8d75:72db:f23b:a6a:ef6b:ff98`).
- **Frames 1863–1876 (`curl -I http://example.com`):** Performed `A`/`AAAA` DNS resolution followed by a cleartext `HEAD / HTTP/1.1` request (Frame 1873) and `HTTP/1.1 200 OK` response (Frame 1876) over IPv6.
- **Transport Observation (Frame 1390):** Observed DNS traffic over `TCP/53` with reassembled TCP segments alongside standard UDP queries.

### Evidence Screenshot
![Wireshark DNS and HTTP Capture](../assets/lab03-wireshark-dns-http.png)

---

## Part 2: Kali Linux File Permissions & Socket Audit

### Commands Executed
```bash
mkdir -p ~/phase1-lab && cd ~/phase1-lab
touch audit.log secret.key
chmod 640 audit.log && chmod 600 secret.key
ls -la
ss -tulnp
```

### Permission Breakdown
- `audit.log` (`640` / `-rw-r-----`): Owner can read/write; group can read-only; others have no access.
- `secret.key` (`600` / `-rw-------`): Strictly restricted to owner read/write; prevents unauthorized local users or compromised service accounts from reading sensitive key material.
- `ss -tulnp`: Verified active TCP/UDP listening ports and mapped them to owning local processes to ensure no unintended services are exposed.

### Evidence Screenshot
![Kali Linux File Permissions and Socket Audit](../assets/lab03-kali-permissions-sockets.png)

---

## Business Impact & Remediation
- **Risk:** Relying on unencrypted DNS and cleartext HTTP exposes user browsing metadata, session tokens, and sensitive payloads to passive network sniffing and Man-in-the-Middle (MitM) tampering on untrusted or shared networks. Simultaneously, overly permissive file modes (e.g., world-readable keys or logs) allow attackers who gain low-privilege shell access to escalate privileges or exfiltrate credentials.
- **Mitigation:**
  - **Enforce Transport Encryption:** Redirect all HTTP (`TCP/80`) traffic to HTTPS (`TCP/443`) using TLS 1.2/1.3 and enable **HSTS** (HTTP Strict Transport Security) to prevent protocol downgrade attacks.
  - **Secure Name Resolution:** Deploy encrypted DNS (**DoH** or **DoT**) alongside **DNSSEC** validation to protect against DNS spoofing and eavesdropping.
  - **Apply Least Privilege on Linux:** Restrict sensitive configuration files and cryptographic keys to `600` (or `640` with dedicated service groups) and regularly audit listening sockets (`ss -tulnp`) to disable unnecessary network daemons.
