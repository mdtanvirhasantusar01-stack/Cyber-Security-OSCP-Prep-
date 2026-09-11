# Research Audit & Verification Log

## Source
`research-inbox/CS.txt`
- **File Path**: `E:\note\cyber security\research-inbox\CS.txt`
- **Byte Size**: 64,052 bytes
- **Line Count**: 1,668 lines
- **Status**: Raw research source preserved intact and unmodified.

---

## Topics Found
The raw research contained in `CS.txt` provides extensive methodology, exam policy guidelines, architectural models, and diagnostic frameworks:

1. **OSCP+ Examination Policies & Structure**:
   - 2026 rubric: 3 standalone machines (60 points: 10 initial + 10 privesc each) + 1 Active Directory set (40 points: 2 clients + 1 DC). Passing mark: 70/100.
   - 23h 45m practical exam + 24h technical report window.
   - OffSec domain weightings: Documenting Findings (33%), Active Directory (26%), Escalating Privileges (18%), Identifying Vulnerabilities (12%), Exploiting Systems (11%).
   - Explicit restrictions: No AI chatbots/LLMs, no commercial tools, no automated exploitation (SQLmap), no network spoofing (ARP/DNS/NBNS/IP).
   - Metasploit usage limited to one single target with no pivoting.
2. **Core Penetration Testing Methodology**:
   - The cyclical loop: Observe → Enumerate → Hypothesize → Validate → Exploit → Escalate → Pivot → Re-enumerate → Document → Repeat.
   - The Seven-Question Model for technical findings.
   - Finding vs. Attack Path distinction.
   - Cyclical re-enumeration after obtaining new privileges.
   - Redefining "Try Harder" as structured hypothesis testing.
3. **Networking Foundations**:
   - Protocol reasoning matrix: DNS (53), DHCP (67/68), HTTP/HTTPS (80/443), FTP (20/21), SSH (22), SMTP (25/465/587), SMB (139/445), LDAP (389/636), Kerberos (88), SNMP (161 UDP), WinRM (5985/5986).
   - TCP vs. UDP mechanics; open, closed, and filtered port interpretation.
   - Multi-port scenario reasoning (Ports 22+80; Ports 80+139+445; UDP 161; custom services).
4. **Linux for Pentesters**:
   - Permissions (rwx, ownership, mode bits), SUID/SGID, Capabilities, Cron, Systemd, PATH order, process environment, SSH keys, logs, mounts.
   - 7-tier Linux PrivEsc classification and validation decision tree.
5. **Windows for Pentesters**:
   - Access tokens, integrity levels, UAC, NTFS ACLs, Services, Scheduled Tasks, Registry, PowerShell, IIS.
   - 10 Windows PrivEsc candidate classes (weak service bin perms, weak service config, unquoted service paths, writable tasks, registry run keys, DLL search-order hijacking, PATH weaknesses, AlwaysInstallElevated, credential exposure, excessive privileges).
6. **Web Application Penetration Testing**:
   - OWASP Web Security Testing Guide (WSTG) black-box methodology.
   - Web assessment sequence & trust boundary analysis.
   - Vulnerability matrix: SQLi, OS Command Injection, Path Traversal, LFI/RFI, File Uploads, IDOR, SSRF, SSTI, Auth flaws, Misconfigurations.
7. **Initial Access & Exploitation**:
   - Initial-access ranking framework (evidence quality, reliability, required privs, reversibility, impact).
   - 10-step exploitation troubleshooting tree and Stuck Protocol.
   - Exploit code inspection checklist; reverse vs. bind shells; staged vs. stageless payloads; TTY stabilization.
8. **Credentials, Hashes & Secrets**:
   - Credential location evidence map (configs, history, env vars, backups, SSH keys, web source, scripts, registry, logs, shares).
   - Attack classification: brute force, password spraying, credential stuffing, offline cracking.
9. **Active Directory & Kerberos**:
   - AD components: domains, DCs, forests, trees, OUs, security principals, SPNs, ACLs/DACLs, GPOs.
   - AD attack graph & lateral movement across domain clients to DC.
   - Kerberos flow: AS-REQ → AS-REP (TGT) → TGS-REQ → TGS-REP (Service Ticket) → AP-REQ.
   - Kerberos attacks: Kerberoasting, AS-REP Roasting, Pass-the-Ticket, Delegation abuse, Credential reuse.
   - BloodHound relationship mapping.
10. **Pivoting & Lateral Movement**:
    - SOCKS proxies, local port forwarding (`-L`), remote port forwarding (`-R`), encrypted tunneling (Chisel, Ligolo-ng, SSH).
    - Mental model: "What can Host A see that I could not?"
11. **Post-Exploitation**:
    - 9-step objective-driven workflow (identity confirmation, host role, internal routing, credential hunting, escalation, lateral movement, evidence gathering, cleanup).
12. **Reporting & Quality Standards**:
    - 11-part technical finding format, full fictional finding report (writable scheduled task), proof screenshot standards (`local.txt`/`proof.txt`, IP, interactive shell with `cat`/`type`).
13. **Practical Scenarios & Self-Assessment**:
    - 30 comprehensive attack scenarios.
    - 50 interview/exam questions + 60 diagnostic questions (Networking, Linux, Windows).
14. **Study Roadmap & Schedules**:
    - 12-week structured progression and daily study routines (2-3 hrs vs 4-6 hrs).

---

## Topics Missing
The raw research in `CS.txt` focuses heavily on architecture, theory, and methodology, but lacks specific technical implementations and command syntax essential for hands-on OSCP+ execution:

1. **Specific Command-Line Syntax and Flags**:
   - Nmap timing, optimization, and NSE categories (`-sC -sV -p- --min-rate`).
   - Chisel client/server reverse port forwarding command lines.
   - Ligolo-ng TUN interface and routing commands (`proxy -autocert`, `agent -connect`, `ip route add`).
   - Credential extraction syntax with NetExec, Impacket (`secretsdump.py`), Mimikatz, and PyPyKatz.
   - Offline hash cracking mode numbers for `hashcat` (`-m 1000` NTLM, `-m 13100` Kerberoast, `-m 18200` AS-REP Roast).
2. **Advanced Active Directory Attack Vectors**:
   - Resource-Based Constrained Delegation (RBCD) detailed mechanics (`msDS-AllowedToActOnBehalfOfOtherIdentity`).
   - Active Directory Certificate Services (AD CS / ESC1–ESC8) abuse via Certipy.
   - Shadow Credentials (Whisker / PyWhisker).
   - LAPS (Local Administrator Password Solution) enumeration.
3. **Operating System Privilege Escalation Edge Cases**:
   - Windows Token Abuse specifics (Potato family exploits: GodPotato, SweetPotato, PrintSpoofer for `SeImpersonatePrivilege`).
   - Windows backup privilege abuse (`SeBackupPrivilege` / `SeRestorePrivilege` for registry hive extraction).
   - Linux shared library hijacking (`LD_PRELOAD`, `LD_LIBRARY_PATH` under `sudo env_keep`).
   - Linux NFS `no_root_squash` misconfigurations.
   - Docker container breakout techniques.
4. **Specialized Web Attacks**:
   - XML External Entity (XXE) injection payloads and out-of-band extraction.
   - Server-Side Template Injection (SSTI) polyglots and engine fingerprinting.
   - Insecure Deserialization fundamentals (Python pickle, PHP serialization, Java ysoserial).

> *Action*: In all corresponding chapters where these topics reside, explicit markers have been added:
> `> ⚠️ This topic requires additional research beyond raw source CS.txt.`
> accompanied by recommended authoritative sources (OffSec PEN-200, PortSwigger, NIST, MITRE, Microsoft Docs).

---

## Potentially Outdated Information
1. **OSCP+ Exam Scoring & Bonus Points**:
   - `CS.txt` notes a 70/100 passing threshold but omits mention of the 10 bonus points obtainable via PEN-200 topic exercises and Challenge Labs.
   - `> ⚠️ Needs verification`: Confirm current OffSec policy on 10 lab bonus points and active passing score combinations.
2. **AD Set Point Distribution**:
   - `CS.txt` states the AD set awards 10, 10, and 20 points across three machines. Historically, OffSec scored the AD set on an all-or-nothing 40-point basis.
   - `> ⚠️ Needs verification`: Check current OffSec exam documentation to verify whether partial credit is awarded for individual client compromise in the AD network set.
3. **Metasploit Restrictions**:
   - `CS.txt` accurately notes Metasploit is limited to one target and barred from pivoting. However, testers must take care that multi-handlers for staging non-Metasploit payloads do not conflict with proctor guidelines.

---

## Duplicate Concepts
1. **Enumeration Loop & Methodology**: Repeated in Sections 1, 2, 13, and 21. Consolidated into `04-enumeration/01-enumeration-methodology.md` and `00-foundations/04-security-principles.md`.
2. **Privilege Escalation Checklists**: Mentioned across Sections 4/5, 18, 19, and 20. Consolidated into `02-linux/06-linux-privesc.md`, `03-windows/06-windows-privesc.md`, and respective cheat sheets.
3. **Reporting & Proof Capture**: Outlined in Sections 1, 15, and 18. Consolidated into `12-reporting/01-pentest-reporting.md` and `12-reporting/02-findings.md`.
4. **Scenario Prompts & Diagnostic Questions**: The 30 scenario prompts from Section 17 are organized into dedicated challenge files in `14-scenarios/`.

---

## Recommended Learning Order
The knowledge base strictly enforces a prerequisite-driven learning progression:

```text
00-foundations (Security principles, methodology, risk, exam structure)
      ↓
01-networking (TCP/IP, common ports, DNS, SMB, LDAP, Kerberos protocols)
      ↓
02-linux & 03-windows (Operating system internals, security models, local permissions)
      ↓
04-enumeration (Network discovery, service fingerprinting, Nmap, methodology)
      ↓
05-web-pentesting (HTTP, Burp Suite, injection flaws, file inclusions, uploads)
      ↓
06-exploitation (Initial access, shell handling, troubleshooting)
      ↓
07-privesc (Linux and Windows local privilege escalation playbooks)
      ↓
08-credentials (Discovery, password attacks, hash cracking, secrets)
      ↓
09-active-directory (Enterprise domain architecture, Kerberos attacks, ACL abuse)
      ↓
10-pivoting (Network segmentation, SOCKS proxies, port forwarding, tunneling)
      ↓
11-post-exploitation (Situational awareness, persistence rules, evidence capture)
      ↓
12-reporting (Technical finding format, evidence screenshots, professional delivery)
      ↓
13-labs (Platform strategy: TryHackMe, HackTheBox, Proving Grounds, PortSwigger)
      ↓
14-scenarios (30 practical attack scenarios & challenge cards)
      ↓
15-cheatsheets (Quick-reference command sheets for rapid lab lookups)
```
