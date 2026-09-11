# OSCP+ Cybersecurity Study Knowledge Base

A structured, systematic study knowledge base and personal wiki engineered for the **Offensive Security Certified Professional+ (OSCP+)** certification and advanced hands-on penetration testing.

---

## 🗺️ Complete Learning Progression Map

```text
FOUNDATIONS (00)
    │   • Exam rubric, scoring, restrictions, permitted tools
    │   • The cyclical loop: Observe → Enumerate → Hypothesize → Validate
    │   • The Seven-Question Model & Finding vs. Attack Path
    ↓
NETWORKING (01)
    │   • TCP/IP, 3-way handshake, TCP vs. UDP, port states
    │   • Core protocols: DNS, HTTP/S, SMB, LDAP, Kerberos, SNMP
    │   • Multi-port reasoning scenarios
    ↓
OPERATING SYSTEMS (02 Linux + 03 Windows)
    │   • Linux: Filesystems, permissions, SUID, capabilities, cron, systemd
    │   • Windows: Tokens, integrity levels, UAC, ACLs, services, registry
    ↓
ENUMERATION (04)
    │   • Service discovery, Nmap scripting (NSE), service fingerprinting
    │   • Re-enumeration after access (cyclical discipline)
    ↓
WEB PENTESTING (05)
    │   • OWASP WSTG methodology & Burp Suite Free workflows
    │   • Injection (SQLi, Command), Traversal/Inclusion, Uploads, SSRF, SSTI
    ↓
EXPLOITATION (06)
    │   • Initial access ranking, exploit code audit, payload delivery
    │   • Reverse vs. bind shells, staged vs. stageless, TTY stabilization
    │   • 10-step exploitation troubleshooting tree & Stuck Protocol
    ↓
PRIVILEGE ESCALATION (07)
    │   • Linux: SUID, sudo, cron, capabilities, writable resources
    │   • Windows: Unquoted paths, weak service perms, DLL hijacking, AlwaysInstallElevated
    ↓
CREDENTIALS (08)
    │   • Credential evidence maps across files, processes, and memory
    │   • Password spraying vs. brute-force, hash cracking, secrets harvesting
    ↓
ACTIVE DIRECTORY (09)
    │   • Domain architecture, DCs, OUs, SPNs, ACLs/DACLs, GPOs
    │   • Kerberoasting, AS-REP Roasting, Pass-the-Ticket, Delegation abuse
    │   • BloodHound graph analysis & lateral movement
    ↓
PIVOTING & TUNNELING (10)
    │   • Dual-homed host vantage points ("What can Host A see?")
    │   • SOCKS proxies, local/remote port forwarding, Chisel, Ligolo-ng
    ↓
POST-EXPLOITATION (11)
    │   • 9-step objective-driven workflow, situational awareness
    │   • Evidence capture, authorized data discovery, clean reversion
    ↓
REPORTING (12)
    │   • Documenting findings as a primary skill (33% exam weight)
    │   • 11-part finding structure, root cause analysis, proof screenshots
    ↓
HANDS-ON LABS (13) & SCENARIOS (14)
    │   • Lab strategies: Proving Grounds, Hack The Box, TryHackMe, PortSwigger
    │   • 30 practical attack scenarios & challenge cards
    ↓
CHEATSHEETS (15)
        • Rapid-fire command references for Nmap, Linux, Windows, Web, PrivEsc, AD, Pivoting
```

---

## 📚 Module Navigation Directory

### [00 - Security Foundations](00-foundations/)
- [01 - Information Security Fundamentals](00-foundations/01-information-security.md)
- [02 - Cybersecurity Overview & OSCP+ Exam Policies](00-foundations/02-cybersecurity.md)
- [03 - The CIA Triad](00-foundations/03-cia-triad.md)
- [04 - Core Security Principles & Methodology](00-foundations/04-security-principles.md)
- [05 - Risk Management & Lab Safety](00-foundations/05-risk-management.md)

### [01 - Networking](01-networking/)
- [01 - Networking Fundamentals](01-networking/01-networking-fundamentals.md)
- [02 - TCP/IP Protocol Suite](01-networking/02-tcp-ip.md)
- [03 - Common TCP & UDP Ports](01-networking/03-tcp-udp-ports.md)
- [04 - Domain Name System (DNS)](01-networking/04-dns.md)
- [05 - HTTP & HTTPS Protocols](01-networking/05-http-https.md)
- [06 - Server Message Block (SMB)](01-networking/06-smb.md)
- [07 - Lightweight Directory Access Protocol (LDAP)](01-networking/07-ldap.md)
- [08 - Kerberos Authentication Protocol](01-networking/08-kerberos.md)
- [09 - Network Enumeration Fundamentals](01-networking/09-network-enumeration.md)

### [02 - Linux](02-linux/)
- [01 - Linux Operating System Fundamentals](02-linux/01-linux-fundamentals.md)
- [02 - Linux Filesystem & Permissions](02-linux/02-files-permissions.md)
- [03 - Linux Users, Groups & Authentication](02-linux/03-users-groups.md)
- [04 - Linux Processes, Systemd & Services](02-linux/04-processes-services.md)
- [05 - Linux Host Enumeration](02-linux/05-linux-enumeration.md)
- [06 - Linux Privilege Escalation Techniques](02-linux/06-linux-privesc.md)

### [03 - Windows](03-windows/)
- [01 - Windows Operating System Fundamentals](03-windows/01-windows-fundamentals.md)
- [02 - Windows Users, Groups & Tokens](03-windows/02-users-groups.md)
- [03 - Windows Services & Registry](03-windows/03-services.md)
- [04 - PowerShell for Pentesters](03-windows/04-powershell.md)
- [05 - Windows Host Enumeration](03-windows/05-windows-enumeration.md)
- [06 - Windows Privilege Escalation Techniques](03-windows/06-windows-privesc.md)

### [04 - Enumeration](04-enumeration/)
- [01 - Reconnaissance & Enumeration Methodology](04-enumeration/01-enumeration-methodology.md)
- [02 - Nmap Network Scanning](04-enumeration/02-nmap.md)
- [03 - Web Application Enumeration](04-enumeration/03-web-enumeration.md)
- [04 - SMB Service Enumeration](04-enumeration/04-smb-enumeration.md)
- [05 - Linux Host Enumeration Methodology](04-enumeration/05-linux-enumeration.md)
- [06 - Windows Host Enumeration Methodology](04-enumeration/06-windows-enumeration.md)

### [05 - Web Pentesting](05-web-pentesting/)
- [01 - HTTP Protocol Deep Dive](05-web-pentesting/01-http.md)
- [02 - Burp Suite Interception & Analysis](05-web-pentesting/02-burp-suite.md)
- [03 - Web Directory & Content Enumeration](05-web-pentesting/03-directory-enumeration.md)
- [04 - Web Authentication & Session Management](05-web-pentesting/04-authentication.md)
- [05 - SQL Injection (SQLi)](05-web-pentesting/05-sql-injection.md)
- [06 - OS Command Injection](05-web-pentesting/06-command-injection.md)
- [07 - File Inclusion (LFI & RFI)](05-web-pentesting/07-file-inclusion.md)
- [08 - File Upload Vulnerabilities](05-web-pentesting/08-file-upload.md)
- [09 - Other Common Web Vulnerabilities](05-web-pentesting/09-other-web-vulnerabilities.md)

### [06 - Exploitation](06-exploitation/)
- [01 - Vulnerability Analysis & Triage](06-exploitation/01-vulnerability-analysis.md)
- [02 - Exploitation Fundamentals](06-exploitation/02-exploitation-fundamentals.md)
- [03 - Reverse Shells & Bind Shells](06-exploitation/03-reverse-shells.md)
- [04 - Payload Crafting & Delivery](06-exploitation/04-payloads.md)
- [05 - Exploit Troubleshooting & The Stuck Protocol](06-exploitation/05-exploitation-troubleshooting.md)

### [07 - Privilege Escalation](07-privesc/)
- [01 - Privilege Escalation Methodology](07-privesc/01-privesc-methodology.md)
- [02 - Linux Privilege Escalation Playbook](07-privesc/02-linux-privesc.md)
- [03 - Windows Privilege Escalation Playbook](07-privesc/03-windows-privesc.md)

### [08 - Credentials](08-credentials/)
- [01 - Host Credential Discovery & Harvesting](08-credentials/01-credential-discovery.md)
- [02 - Password Attacks & Spraying](08-credentials/02-password-attacks.md)
- [03 - Hash Formats, Identification & Cracking](08-credentials/03-hashes.md)
- [04 - Secrets, Tokens & API Key Extraction](08-credentials/04-secrets.md)

### [09 - Active Directory](09-active-directory/)
- [01 - Active Directory Architecture & Fundamentals](09-active-directory/01-ad-fundamentals.md)
- [02 - Active Directory Enumeration](09-active-directory/02-ad-enumeration.md)
- [03 - LDAP in Active Directory](09-active-directory/03-ldap.md)
- [04 - Kerberos Protocol & Attacks](09-active-directory/04-kerberos.md)
- [05 - Service Principal Names (SPNs) & Kerberoasting](09-active-directory/05-spns.md)
- [06 - Access Control Lists (ACLs) & Object Abuse](09-active-directory/06-acls.md)
- [07 - BloodHound Attack Path Mapping](09-active-directory/07-bloodhound.md)
- [08 - AD Lateral Movement Techniques](09-active-directory/08-lateral-movement.md)
- [09 - Domain Compromise & Persistence](09-active-directory/09-domain-compromise.md)

### [10 - Pivoting & Tunneling](10-pivoting/)
- [01 - Pivoting Fundamentals & Concepts](10-pivoting/01-pivoting-fundamentals.md)
- [02 - Port Forwarding (Local & Remote)](10-pivoting/02-port-forwarding.md)
- [03 - SOCKS Proxies & Proxychains](10-pivoting/03-socks-proxy.md)
- [04 - Encrypted Tunneling (Chisel, Ligolo-ng, SSH)](10-pivoting/04-tunneling.md)

### [11 - Post-Exploitation](11-post-exploitation/)
- [01 - Post-Exploitation Fundamentals & Objectives](11-post-exploitation/01-post-exploitation.md)
- [02 - Situational Awareness & Host Discovery](11-post-exploitation/02-situational-awareness.md)
- [03 - Lateral Movement & Pivoting Integration](11-post-exploitation/03-lateral-movement.md)

### [12 - Reporting](12-reporting/)
- [01 - Penetration Testing Reporting Methodology](12-reporting/01-pentest-reporting.md)
- [02 - Documenting Findings & Technical Details](12-reporting/02-findings.md)
- [03 - Evidence Capture & Proof of Concept (PoC)](12-reporting/03-evidence.md)

### [13 - Hands-on Labs](13-labs/)
- [TryHackMe Platform Strategy](13-labs/tryhackme.md)
- [Hack The Box Platform Strategy](13-labs/hackthebox.md)
- [OffSec Proving Grounds Strategy](13-labs/proving-grounds.md)
- [PortSwigger Web Security Academy](13-labs/portswigger.md)

### [14 - Scenarios](14-scenarios/)
- [01 - Network & Service Scenarios (Scenarios 1–6)](14-scenarios/01-network-and-service-scenarios.md)
- [02 - Web & Initial Access Scenarios (Scenarios 7–12)](14-scenarios/02-web-and-initial-access-scenarios.md)
- [03 - Linux Privilege Escalation Scenarios (Scenarios 13–16)](14-scenarios/03-linux-privesc-scenarios.md)
- [04 - Windows Privilege Escalation Scenarios (Scenarios 17–20)](14-scenarios/04-windows-privesc-scenarios.md)
- [05 - Active Directory Scenarios (Scenarios 21–24)](14-scenarios/05-active-directory-scenarios.md)
- [06 - Pivoting & Troubleshooting Scenarios (Scenarios 25–30)](14-scenarios/06-pivoting-and-troubleshooting-scenarios.md)

### [15 - Quick Cheatsheets](15-cheatsheets/)
- [Nmap Cheat Sheet](15-cheatsheets/nmap.md)
- [Linux Commands & PrivEsc Cheat Sheet](15-cheatsheets/linux.md)
- [Windows & PowerShell Cheat Sheet](15-cheatsheets/windows.md)
- [Web Pentest Cheat Sheet](15-cheatsheets/web.md)
- [Privilege Escalation Quick Reference](15-cheatsheets/privesc.md)
- [Active Directory Attack Cheat Sheet](15-cheatsheets/active-directory.md)
- [Pivoting & Tunneling Quick Reference](15-cheatsheets/pivoting.md)

---

## 🛠️ Core Reference Documents
- [Structured 12-Week Study Roadmap](ROADMAP.md)
- [Study Progress & Competency Tracker](PROGRESS.md)
- [Cybersecurity & Pentesting Glossary](GLOSSARY.md)
- [Tool Decision Matrix & Resources](RESOURCES.md)
- [Research Audit & Source Provenance](RESEARCH-AUDIT.md)
- [Knowledge Base Quality Checklist](QUALITY-CHECK.md)
