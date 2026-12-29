# TryHackMe: Metasploit: Introduction

- **Platform:** TryHackMe (Cyber Security 101 / Exploitation Basics)
- **Date Completed:** 2026-12-29
- **Status:** Completed (5/5 Tasks, 80 Points)

## Key Concepts & Architecture
- **Metasploit Pro vs. Framework:** Pro is the commercial GUI version with automated workflows; Metasploit Framework is the open-source CLI toolkit used via `msfconsole`.
- **Core Module Types:**
  - **Exploit:** Code that takes advantage of a specific vulnerability on a target system.
  - **Payload:** Code executed on the target after successful exploitation (e.g., reverse shells, Meterpreter).
  - **Auxiliary:** Non-exploitation modules for scanning, fuzzing, sniffing, and enumeration.
  - **Encoders:** Obfuscate payloads to avoid basic signature-based detection (not guaranteed to bypass modern AV/EDR).
  - **NOPs (No Operation):** Padding instructions (`\x90` in x86) used to keep payload sizes consistent and stabilize buffer overflow sleds.
  - **Post:** Post-exploitation modules used for enumeration, privilege escalation, and lateral movement after gaining access.
- **Payload Naming & Staging:**
  - **Singles (Inline):** Self-contained payloads delivered in one step (indicated by underscores, e.g., `windows/x64/pingback_reverse_tcp`).
  - **Staged:** Split into a small **stager** (establishes connection) and a larger **stage** (downloaded afterward), indicated by forward slashes (e.g., `windows/x64/meterpreter/reverse_tcp`).

## Essential `msfconsole` Commands
| Command | Purpose |
| :--- | :--- |
| `search <term>` | Find modules by CVE, service, or platform (e.g., `search ms17-010`, `search type:auxiliary`) |
| `use <id/path>` | Load a specific module into context |
| `info` | Display module description, targets, references, and authors |
| `show options` | View configurable parameters (`RHOSTS`, `RPORT`, `LHOST`, `LPORT`) |
| `show payloads` | List payloads compatible with the active exploit |
| `set <PARAM> <VAL>` | Configure an option for the active module (`setg` sets globally; `unset` clears) |
| `check` | Verify if a target is vulnerable without launching the full exploit (when supported) |
| `exploit` / `run` | Execute the configured module (`-z` runs the session in the background) |
| `sessions -l` / `-i <id>` | List active sessions or interact with a specific session |

## Lab Practice Summary
- Launched `msfconsole`, enumerated target SMB services, and verified vulnerability status against the lab machine using `ms17_010_eternalblue`.
- Configured target (`RHOSTS`) and listener (`LHOST`) parameters, selected a compatible payload, and established a remote session.

## Business Impact & Remediation
- **Risk:** Unpatched network services like SMBv1 (MS17-010 / EternalBlue) allow unauthenticated remote code execution (RCE), giving attackers full system-level access and enabling rapid lateral movement or ransomware deployment across internal networks.
- **Mitigation:**
  - Enforce timely patch management for critical OS and service vulnerabilities (e.g., applying MS17-010 security updates).
  - Disable legacy and insecure protocols such as SMBv1 across endpoints and servers.
  - Segment internal networks and restrict exposure of administrative/file-sharing ports (TCP 445) via host and perimeter firewalls.
  - Monitor endpoint telemetry via EDR/SIEM for anomalous process creation and outbound reverse-shell connections.
