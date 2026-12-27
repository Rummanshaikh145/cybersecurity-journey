# Lab 02: Cross-Subnet Routing & ARP Broadcast Boundaries

**Date:** December 27, 2026  
**Phase:** Phase 1 — IT Foundations / Networking  
**Tools:** Cisco Packet Tracer 9.0 (`2911` Router, `2960-24TT` Switches)  

---

## Lab Topology & Addressing

```text
[PC0: 192.168.1.10] ──┐                         ┌── [PC2: 192.168.2.10]
                      ├── [Switch0] ── [Router2] ── [Switch1] ──┤
[PC1: 192.168.1.11] ──┘  (192.168.1.1)   (192.168.2.1)          └── [PC3: 192.168.2.11]


---

### 4. Screenshot Upload (`assets/packet-tracer-cross-subnet-routing.png`)
* Upload your Packet Tracer screenshot (showing the green topology + `PC0` `ping` / `arp -a` results) into `assets/` and name it **`packet-tracer-cross-subnet-routing.png`** so the image link in `lab-02-cross-subnet-routing-arp-icmp.md` renders automatically[cite: 13, 23].
* *(Optional)* Suggested Git commit message: `Add Dec 27 log, Nmap Host Discovery notes, and Lab 02 Cross-Subnet Routing`

Reply **"pushed"** once you've uploaded everything, or share your **Software Engineering practical** if you want to study next!
