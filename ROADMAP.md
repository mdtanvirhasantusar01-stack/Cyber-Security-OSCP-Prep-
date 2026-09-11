# OSCP+ 12-Week Study Roadmap & Schedules

A structured, 12-week preparation timeline with daily study session templates engineered for the **Offensive Security Certified Professional+ (OSCP+)** exam.

---

## 📅 The 12-Week Milestone Schedule

### Week 1 — Networking Foundations
- **Focus**: TCP/IP model, subnetting, packet structures, 3-way handshake, DNS, common TCP/UDP ports, open/closed/filtered port analysis.
- **Practical Exercises**: Observe local Wireshark captures; analyze handshake flags; inspect routing tables and ARP cache.
- **Milestone Lab**: Basic network discovery and protocol analysis labs.
- **Deliverable**: Complete protocol reasoning matrix in [`01-networking/01-networking-fundamentals.md`](01-networking/01-networking-fundamentals.md).

### Week 2 — Linux Operating System & Permissions
- **Focus**: Filesystem hierarchy, ownership, octal mode bits, SUID/SGID binaries, capabilities, cron jobs, systemd service units, PATH search order, environment variables.
- **Practical Exercises**: Build test users and groups on a Linux VM; set custom SUID binaries; create user-writable scheduled tasks.
- **Milestone Lab**: Beginner Linux machines on Proving Grounds or Hack The Box Starting Point.
- **Deliverable**: Master the 7-tier Linux PrivEsc classification in [`02-linux/06-linux-privesc.md`](02-linux/06-linux-privesc.md).

### Week 3 — Windows Internals & Access Control
- **Focus**: Primary and impersonation tokens, integrity levels (Low, Medium, High, System), UAC bypass concepts, NTFS DACLs, Windows Services, Scheduled Tasks, Registry hives, PowerShell fundamentals, WinRM.
- **Practical Exercises**: Inspect access control lists with `icacls`; enumerate services and startup registry keys using PowerShell.
- **Milestone Lab**: Beginner Windows machines with service/task misconfigurations.
- **Deliverable**: Master the 10 Windows PrivEsc candidate classes in [`03-windows/06-windows-privesc.md`](03-windows/06-windows-privesc.md).

### Week 4 — Reconnaissance & Enumeration Discipline
- **Focus**: Port scanning methodology, Nmap optimization, banner grabbing, service fingerprinting, SMB null/guest sessions, SNMP enumeration (UDP 161), SMTP user verification.
- **Practical Exercises**: Scan target environments from multiple angles (TCP SYN, TCP Connect, UDP, version detection); map entire attack surfaces.
- **Milestone Lab**: Enumeration-heavy targets requiring multiple correlated services.
- **Deliverable**: Complete per-service question checklists in [`04-enumeration/01-enumeration-methodology.md`](04-enumeration/01-enumeration-methodology.md).

### Week 5 — Web Application Foundations
- **Focus**: HTTP request/response structure, headers, cookies, session tokens, URL parameters, virtual host discovery, OWASP WSTG black-box methodology, Burp Suite Free proxying.
- **Practical Exercises**: Intercept and modify requests in Burp Suite; discover hidden directories with `ffuf`/`gobuster`; review page sources and client JavaScript.
- **Milestone Lab**: PortSwigger Web Security Academy authentication and information disclosure labs.
- **Deliverable**: Document web assessment workflows in [`05-web-pentesting/01-http.md`](05-web-pentesting/01-http.md).

### Week 6 — Web Vulnerability Exploitation
- **Focus**: SQL Injection (error-based, union-based, blind), OS Command Injection, Path Traversal, LFI/RFI, Unrestricted File Uploads, IDOR, SSRF, SSTI.
- **Practical Exercises**: Manually test input boundaries with controlled benign payloads; bypass file upload extensions and content-type filters; craft reverse shells.
- **Milestone Lab**: Web-focused machines leading to initial foothold.
- **Deliverable**: Complete the vulnerability reasoning table in [`05-web-pentesting/05-sql-injection.md`](05-web-pentesting/05-sql-injection.md) through [`05-web-pentesting/08-file-upload.md`](05-web-pentesting/08-file-upload.md).

### Week 7 — Initial Access, Shell Handling & Troubleshooting
- **Focus**: Initial-access ranking framework, public exploit review and modification, reverse vs. bind shells, staged vs. stageless payloads, TTY upgrade/stabilization, file transfer methods.
- **Practical Exercises**: Read and customize raw exploit scripts; establish Netcat listeners; stabilize shells using Python PTY and `stty`; troubleshoot dropped connections.
- **Milestone Lab**: Multi-step standalone machines requiring custom exploit tuning.
- **Deliverable**: Master the 10-step troubleshooting tree and Stuck Protocol in [`06-exploitation/05-exploitation-troubleshooting.md`](06-exploitation/05-exploitation-troubleshooting.md).

### Week 8 — Privilege Escalation Playbooks
- **Focus**: Systematic Linux and Windows privilege escalation. Manual verification vs. automated scripts (LinPEAS/WinPEAS). Proof of concept execution.
- **Practical Exercises**: Elevate low-privilege shells to root / SYSTEM; capture `local.txt` and `proof.txt` with proper screenshots.
- **Milestone Lab**: Intermediate standalone machines emphasizing privilege escalation.
- **Deliverable**: Complete playbooks in [`07-privesc/02-linux-privesc.md`](07-privesc/02-linux-privesc.md) and [`07-privesc/03-windows-privesc.md`](07-privesc/03-windows-privesc.md).

### Week 9 — Host Credentials & Active Directory Foundations
- **Focus**: Credential discovery in configs, history, and memory; password spraying vs. brute-force; hash extraction; Active Directory architecture (domains, DCs, forests, OUs, SPNs, GPOs).
- **Practical Exercises**: Extract local credentials; query Active Directory using LDAP and NetExec from an initial domain user context.
- **Milestone Lab**: Introductory Active Directory environments.
- **Deliverable**: Document AD object relationships in [`09-active-directory/01-ad-fundamentals.md`](09-active-directory/01-ad-fundamentals.md).

### Week 10 — Active Directory Attacks & Lateral Movement
- **Focus**: Kerberos authentication mechanics (AS-REQ/TGT/TGS-REQ/Service Ticket), Kerberoasting, AS-REP Roasting, Pass-the-Ticket, delegation abuse, BloodHound graph analysis, WinRM/Evil-WinRM, SMB lateral movement.
- **Practical Exercises**: Collect domain data with SharpHound; identify attack paths in BloodHound; perform Kerberoasting and crack service account hashes offline.
- **Milestone Lab**: Multi-machine Active Directory challenge labs.
- **Deliverable**: Master the AD attack graph in [`09-active-directory/04-kerberos.md`](09-active-directory/04-kerberos.md) and [`09-active-directory/07-bloodhound.md`](09-active-directory/07-bloodhound.md).

### Week 11 — Network Pivoting & Professional Reporting
- **Focus**: Network segmentation, routing through compromised hosts ("What can Host A see that I could not?"), SOCKS proxies, local/remote port forwarding, Chisel, Ligolo-ng; technical report writing (33% exam weight).
- **Practical Exercises**: Pivot across segmented networks to access internal web servers and DCs; write an 11-part technical finding with reproducible evidence.
- **Milestone Lab**: Internal multi-subnet lab environments and practice report generation.
- **Deliverable**: Master pivoting mechanics in [`10-pivoting/01-pivoting-fundamentals.md`](10-pivoting/01-pivoting-fundamentals.md) and reporting standards in [`12-reporting/01-pentest-reporting.md`](12-reporting/01-pentest-reporting.md).

### Week 12 — Full Exam Simulations & Capstone
- **Focus**: 24-hour mock exam simulation (3 standalone machines + 1 full AD set), time management, taking scheduled breaks, documenting evidence in real time, drafting final PDF report.
- **Practical Exercises**: Complete full challenge set under exam constraints (no prohibited tools, 70-point threshold target); compile complete report in an unencrypted `.7z` archive.
- **Milestone Lab**: OffSec PEN-200 Capstone or Challenge Labs (e.g., OSCP-style challenge networks).
- **Deliverable**: Fully validated exam strategy and verified cheatsheets.

---

## ⏰ Daily Study Session Routines

### Routine A: 2 to 3 Hour Session (Weekday Cadence)
- **20 Minutes**: Review notes from previous session, audit logs, and unresolved errors.
- **50 Minutes**: Deep dive into one technical concept (theory, architecture, RFC, mechanics).
- **60 Minutes**: Hands-on lab execution on a target machine or controlled exercise.
- **20 Minutes**: Document evidence, technical findings, and update attack-graph notes.
- **10 Minutes**: Formulate one self-test knowledge check question for the daily log.

### Routine B: 4 to 6 Hour Session (Weekend / Intensive Cadence)
- **30 Minutes**: Retrospective on previous machine walkthroughs and failed hypotheses.
- **90 Minutes**: In-depth theory, manual command execution, and code review.
- **120–180 Minutes**: Full target machine exploitation or Active Directory attack path challenge.
- **30 Minutes**: Re-enumeration under new privileges and post-exploitation mapping.
- **30–60 Minutes**: Draft formal finding write-up with reproducible steps and screenshots.
- **15 Minutes**: Plan objectives for the following study session.
