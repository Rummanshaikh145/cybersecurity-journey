# TryHackMe: Nmap Live Host Discovery

**Date:** December 27, 2026  
**Phase:** Phase 1 — IT Foundations / Network Reconnaissance  
**Tools:** Nmap, Wireshark, TryHackMe Network Simulator  

---

## Key Concepts & Protocol Layers
Host discovery identifies active systems before port scanning to save time and minimize unnecessary network noise[cite: 1]. Nmap uses protocols across three TCP/IP layers[cite: 3]:
* **Link Layer:** ARP (local subnet only; broadcasts stop at routers)[cite: 2, 3].
* **Network Layer:** ICMP (Echo Type 8/0, Timestamp Type 13/14, Address Mask Type 17/18)[cite: 3, 7, 9].
* **Transport Layer:** TCP (SYN, ACK) and UDP (closed ports return ICMP Port Unreachable)[cite: 1, 3, 6].

---

## Host Discovery & Enumeration Reference

| Scan Type | Nmap Command | Probe Sent | Technical Behaviour |
| :--- | :--- | :--- | :--- |
| **List Targets (No Scan)** | `nmap -sL -n <TARGET>` | None | Lists target IP addresses without sending packets[cite: 4]. |
| **ARP Ping Scan** | `sudo nmap -PR -sn <SUBNET>` | ARP Request | Fastest and most reliable discovery on local Ethernet/Wi-Fi[cite: 5, 9]. |
| **ICMP Echo Scan** | `sudo nmap -PE -sn <TARGET>` | ICMP Type 8 | Standard ping; frequently blocked by host firewalls[cite: 7, 9]. |
| **ICMP Timestamp Scan** | `sudo nmap -PP -sn <TARGET>` | ICMP Type 13 | Bypasses firewalls that only filter Echo requests[cite: 7, 9]. |
| **ICMP Address Mask Scan** | `sudo nmap -PM -sn <TARGET>` | ICMP Type 17 | Queries subnet mask; useful when Echo is blocked[cite: 7, 9]. |
| **TCP SYN Ping** | `sudo nmap -PS22,80,443 -sn <TARGET>` | TCP SYN | Half-open probe; detects hosts allowing specific TCP ports[cite: 6, 9]. |
| **TCP ACK Ping** | `sudo nmap -PA22,80,443 -sn <TARGET>` | TCP ACK | Elicits TCP `RST` from live hosts; bypasses stateless firewalls[cite: 6, 9]. |
| **UDP Ping** | `sudo nmap -PU53,161 -sn <TARGET>` | UDP Packet | Closed ports reply with ICMP Port Unreachable, confirming host is live[cite: 1, 6]. |
| **Reverse-DNS Lookup** | `nmap -R <TARGET>` | DNS PTR Query | Forces rDNS resolution on all targets, including offline hosts[cite: 8, 9]. |

---

## Business Impact & Remediation
* **Business Impact:** Unrestricted internal ARP, ICMP, and TCP/UDP discovery allows attackers who gain an initial foothold to rapidly map live servers, domain controllers, and internal subnet architecture (`dc01`, `mail`) via reverse-DNS records, accelerating lateral movement[cite: 5, 8].
* **Remediation:**
  * Implement **VLAN segmentation** and internal firewalls to block unnecessary ICMP (Types 8, 13, 17) and restrict cross-subnet probing[cite: 2, 7].
  * Enable **Dynamic ARP Inspection (DAI)** on managed switches to prevent ARP spoofing and unauthorized Layer 2 enumeration.
  * Remove role-identifying hostnames from internal **reverse-DNS (PTR)** zones[cite: 8].
