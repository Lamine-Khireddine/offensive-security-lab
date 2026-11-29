# Penetration Testing Lab — Turku University of Applied Sciences

> Coursework from my Erasmus exchange · *Information Security Testing and Assessment* · Turku UAS (AMK), Finland · Spring 2026
> Authorized lab environment · Network & web exploitation · Active Directory · Linux & Windows privilege escalation

A full penetration test against a set of deliberately vulnerable **TryHackMe** lab machines, from first scan to full administrative compromise, written up as a professional-style report with findings, evidence and remediation advice.

> ⚠️ **Scope and ethics.** Every target was a deliberately vulnerable **TryHackMe** lab machine assigned for the course, reached over the TryHackMe VPN. Nothing outside those lab machines was tested. The goal of publishing this is to show method and reporting, not to enable attacks: the write-ups explain *what* was done and *why it matters*, not step-by-step offensive instructions.

📄 **Full report:** [`report/Pentest_Report.pdf`](report/Pentest_Report.pdf) (39 pages)

---

## 🎯 What the engagement covered

Each target was taken through the same four phases: **enumeration → exploitation → privilege escalation → remediation advice**, and each finding was classified with its **CVE / CWE** and the matching **OWASP Top 10** category.

| Target | System | Entry point | Privilege escalation |
|---|---|---|---|
| 1 | Linux (Ubuntu 12.04) | osCommerce e-commerce RCE (`CVE-2018-25114`) | Credentials in a config file → passwordless database root → cracked admin hash |
| 3 | Linux (Ubuntu 16.04) | Kibana arbitrary code execution (`CVE-2019-7609`) | Dangerous Linux **capability** on a binary |
| 4 | Windows | osCommerce RCE adapted to Windows (`CVE-2018-25114`) | Web service already running as `NT AUTHORITY\SYSTEM` |
| 5 | Linux (Ubuntu 18.04) | File-upload filter bypass → web shell | **SUID** binary abuse (GTFOBins) |
| 6 | Linux (Samba "NAS") | Anonymous Samba access | `sudo` shell-escape misconfiguration |
| 7 | Windows AD Domain Controller | AS-REP Roasting a Kerberos account | Exposed backup credentials → **DCSync** → Pass-the-Hash to Administrator |

*Numbering follows the report: seven targets were in scope, Target 2 was not exploited, so it isn't listed.*

➡️ Concise write-up of each machine: [`docs/findings.md`](docs/findings.md)
➡️ Method and tools: [`docs/methodology.md`](docs/methodology.md)

---

## 🧰 Techniques and tools

- **Enumeration:** Nmap, Gobuster, Enum4Linux, service/version fingerprinting
- **Web exploitation:** known-CVE research (Exploit-DB), RCE, file-upload bypass, reverse shells
- **Linux privilege escalation:** SUID binaries, Linux capabilities, `sudo` shell escapes, passwordless services, `.bash_history` review
- **Windows & Active Directory:** AS-REP Roasting, SMB share enumeration, DCSync, Pass-the-Hash (Impacket, Hashcat)
- **Credential attacks:** offline hash cracking (Hashcat, `rockyou.txt`), PHPass and NTLM hashes

---

## 📑 How the report is structured

For every target the report gives:
1. **Enumeration** — scans, discovered services and versions, and what they reveal
2. **Exploitation** — the vulnerability, the CVE, and how initial access was obtained (with screenshots as evidence)
3. **Privilege escalation** — the path from a limited shell to root / SYSTEM / Domain Admin
4. **Mitigation & recommendations** — concrete, prioritized fixes
5. **Vulnerability classification** — CVE, CWE and OWASP Top 10 mapping

It opens with an **executive summary** written for management: the overall risk and five company-wide recommendations (patch management, credential policy, least privilege, hardening audits, security awareness).

---

## 🧠 What I took away from it

- Running a **complete assessment** end to end, not just isolated exploits: recon, foothold, escalation, then how to fix it
- Writing for **two audiences** in one document: an executive summary for management and technical detail for the people who remediate
- Mapping findings to **recognised standards** (CVE, CWE, OWASP Top 10) so they can be tracked and prioritised
- Thinking about **defence**: every finding comes with a realistic mitigation, which is what a client actually pays for
- Hands-on across **Linux, Windows and Active Directory**, web and network layers

This connects directly to what I do outside class too (more TryHackMe and Hack The Box machines, and preparing for the OSCP): the lab is practice, the report is the professional skill.

---

*Coursework for Turku University of Applied Sciences. All targets were TryHackMe lab machines, tested within the platform's authorized lab environment.*
