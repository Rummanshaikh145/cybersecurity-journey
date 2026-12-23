# Hands-On Lab: Wireshark Packet Inspection (ARP & ICMP)

**Date:** 2026-12-23  
**Phase:** Phase 1 — IT Foundations & Defensive Basics  
**Tools:** Wireshark 4.6.4, Npcap 1.87, Windows Command Prompt (`ping`, `ipconfig`, `route`)  
**Display Filter:** `icmp || arp`  

---

## 1. Lab Objective
Capture and inspect live Layer 2 (**Ethernet II / ARP**) and Layer 3 (**IPv4 / ICMP**) traffic to understand how local address resolution, MAC-to-IP mapping, and internet hop routing operate at the packet level.

---

## 2. Network Environment & Sanitized Topology
* **Active Interface:** `Ethernet 2` (USB RNDIS Internet Sharing)
* **Host IPv4 Address:** `172.31.228.239` (MAC: `6a:11:0b:xx:xx:xx` [redacted])
* **Default Gateway IPv4:** `172.31.228.147` (MAC: `1a:70:1d:xx:xx:xx` [redacted])
* **External Target:** `8.8.8.8` (Google Public DNS)

---

## 3. Packet-Level Breakdown

### A. ARP Resolution (Layer 2 <-> Layer 3 Mapping)
* **ARP Request (Frame 7469):**
  * **Source MAC:** `6a:11:0b:xx:xx:xx` -> **Destination MAC:** Broadcast (`ff:ff:ff:ff:ff:ff`) / Gateway
  * **Payload:** `Who has 172.31.228.147? Tell 172.31.228.239`
  * **Purpose:** Before transmitting IPv4 packets off the local subnet, the host must resolve the Default Gateway's logical IPv4 address into a physical Layer 2 MAC address.
* **ARP Reply (Frame 7470):**
  * **Payload:** `172.31.228.147 is at 1a:70:1d:xx:xx:xx`
  * **Purpose:** Updates the local ARP cache so subsequent outbound frames can be addressed directly to the gateway's MAC.

### B. ICMP Echo Request & Reply (Connectivity & TTL Hop Analysis)
* **External Ping (`172.31.228.239` -> `8.8.8.8`, Frames 8781–8782):**
  * **Request (`Type 8`):** Sent with Windows default `TTL=128`.
  * **Reply (`Type 0`):** Returned with `TTL=113`, indicating the packet traversed **15 intermediate router hops** (128 - 113 = 15).
* **Local Gateway Ping (`172.31.228.239` -> `172.31.228.147`, Frames 9108–9109):**
  * **Request (`Type 8`):** Sent with `TTL=128`.
  * **Reply (`Type 0`):** Returned with `TTL=64` (standard Linux/Android initial TTL), confirming a **direct 0-hop local link**.

---

## 4. Operational Security (OpSec) & Capture Hygiene Notes
* **Interface Verification:** When multiple virtual or physical interfaces exist (e.g., VirtualBox Host-Only `192.168.56.1` vs. active WAN adapter), verify the active route via `route print 0.0.0.0` before capturing.
* **Traffic Sanitization:** Mask hardware MAC addresses and strip background traffic (multicast/P2P) before committing captures or writeups to public repositories.

---

## 5. Executive Business Impact & Remediation Takeaway
* **Business Impact:**
  * **ARP Spoofing (Man-in-the-Middle):** Because ARP lacks cryptographic authentication, an attacker on the same LAN/Wi-Fi can forge ARP replies to impersonate the default gateway, silently intercepting cleartext credentials and session traffic.
  * **ICMP Tunneling & Reconnaissance:** Unrestricted ICMP echo traffic allows threat actors to map internal live hosts or exfiltrate stolen data covertly inside ICMP data payloads.
* **Remediation:**
  * Enable **Dynamic ARP Inspection (DAI)** and **DHCP Snooping** on managed Layer 2 switches to drop forged ARP packets.
  * Configure **static ARP entries** for critical gateways and servers where feasible.
  * Implement **IDS/SIEM detection rules** to flag duplicate IP-to-MAC bindings, unusually large ICMP payloads, or high-frequency echo bursts.
