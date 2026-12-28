# TryHackMe: DNS in Detail

- **Room:** DNS in Detail
- **Path / Phase:** Phase 1 — IT Foundations
- **Date Completed:** 2026-12-28
- **Core Concepts:** Domain Hierarchy, DNS Record Types, Resolution Workflow, Caching & TTL

---

## 1. Domain Hierarchy
The Domain Name System (DNS) translates human-readable domain names into IP addresses using an inverted tree structure read from right to left:

- **Root Domain (`.`):** The top of the DNS hierarchy, managed by root name servers.
- **Top-Level Domain (TLD):** The rightmost segment following the final dot:
  - **gTLD (Generic TLD):** `.com`, `.org`, `.net`, `.edu`, `.gov`
  - **ccTLD (Country-Code TLD):** `.in`, `.uk`, `.ru`, `.jp`
- **Second-Level Domain (2LD):** The registered domain name directly beneath the TLD (e.g., `tryhackme` in `tryhackme.com`).
- **Subdomain:** Logical divisions prefixed to the second-level domain (e.g., `admin.tryhackme.com` or `mail.google.com`).

---

## 2. Common DNS Record Types

| Record Type | Purpose | Example Value |
| :--- | :--- | :--- |
| **`A`** | Maps a domain/subdomain to an **IPv4** address (32-bit). | `104.26.10.229` |
| **`AAAA`** | Maps a domain/subdomain to an **IPv6** address (128-bit). | `2606:4700:20::681a:ae5` |
| **`CNAME`** | Canonical Name; aliases one domain name to another domain name (never directly to an IP). | `www.example.com` $\rightarrow$ `example.com` |
| **`MX`** | Mail Exchange; routes incoming email to designated mail servers using priority values (lower number = higher priority). | `10 mail.example.com` |
| **`TXT`** | Stores arbitrary text metadata; heavily used for domain ownership verification and email security (`SPF`, `DKIM`, `DMARC`). | `v=spf1 include:_spf.google.com ~all` |
| **`NS`** | Name Server; delegates a DNS zone to use specific authoritative name servers. | `ns1.cloudflare.com` |

---

## 3. DNS Resolution Flow (Step-by-Step)
When querying `www.example.com`, resolution typically follows this sequence:

1. **Local Cache Check:** The OS checks its local DNS cache and `/etc/hosts` (Linux) or `C:\Windows\System32\drivers\etc\hosts` (Windows).
2. **Recursive Resolver:** If uncached, the query goes to a Recursive DNS Server (usually your ISP or a public resolver like `1.1.1.1` / `8.8.8.8`).
3. **Root Name Server:** The recursive resolver queries a Root Server, which responds with the referral address for the `.com` TLD server.
4. **TLD Name Server:** The recursive resolver queries the `.com` TLD server, which responds with the Authoritative Name Server (`NS`) for `example.com`.
5. **Authoritative Name Server:** The authoritative server returns the actual `A` record IP address for `www.example.com`.
6. **Caching (TTL):** The recursive resolver caches the answer for the duration of the record's **Time To Live (TTL)** (in seconds) and returns the IP to the client.

---

## 4. Verification Commands (`nslookup` & `dig`)

```bash
# Query default A record
nslookup tryhackme.com

# Query specific record types (MX, TXT, NS)
dig tryhackme.com MX +short
dig tryhackme.com TXT +short

# Query a specific DNS resolver directly (e.g., Cloudflare 1.1.1.1)
dig @1.1.1.1 tryhackme.com A
