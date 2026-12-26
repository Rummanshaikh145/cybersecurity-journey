# Lab: LAN Connectivity (ARP/ICMP) & Live HTTP/DNS Packet Analysis

**Tools:** Cisco Packet Tracer 9.0, Wireshark, Windows CMD (`ping`, `arp`, `curl`) | **Date:** 2026-12-26

## Part 1: Cisco Packet Tracer — Layer 2/3 LAN Verification
1. **Topology Setup:**
   - Replaced an initial router (`PT8200`, which starts with interfaces administratively down) with a Layer 2 **Cisco 2960-24TT Switch** (`Switch0`)[cite: 15, 16].
   - Connected `PC0` (`FastEthernet0/1`) and `PC1` (`FastEthernet0/2`) using Copper Straight-Through cables[cite: 16].
2. **IP Addressing:**
   - `PC0`: `192.168.1.10/24`
   - `PC1`: `192.168.1.11/24`
3. **Verification:**
   - Executed `ping 192.168.1.11` from `PC0`: **4 packets sent, 4 received, 0% loss** (`time<1ms`, `TTL=128`)[cite: 17].
   - Executed `arp -a` on `PC0`: Verified dynamic MAC resolution mapping `192.168.1.11` to `0009.7c5b.56c5`[cite: 18].

## Part 2: Wireshark — Live DNS & HTTP Header Inspection
1. **Capture Configuration:**
   - Captured traffic on the active network interface using display filter `dns || http` while running `curl -I http://example.com`[cite: 19].
2. **Packet Findings:**
   - **DNS Resolution (Frames 2088–2091):** Host queried local resolver (`172.31.228.147`) over **UDP port 53** for `example.com`, receiving both IPv4 `A` records (`104.20.23.154`, `172.66.147.243`) and IPv6 `AAAA` records (`2606:4700:83b5:72db:f2a7:a6b:ef6b:ff98`)[cite: 19].
   - **HTTP Exchange (Frames 2096 & 2100):** Client transmitted `HEAD / HTTP/1.1` over IPv6 and received `HTTP/1.1 200 OK` in plaintext[cite: 19].

## Screenshots
- `assets/pt-lan-ping-arp.png` *(sanitized Packet Tracer topology, ping, and ARP table output)*[cite: 16, 17, 18]
- `assets/wireshark-dns-http.png` *(sanitized Wireshark `dns || http` capture)*[cite: 19]

## Business Impact & Remediation
- **Business Impact:** Unencrypted protocols such as plaintext **HTTP** and standard **DNS** expose request paths, headers, and browsing metadata to passive network sniffing on shared local networks, while unauthenticated **ARP** allows attackers on the same Layer 2 broadcast domain to perform ARP spoofing / Man-in-the-Middle (MitM) interception[cite: 18, 19].
- **Remediation:**
  1. Enforce **HTTPS (TLS 1.3)** across all internal and external web services and enable **HSTS** to prevent plaintext HTTP fallback[cite: 19].
  2. Enable **Dynamic ARP Inspection (DAI)** and **DHCP Snooping** on enterprise access switches (e.g., Cisco Catalyst 2960) to block spoofed ARP replies[cite: 16, 18].
  3. Deploy encrypted DNS (**DNS over HTTPS / DoH** or **DNS over TLS / DoT**) on endpoints to protect DNS queries from local interception[cite: 19].
