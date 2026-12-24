# 🧪 Lab: TCP 3-Way Handshake, Session Lifecycle & Retransmission Analysis

**Date:** December 24, 2026  
**Phase:** Phase 1 — IT Foundations  
**Tools:** Wireshark 4.6.4 (`Ethernet 2`), Windows Command Prompt (`curl`)

---

## 1. Objective
Capture live TCP connections on `Ethernet 2` to inspect the **3-Way Handshake** (`SYN`, `SYN-ACK`, `ACK`), trace a full application-layer stream, and identify transport anomalies such as **TCP Retransmissions** and locally administered MAC headers.

---

## 2. Capture Methodology & Filters
1. Started live packet capture on interface **`Ethernet 2`**.
2. Applied display filter `tcp.flags.syn == 1` to isolate initial TCP connection attempts while executing `curl -I https://example.com`.
3. Selected a completed DNS-over-TCP session (port `53`) and used **Follow → TCP Stream** (`tcp.stream eq 4`) to inspect the full connection lifecycle from establishment to teardown.

---

## 3. Packet-Level Observations (`tcp.stream eq 4`)

| Packet # | Direction | Flags | Seq / Ack (Relative) | Role in Session |
| :--- | :--- | :--- | :--- | :--- |
| **9** | Client $\rightarrow$ DNS (`48580 → 53`) | `[SYN]` (`0x002`) | `Seq=0` | Initiates TCP connection (`MSS=1460`, `SACK_PERM`) |
| **14** | DNS $\rightarrow$ Client (`53 → 48580`) | `[SYN, ACK]` (`0x012`) | `Seq=0, Ack=1` | Acknowledges client SYN and synchronizes sequence |
| **15** | Client $\rightarrow$ DNS (`48580 → 53`) | `[ACK]` (`0x010`) | `Seq=1, Ack=1` | Completes 3-way handshake; session established |
| **20–34** | Bidirectional | `[PSH, ACK]` / `[ACK]` | Data Transfer | DNS A-record query and IPv4 response payload |
| **42–50** | Bidirectional | `[FIN, ACK]` $\rightarrow$ `[ACK]` | `Seq=45/61` | Graceful 4-way TCP connection teardown |

### Additional Protocol Findings
* **TCP Retransmissions:** Observed `[TCP Retransmission]` frames on outbound IPv6 HTTPS (`443`) `SYN` packets where remote acknowledgments timed out prior to RTO expiration.
* **Ethernet II Frame Header:** Verified the **LG (Locally Administered) bit = 1** on interface MAC addresses, indicating randomized/software-assigned MAC addressing typical of tethered network adapters.

---

## 🛡️ Business Impact & Remediation
* **Business Impact:** Attackers exploit the TCP 3-way handshake via **SYN Flood** denial-of-service attacks—sending high volumes of spoofed `SYN` packets without completing the final `ACK`—which exhausts server half-open connection queues and causes legitimate user outages. Unmonitored TCP retransmissions also signal network congestion, packet loss, or silent firewall drops.
* **Remediation:**
  1. **Enable TCP SYN Cookies:** Configure perimeter firewalls and Linux/Windows servers to use SYN cookies so half-open connections do not consume memory state tables under high connection load.
  2. **Tune Firewall Connection Limits & Rate Limiting:** Enforce per-source SYN rate limits and aggressive half-open timeout thresholds at the network edge.
  3. **Monitor Retransmission Spikes:** Track abnormal `tcp.analysis.retransmission` ratios in network monitoring tools to detect degraded links, asymmetric routing, or upstream blackholing early.
