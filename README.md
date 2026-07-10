# Week 6 — TryHackMe Kenobi: Team-Based CTF Walkthrough

**Bincom Dev Centre Cybersecurity Internship — Week 6 Assignment**

## Overview
This assignment required a team-based Capture the Flag exercise on TryHackMe/HackTheBox, capturing at least three flags through reconnaissance, exploitation, and privilege escalation. The **Kenobi** room on TryHackMe was used as the target lab.

- **Target:** 10.128.141.153 (TryHackMe Kenobi)
- **Attacker:** THM AttackBox (10.128.164.20)
- **Flags captured:** 3/3

## Attack Chain Summary

1. **Reconnaissance** — Full TCP port scan (`nmap -p- -sS`) revealed FTP, SSH, HTTP, rpcbind, SMB (139/445), and NFS (2049) all open.
2. **Samba enumeration** — NSE scripts and `smbclient` identified an unauthenticated `anonymous` share containing `log.txt` (Flag 1).
3. **NFS discovery** — The `/var` directory was found exported and mountable without restriction.
4. **ProFTPD exploitation** — Banner grab confirmed ProFTPD 1.3.5, vulnerable to the `mod_copy` unauthenticated file-copy bug (CVE-2015-3306). Used raw `SITE CPFR` / `SITE CPTO` FTP commands to copy `kenobi`'s SSH private key into the NFS-exported `/var/tmp`.
5. **Foothold** — Retrieved the key via the mounted NFS share and used it to SSH in as `kenobi` — no password needed.
6. **User flag** — Captured `user.txt` (Flag 2).
7. **Privilege escalation** — Found a non-standard SUID binary, `/usr/bin/menu`, which calls `curl` without an absolute path. Hijacked `$PATH` with a malicious `curl` script pointing to `/bin/sh`, dropping a root shell.
8. **Root flag** — Captured `root.txt` (Flag 3).

## Tools Used
`nmap` · `smbclient` · `netcat` · `searchsploit` · `mount.nfs` · `ssh` · Bash (PATH manipulation)

## MITRE ATT&CK Mapping
| Technique | ID |
|---|---|
| Network Service Discovery | T1046 |
| Network Share Discovery | T1135 |
| Data from Network Shared Drive | T1039 |
| Exploitation of Remote Services (mod_copy, CVE-2015-3306) | T1210 |
| Unsecured Credentials: Private Keys | T1552.004 |
| Valid Accounts | T1078 |
| Hijack Execution Flow: PATH Interception | T1574.007 |
| Abuse Elevation Control Mechanism: SUID/SGID | T1548.001 |

## Key Takeaways / Remediation
- Disable anonymous SMB access; require authentication on all shares.
- Don't export sensitive system directories (`/var`, home directories) over NFS without host restrictions.
- Patch ProFTPD past 1.3.5 or disable `mod_copy` if unused.
- Restrict `.ssh` directory permissions (700/600) and never place private keys in shared/exported paths.
- Avoid SUID binaries that shell out to commands without absolute paths — this is a direct PATH-hijack vector.

## Full Report
See [`Week6_Kenobi_CTF_Report_Raymond_Favour_Joshua.docx`](./Week6_Kenobi_CTF_Report_Raymond_Favour_Joshua.docx) for the full step-by-step walkthrough with command output and screenshots.

---
*Part of a 30-Day / weekly Cybersecurity Lab Series — Bincom Dev Centre Internship.*
