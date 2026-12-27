# Lab 02: Cross-Subnet Routing & ARP Broadcast Boundaries

**Date:** December 27, 2026  
**Phase:** Phase 1 — IT Foundations / Networking  
**Tools:** Cisco Packet Tracer 9.0 (`2911` Router, `2960-24TT` Switches)  
## Lab Evidence
![Cross-Subnet Routing & ARP Cache Verification](../assets/packet-tracer-cross-subnet-routing.png)

---

## Lab Objectives
1. Configure a dual-subnet IPv4 network (`192.168.1.0/24` and `192.168.2.0/24`) interconnected via a Layer 3 Cisco `2911` router.
2. Verify end-to-end cross-subnet ICMP reachability and TTL hop decrement behaviour.
3. Demonstrate Layer 2 ARP broadcast boundaries by inspecting local ARP caches (`arp -a`) across routed segments.

---

## Network Topology & Addressing

```text
[PC0: 192.168.1.10] ──┐                         ┌── [PC2: 192.168.2.10]
                      ├── [Switch0] ── [Router2] ── [Switch1] ──┤
[PC1: 192.168.1.11] ──┘  (192.168.1.1)   (192.168.2.1)          └── [PC3: 192.168.2.11]
```

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Router2 (`2911`)** | `GigabitEthernet0/0` | `192.168.1.1` | `255.255.255.0` | N/A |
| **Router2 (`2911`)** | `GigabitEthernet0/1` | `192.168.2.1` | `255.255.255.0` | N/A |
| **PC0** | `FastEthernet0` | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **PC1** | `FastEthernet0` | `192.168.1.11` | `255.255.255.0` | `192.168.1.1` |
| **PC2** | `FastEthernet0` | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` |
| **PC3** | `FastEthernet0` | `192.168.2.11` | `255.255.255.0` | `192.168.2.1` |

---

## Router IOS Configuration
```ios
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
end
write memory
```

---

## Verification & Technical Observations

### 1. Cross-Subnet ICMP Reachability (`PC0` → `PC2` & `PC3`)
```cmd
C:\>ping 192.168.2.10

Pinging 192.168.2.10 with 32 bytes of data:

Request timed out.
Reply from 192.168.2.10: bytes=32 time<1ms TTL=127
Reply from 192.168.2.10: bytes=32 time<1ms TTL=127
Reply from 192.168.2.10: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),

C:\>ping 192.168.2.11

Pinging 192.168.2.11 with 32 bytes of data:

Request timed out.
Reply from 192.168.2.11: bytes=32 time=6ms TTL=127
Reply from 192.168.2.11: bytes=32 time<1ms TTL=127
Reply from 192.168.2.11: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.2.11:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
```
* **TTL Decrement (`TTL=127`):** Windows hosts originate ICMP packets with a default TTL of `128`. Receiving `TTL=127` confirms the packets traversed exactly one Layer 3 hop (`Router2`).
* **Initial Packet Timeout:** The first ping request to each remote host timed out while `Router2` performed an ARP broadcast on `192.168.2.0/24` to resolve the destination MAC addresses. Subsequent packets succeeded immediately once ARP entries were cached.

### 2. Layer 2 ARP Boundary Verification (`arp -a`)
```cmd
C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.1.1           0060.3e8e.9501        dynamic
```
* **Broadcast Domain Isolation:** Even after communicating with both `192.168.2.10` and `192.168.2.11`, `PC0`'s ARP table stores **only** its Default Gateway (`192.168.1.1`). Layer 2 ARP broadcasts do not cross routers; `PC0` encapsulates remote traffic using `Router2`'s MAC address, and `Router2` rewrites the Layer 2 frame header for the destination subnet.

---

## Lab Evidence
![Cross-Subnet Routing & ARP Cache Verification](../assets/packet-tracer-cross-subnet-routing.png)

---

## Business Impact & Remediation
* **Business Impact:** Flat, unsegmented corporate networks expose every connected workstation and server to Layer 2 ARP reconnaissance and Man-in-the-Middle (MitM) ARP spoofing attacks, while unrestricted inter-subnet ICMP routing allows an attacker who compromises a single endpoint to map adjacent internal subnets and accelerate lateral movement.
* **Remediation:**
  * **Network Segmentation:** Partition departments, critical servers, and user endpoints into isolated subnets/VLANs separated by Layer 3 routers or internal firewalls.
  * **Inter-Subnet Access Control:** Enforce Access Control Lists (ACLs) at subnet gateways to block unnecessary cross-subnet ICMP probes and restrict lateral movement paths.
  * **Switch Port Hardening:** Enable **Dynamic ARP Inspection (DAI)** and **DHCP Snooping** on access switches (`2960-24TT`) to validate ARP replies and prevent ARP cache poisoning attacks.
