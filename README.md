# IIITDM bWAPP Security Manuals

Technical lab manuals prepared during an academic cybersecurity internship at **IIITDM Kancheepuram**. The documentation covers two Broken Authentication scenarios in the bWAPP (buggy web application) training environment.

## Manuals

### 1. Broken Authentication – Weak Passwords
A technical walkthrough covering weak-password authentication, the lab environment, testing methodology, observed behaviour, security-level comparisons, impact, and mitigation guidance.

### 2. Broken Authentication – Logout Management
A technical walkthrough covering insecure logout/session handling, HTTP request and response analysis, session invalidation checks, browser caching considerations, security-level comparisons, impact, and mitigation guidance.

## Documentation formats

Each manual is intended to be available in both formats:

- **PDF** – downloadable, print-friendly reference.
- **HTML** – browser-readable version with embedded screenshots and supporting visual evidence.

## Lab environment and tools

The documented lab setup uses:

- Oracle VirtualBox
- Kali Linux
- bee-box virtual machine
- bWAPP
- Burp Suite Community Edition
- Firefox / Burp browser
- Virtual machine network configuration for isolated lab connectivity

## Repository structure

```text
.
├── README.md
├── Weak-Passwords/
│   ├── PDF/
│   │   └── Broken-Authentication-Weak-Passwords.pdf
│   └── HTML/
│       ├── index.html
│       └── images/
└── Logout-Management/
    ├── PDF/
    │   └── Broken-Authentication-Logout-Management.pdf
    └── HTML/
        ├── index.html
        └── images/
```

## Intended use

These manuals are provided for educational and authorized security-testing purposes in a controlled bWAPP lab. Use the procedures only in environments you own or have explicit permission to assess.

The walkthroughs document lab observations and testing steps; they are not a guarantee that every deployment will behave identically. Results can vary with application configuration, browser behaviour, and security settings.

## Credits and context

Prepared as technical documentation during an internship at **IIITDM Kancheepuram**. The work focuses on documenting the vulnerability concepts, lab setup, testing process, evidence, and defensive recommendations.

---

**Note:** Screenshots and other visual assets referenced by the HTML manuals should remain in their corresponding `HTML/images/` directories so that the pages render correctly.
