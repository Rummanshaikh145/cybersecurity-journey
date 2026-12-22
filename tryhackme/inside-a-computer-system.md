# TryHackMe — Inside a Computer System (Cold Boot Forensics Lab)

- **Path:** Pre Security → Computer Fundamentals
- **Date Completed:** 22 December 2026
- **Difficulty:** Info / Beginner

## Summary
Performed a hardware forensic rebuild on a disassembled workstation recovered from a breach scene by identifying genuine components, discarding decoy parts, and booting the OS to retrieve and transmit the evidence file.

## Hardware Assembly (`7/7` Valid Components)
- **Core Compute & Memory:** Motherboard, `COLD BOOT` CPU, CPU Cooler, and DDR RAM module.
- **Graphics, Storage & Power:** Dual-fan GPU, internal storage drive, case fans, and Power Supply Unit (PSU).
- **Decoys Filtered Out:** Removed extraneous/incompatible hardware found at the scene (extra heatsink blocking RAM slots, loose PCIe cards/drives not belonging to the target rig).

## Business Impact & Remediation
- **Forensic Integrity:** Seating components accurately and verifying hardware authenticity before powering on prevents physical damage and preserves volatile/non-volatile digital evidence during incident investigations.
