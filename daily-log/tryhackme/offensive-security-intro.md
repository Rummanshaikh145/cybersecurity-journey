# TryHackMe — Offensive Security Intro

- **Path:** Pre Security → Introduction to Cyber Security
- **Date Completed:** 21 December 2026
- **Difficulty:** Info / Beginner

## Summary
Introduced the core mindset of offensive security—simulating real-world attacks in authorized environments to find and fix vulnerabilities before malicious actors exploit them.

## Key Concepts & Tools Used
- **Directory Brute-Forcing (`dirb`):** Used `dirb http://fakebank.thm` in the terminal to enumerate hidden web directories and endpoints against a wordlist.
- **Broken Access Control / Exposed Admin Endpoints:** Discovered an unauthenticated hidden transfer panel at `http://fakebank.thm/bank-transfer` alongside `/images`.

## Walkthrough Steps
1. Launched the browser-based target machine hosting `http://fakebank.thm` (showing account `8881` with a negative balance of `-$1,232.32`).
2. Ran `dirb http://fakebank.thm` in the terminal and identified two valid paths:
   - `http://fakebank.thm/images` (HTTP 301)
   - `http://fakebank.thm/bank-transfer` (HTTP 200)
3. Navigated to `http://fakebank.thm/bank-transfer` in Firefox, which exposed an unprotected staff cash deposit portal.
4. Deposited `$2000` into account `8881` to bring the balance positive and retrieved the flag (`BANK-HACKED`).

## Takeaway
Never rely on "security through obscurity"—hiding an admin URL without proper authentication and authorization controls leaves it easily discoverable with basic directory enumeration tools like `dirb`.
