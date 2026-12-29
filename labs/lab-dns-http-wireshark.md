# Lab 03: Live DNS & HTTP Packet Analysis + Linux File Permissions

- **Date:** 2026-12-29
- **Phase:** Phase 1 — IT Foundations (Networking & Linux Administration)
- **Environment:** Windows 11 Host (Wireshark), Kali Linux VM (VirtualBox)

## Objective
1. Capture and inspect live DNS resolution (`UDP/53` and `TCP/53`) and plaintext HTTP (`TCP/80`) traffic in Wireshark to observe unencrypted protocol behavior.
2. Practice configuring least-privilege file permissions (`chmod`) and auditing active network sockets (`ss`) on Kali Linux.

---

## Part 1: Wireshark DNS & HTTP Packet Capture

### Commands Executed
```bash
nslookup example.com
curl -I [http://example.com](http://example.com)

### Evidence Screenshot
![Wireshark DNS and HTTP Capture](../assets/lab03-wireshark-dns-http.png)


