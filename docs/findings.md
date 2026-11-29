# Findings summary

[← Back to the README](../README.md)

A concise, technique-level write-up of each machine. The full detail, with evidence and remediation, is in [`report/Pentest_Report.pdf`](../report/Pentest_Report.pdf).

> These are authorized TryHackMe lab targets. Numbering matches the report (Target 2 was not exploited). The notes below describe the *attack path and the lesson*, not a step-by-step guide.

---

## Target 1 · Linux — outdated e-commerce platform

- **Foothold:** the web server ran **osCommerce 2.3** with its `/install/` directory still reachable after setup, which exposes a remote-code-execution flaw (`CVE-2018-25114`).
- **Escalation:** a configuration file held database credentials; the database `root` account had **no password**; the stored admin hash (PHPass) was cracked offline with Hashcat.
- **Also noted:** an old kernel vulnerable to Dirty COW (`CVE-2016-5195`) and OverlayFS (`CVE-2015-1328`).
- **Lesson:** remove installation artifacts after deployment, never leave a database account passwordless, and keep software patched.

## Target 3 · Linux — vulnerable Kibana

- **Foothold:** a **Kibana 6.5.4** instance affected by an arbitrary-code-execution vulnerability (`CVE-2019-7609`).
- **Escalation:** a binary had a dangerous **Linux capability** assigned, which allowed root-level actions without being root.
- **Lesson:** update analytics components, and audit capabilities assigned to binaries.

## Target 4 · Windows — e-commerce RCE running as SYSTEM

- **Foothold:** the same osCommerce RCE (`CVE-2018-25114`), with the public exploit adapted from Linux to the Windows target.
- **Escalation:** essentially none needed — the web application was already running as **`NT AUTHORITY\SYSTEM`**, the highest Windows privilege.
- **Also noted:** SMB shares readable by anonymous users.
- **Lesson:** run web services under a low-privilege account so that a web compromise is not an instant full-system compromise.

## Target 5 · Linux — file-upload bypass and SUID

- **Foothold:** an upload form filtered by a **blacklist** of extensions; uploading a PHP web shell with an alternative extension (`.php5`) bypassed it and gave a reverse shell.
- **Escalation:** a binary with the **SUID bit** set could be abused (per GTFOBins) to spawn a root shell.
- **Lesson:** validate uploads with a whitelist, and review SUID binaries.

## Target 6 · Linux — Samba and a sudo shell escape

- **Foothold:** a Samba file server (hostname **NAS**) permitted **anonymous** access to home directories.
- **Escalation:** a user could run `smbclient` as root via **passwordless `sudo`**; because `smbclient` supports shell escapes, this granted an unrestricted root shell.
- **Lesson:** disable anonymous Samba access, and never grant passwordless `sudo` to binaries that can escape to a shell.

## Target 7 · Windows — Active Directory Domain Controller

The most complete attack path, against a Domain Controller.

- **Foothold:** username enumeration, then **AS-REP Roasting** (Impacket `GetNPUsers`) of a service account that had Kerberos pre-authentication disabled; the returned hash was cracked offline.
- **Lateral movement:** those credentials gave access to an SMB **backup share** containing another account's credentials.
- **Domain takeover:** the backup account held **DCSync** (replication) rights, so Impacket `secretsdump` dumped every account's NTLM hash, including the Administrator's. A **Pass-the-Hash** then gave full Domain Admin access.
- **Lesson:** enable Kerberos pre-authentication, use strong service-account passwords, never store credentials in shares, and tightly restrict replication rights.
