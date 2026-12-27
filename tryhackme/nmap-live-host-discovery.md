# TryHackMe: Nmap Live Host Discovery

**Date:** December 27, 2026  
**Phase:** Phase 1 — IT Foundations / Network Reconnaissance  
**Tools:** Nmap, Wireshark, TryHackMe AttackBox  

---

## Key Concepts & Protocol Layers
Host discovery identifies active devices before port scanning to save time and minimize network noise. Nmap leverages protocols across three TCP/IP layers[cite: 3]:
* **Link Layer:** ARP (local subnet only; broadcasts cannot cross routers)[cite: 2, 3].
* **Network Layer:** ICMP (Echo Type 8/0, Timestamp Type 13/14, Address Mask Type 17/18)[cite: 3, 7, 9].
* **Transport Layer:** TCP (SYN, ACK) and UDP (triggers ICMP Port Unreachable on closed ports)[cite: 1, 3, 6].

---

## Target Enumeration & Host Discovery Commands

| Scan Type | Nmap Command | Probe Sent | Behaviour / Notes |
| :--- | :--- | :--- | :--- |
| **List Targets (No Scan)** | `nmap -sL -n <TARGET>` | None | Lists target IPs without sending packets[cite: 4]. |
| **ARP Ping Scan** | `sudo nmap -PR -sn <SUBNET>` | ARP Request | Fastest and most reliable on local Ethernet/Wi-Fi[cite: 5, 9]. |
| **ICMP Echo Scan** | `sudo nmap -PE -sn <TARGET>` | ICMP Type 8 | Standard ping; frequently blocked by host firewalls[cite: 7, 9]. |
| **ICMP Timestamp Scan** | `sudo nmap -PP -sn <TARGET>` | ICMP Type 13 | Bypasses firewalls that only block Echo requests[cite: 7, 9]. |
| **ICMP Address Mask Scan** | `sudo nmap -PM -sn <TARGET>` | ICMP Type 17 | Queries subnet mask; useful when Echo is filtered[cite: 7, 9]. |
| **TCP SYN Ping** | `sudo nmap -PS22,80,443 -sn <TARGET>` | TCP SYN | Half-open probe; detects hosts allowing specific TCP ports[cite: 6, 9]. |
| **TCP ACK Ping** | `sudo nmap -PA22,80,443 -sn <TARGET>` | TCP ACK | Elicits TCP `RST` from live hosts; bypasses stateless firewalls[cite: 6, 9]. |
| **UDP Ping** | `sudo nmap -PU53,161 -sn <TARGET>` | UDP Packet | Closed ports reply with ICMP Port Unreachable (confirms host is up)[cite: 1, 6]. |
| **Reverse-DNS Lookup** | `nmap -R <TARGET>` | DNS PTR Query | Forces rDNS resolution on all target IPs, including offline hosts[cite: 8, 9]. |

---

## Business Impact & Remediation
* **Business Impact:** Unrestricted internal ARP, ICMP, and TCP/UDP discovery allows attackers who gain initial foothold to rapidly map live servers, domain controllers, and internal subnet architecture (`dc01`, `mail`) via reverse-DNS records, accelerating lateral movement[cite: 5, 8].
* **Remediation:**
  * Implement **VLAN segmentation** and internal firewalls to block unnecessary ICMP (Types 8, 13, 17) and restrict cross-subnet scanning[cite: 2, 7].
  * Enable **Dynamic ARP Inspection (DAI)** on managed switches to prevent ARP spoofing and unauthorized Layer 2 enumeration.
  * Strip sensitive role-identifying hostnames from internal **reverse-DNS (PTR)** zones[cite: 8].
