# IIITDM bWAPP Security Manuals

**Tharun Kumar S** · Cybersecurity internship · IIITDM Kancheepuram · December 2026

Two illustrated lab manuals explore what happens when a user signs in and signs out of bWAPP. Each compares the **Low**, **Medium** and **High** security levels and connects the observed behaviour to practical safeguards.

## Read the manuals

| Lab | Question | Read online | PDF |
| --- | --- | --- | --- |
| 01 · Weak Passwords | When does bWAPP accept a predictable password? | [Read manual](Weak-Passwords/README.md) | [48 pages](Weak-Passwords/PDF/Broken-Authentication-Weak-Passwords.pdf) |
| 02 · Logout Management | Does logging out invalidate the session on the server? | [Read manual](Logout-Management/README.md) | [52 pages](Logout-Management/PDF/Broken-Authentication-Logout-Management.pdf) |

### Compare the findings

- **Weak Passwords** · [Results](Weak-Passwords/README.md#section-6) · [Mitigation](Weak-Passwords/README.md#section-8)
- **Logout Management** · [Results](Logout-Management/README.md#section-6) · [Mitigation](Logout-Management/README.md#section-8)

## Lab environment

The manuals use Kali Linux and bee-box in Oracle VirtualBox. Burp Suite Community Edition captures browser traffic for comparison across security levels.

> Use these exercises only in a controlled lab where you have permission to test. The findings describe the documented bWAPP configuration.

## Offline reading

[Download both manuals and screenshots](https://github.com/tharunkumar-77/IIITDM-bWAPP-Security-Manuals/archive/refs/heads/main.zip), extract the ZIP, then open either manual’s `HTML/index.html` in a browser. Keep the adjacent `images` folder in place. On GitHub, use **Read manual** above for the formatted version.
