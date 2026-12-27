# Lab 02: Cross-Subnet Routing & ARP/ICMP Inspection

**Date:** December 27, 2026  
**Tools:** Cisco Packet Tracer 9.0, Wireshark  

---

## Lab Objectives
1. Configure a multi-subnet topology (`192.168.1.0/24` and `192.168.2.0/24`) using a Layer 3 Router.
2. Prove Layer 2 ARP broadcast boundaries vs. Layer 3 ICMP routability.
3. Inspect live ICMP Echo Request/Reply (Types 8 & 0) and ARP resolution frames in Wireshark.

---

## Key Observations
* **ARP Boundary:** `PC0` (`192.168.1.10`) resolves only the MAC address of its Default Gateway (`192.168.1.1`). ARP broadcasts do not cross the router into `192.168.2.0/24`.
* **Cross-Subnet ICMP:** After initial ARP resolution on both segments, ICMP Echo packets route cleanly between `192.168.1.10` and `192.168.2.10` with `0%` packet loss.
* **Wireshark Inspection:** Verified `icmp || arp` display filter, distinguishing Layer 2 broadcast MAC resolution from Layer 3 IP-to-IP ICMP ping probes.

---

## Business Impact & Remediation
* **Business Impact:** Flat, unsegmented networks allow Layer 2 ARP reconnaissance and spoofing across all endpoints, while unrestricted ICMP routing lets attackers enumerate internal subnets once a single host is compromised.
* **Remediation:**
  * Segment departments into isolated subnets/VLANs separated by Layer 3 routers or firewalls.
  * Apply Access Control Lists (ACLs) to restrict unnecessary inter-subnet ICMP traffic.
  * Enable Dynamic ARP Inspection (DAI) and DHCP Snooping on access switches to block ARP cache poisoning.
