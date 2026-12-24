# 🧪 Lab: Layer 2/3 Switching, ARP Resolution & ICMP Simulation

**Date:** December 24, 2026  
**Phase:** Phase 1 — IT Foundations  
**Tool:** Cisco Packet Tracer 9.0.0 (`2960-24TT` Switch + 2 Endpoints)

---

## 1. Objective
Simulate a local area network (LAN) in Cisco Packet Tracer to observe how a Layer 2 switch builds its MAC address table (CAM table) and how endpoints resolve IPv4 addresses into MAC addresses using **ARP** before exchanging **ICMP** Echo frames.

---

## 2. Topology & Addressing Table

```text
[ PC0 ] (Fa0) <——— Copper Straight-Through ———> (Fa0/1) [ Switch0: 2960-24TT ] (Fa0/2) <——— Copper Straight-Through ———> (Fa0) [ PC1 ]
