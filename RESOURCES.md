# Security Resources & Tooling Directory

A curated directory of authoritative methodologies, penetration testing toolkits, and legally authorized practice lab environments.

---

## 🛠️ Tool Decision Matrix

Use a tool only when you can answer: *"I am using this because I need to answer ___."*

| Tool | Purpose | Primary Investigation Question | Expected Output Interpretation | Next Operational Action |
| :--- | :--- | :--- | :--- | :--- |
| **Nmap** | Host discovery & service enumeration | What ports and services are reachable? | Open/closed/filtered ports, banners, NSE script output | Investigate each discovered service deeply |
| **Netcat (`nc`)** | Banner grabbing & shell listeners | Can I connect manually or catch a reverse shell? | Raw protocol responses, interactive shell session | Stabilize shell or probe protocol syntax |
| **`curl`** | HTTP request/response inspection | How does the web application respond to input? | Headers, status codes, HTML body, redirects | Compare responses and map application routes |
| **ffuf / Gobuster** | Web content & vhost discovery | What hidden files, directories, or vhosts exist? | Discovered paths, HTTP status codes, word counts | Inspect identified endpoints in browser/Burp |
| **Burp Suite Free** | Request interception & manipulation | What changes when input parameters are altered? | Exact HTTP requests/responses, cookie parameters | Test authentication, injection, and authorization |
| **Nikto** | Web configuration scanning | Are common misconfigurations or defaults present? | Outdated modules, exposed admin files | Manually validate identified leads |
| **NetExec (`nxc`)** | Windows/AD interaction & validation | Which credentials work across which network services? | Authentication success (`Pwn3d!`), share permissions | Exploit valid credentials; move laterally |
| **Impacket** | Protocol-specific Windows exploitation | What actions can discovered credentials perform? | Hash dumps, RPC queries, remote command execution | Extract SAM/NTDS; escalate domain access |
| **BloodHound** | AD graph analysis & attack paths | Which relationships connect my user to High-Value targets? | Visualized ACL edges, group memberships, sessions | Manually validate promising attack edges |
| **PowerShell** | Windows host inspection & automation | What internal configuration does the host expose? | Running services, ACLs, registry keys, tokens | Identify local privilege escalation paths |
| **Evil-WinRM** | Interactive WinRM administration | Can this account administer the Windows system remotely? | Interactive PowerShell session on target | Enumerate local host and internal domain |
| **Chisel** | Encrypted TCP/UDP tunneling | Can I tunnel traffic through a compromised host? | Established reverse proxy or forwarded ports | Re-scan internal network through tunnel |
| **Ligolo-ng** | Layer 3 TUN interface tunneling | Can I route complete IP subnets through a compromised host? | TUN interface routes established | Run standard tools against internal IPs |
| **Metasploit** | Controlled exploitation framework | Is this permitted under exam rules and worth using? | Exploit execution and Meterpreter session | **Strict limit: 1 exam machine only; no pivoting** |

---

## 🧪 Authorized Practice Lab Platforms

1. **OffSec Proving Grounds (PG) Play & Practice**:
   - Primary training environment for OSCP+ preparation.
   - Recommended focus: Standalone machines and PEN-200 challenge networks.
   - [OffSec Labs](https://www.offsec.com/labs/)
2. **Hack The Box (HTB)**:
   - Dedicated Linux and Windows machines; Starting Point for fundamentals.
   - Recommended focus: Pro Labs (Dante, Zephyr) for Active Directory and pivoting.
   - [Hack The Box](https://www.hackthebox.com/)
3. **TryHackMe (THM)**:
   - Guided learning paths (Offensive Pentesting, Web Fundamentals).
   - Ideal for learning foundational protocols and structured methodology.
   - [TryHackMe](https://tryhackme.com/)
4. **PortSwigger Web Security Academy**:
   - The authoritative free lab platform for web application security.
   - Essential modules: SQL Injection, Command Injection, Directory Traversal, File Uploads, Authentication, SSRF, SSTI.
   - [PortSwigger Academy](https://portswigger.net/web-security)

---

## 📖 Authoritative Standards & References

- **NIST SP 800-115**: Technical Guide to Information Security Testing and Assessment.
- **OWASP Web Security Testing Guide (WSTG)**: The comprehensive methodology for web testing.
- **MITRE ATT&CK Matrix**: Enterprise tactics, techniques, and procedures (TTPs).
- **Microsoft Security Documentation**: Official Windows internals, Kerberos RFCs, and Active Directory architecture.
- **PayloadsAllTheThings**: Curated collection of pentest payloads and methodologies.
- **GTFOBins**: Curated list of Unix binaries that can be exploited to bypass local security restrictions.
- **LOLBAS Project**: Living Off The Land Binaries, Scripts, and Libraries for Windows.
