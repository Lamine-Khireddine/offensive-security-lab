# Methodology

[← Back to the README](../README.md)

Every target was taken through the same repeatable process. This is the structure of a standard penetration test, and keeping it identical for each machine makes the report consistent and the findings comparable.

## The four phases

### 1. Enumeration
Map the attack surface before touching anything.
- **Port and service scan** with Nmap (`-sC -sV`): open ports, service names, software versions, and a first guess at the operating system.
- **Web discovery** with Gobuster when a web server is present: hidden directories such as `/admin/` or `/install/` that widen the attack surface.
- **SMB / service enumeration** with Enum4Linux for Windows and Samba hosts: users, shares and password policy.

The versions found here are what drive the next phase: an outdated service with a known CVE is the usual way in.

### 2. Exploitation
Turn a known weakness into a foothold.
- Research the identified software and version against public databases (Exploit-DB, CVE listings).
- Use or adapt a public proof-of-concept to obtain **code execution**, then a **reverse shell** for an interactive session.
- Each successful step is captured as screenshot evidence in the report.

### 3. Privilege escalation
Go from a limited user to full administrative control (root, SYSTEM, or Domain Admin).
- Local enumeration: SUID binaries, Linux capabilities, `sudo` rights, world-readable configuration files, command history, stored credentials.
- Abuse the first safe, reliable vector found, cross-checked against references such as **GTFOBins**.

### 4. Reporting
For each target, document the findings with:
- a **mitigation** section with concrete, prioritized fixes, and
- a **vulnerability classification**: CVE, CWE and the matching OWASP Top 10 category, so a defender can track and prioritize the work.

## Tools used

| Area | Tools |
|---|---|
| Scanning & enumeration | Nmap, Gobuster, Enum4Linux |
| Exploitation | Exploit-DB proof-of-concepts, custom reverse shells |
| Active Directory | Impacket (`GetNPUsers`, `secretsdump`), Evil-WinRM |
| Credential cracking | Hashcat, `rockyou.txt` wordlist |
| Reference | GTFOBins, CVE databases, OWASP Top 10, CIS Benchmarks |

## Reporting standards used

- **CVE** — to name the exact known vulnerability
- **CWE** — to classify the underlying weakness type
- **OWASP Top 10 (2021)** — to place each finding in a widely understood risk category
