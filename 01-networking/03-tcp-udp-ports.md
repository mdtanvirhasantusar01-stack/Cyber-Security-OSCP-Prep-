# Common TCP & UDP Ports

> **Difficulty:** Beginner  
> **Prerequisites:** [02 - TCP/IP Protocol Suite](02-tcp-ip.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (The foundational reference table for service discovery and reconnaissance)

---

## Learning Objectives
- [ ] Memorize the standard port numbers and underlying protocols critical to OSCP+.
- [ ] Understand the protocol reasoning matrix across common network services.
- [ ] Distinguish between standard service ports and high ephemeral ports.
- [ ] Interpret open, closed, and filtered states for both TCP and UDP.

---

## 1. What Is It?
Port numbers are 16-bit unsigned integers (0 to 65535) that identify specific processes or network services on an IP host. Ports 0–1023 are Well-Known Ports reserved for system services; 1024–49151 are Registered Ports; 49152–65535 are Dynamic/Ephemeral Ports.

## 2. Why Does It Matter?
Port scanning is the first phase of penetration testing. When an open port is identified, it immediately narrows down the candidate software, protocol syntax, and potential attack vectors.

## 3. How Does It Work?
### The OSCP+ Protocol Reasoning Matrix
| Port | Protocol | Layer 4 | Service Purpose | Pentesting Investigation Questions |
| :--- | :--- | :---: | :--- | :--- |
| **21** | FTP | TCP | File Transfer Protocol | Is anonymous login permitted? Are files writable? Do backups contain credentials? |
| **22** | SSH | TCP | Secure Shell Remote Admin | What software version? Are credentials reusable? Is public-key auth enforced? |
| **25** | SMTP | TCP | Simple Mail Transfer | Can users be enumerated via VRFY/EXPN/RCPT TO? Is open relay misconfigured? |
| **53** | DNS | TCP/UDP | Domain Name System | Are zone transfers (`AXFR`) allowed? What subdomains and internal hostnames exist? |
| **67/68** | DHCP | UDP | Dynamic Host Config | What internal subnet masks, gateways, and DNS servers are distributed? |
| **80** | HTTP | TCP | Hypertext Transfer (Web) | What web app, framework, and endpoints exist? Are default credentials present? |
| **88** | Kerberos | TCP/UDP | Active Directory Auth | Are SPNs present (Kerberoasting)? Are users vulnerable to AS-REP roasting? |
| **110** | POP3 | TCP | Post Office Protocol | Can mailboxes be accessed with discovered credentials? |
| **139** | NetBIOS | TCP | NetBIOS Session Service | Can workgroups, hostnames, and null sessions be enumerated? |
| **143** | IMAP | TCP | Internet Message Access | Can emails containing passwords or password-reset links be read? |
| **161** | SNMP | UDP | Simple Network Management | Can public/private community strings disclose running processes, users, and routing tables? |
| **389** | LDAP | TCP/UDP | Lightweight Directory Access | Can anonymous binding query Active Directory objects, users, groups, and computers? |
| **443** | HTTPS | TCP | Secure Web (TLS) | Does the SSL certificate disclose hostnames/vhosts? What web app vulnerabilities exist? |
| **445** | SMB | TCP | Server Message Block | Are shares readable anonymously? Is SMB signing disabled? Are passwords in files? |
| **636** | LDAPS | TCP | Secure LDAP over TLS | What domain objects exist? |
| **1433** | MSSQL | TCP | Microsoft SQL Server | Can default `sa` credentials be guessed? Is `xp_cmdshell` enabled? |
| **2049** | NFS | TCP/UDP | Network File System | Are shares exported with `no_root_squash`? Can files be read/written as root? |
| **3306** | MySQL | TCP | MySQL Database | Are credentials default (`root:root`)? Can SQL injection read local files (`LOAD_FILE`)? |
| **3389** | RDP | TCP | Remote Desktop Protocol | Are discovered domain credentials valid for graphical login? |
| **5985** | WinRM | TCP | Windows Remote Mgmt (HTTP) | Do credentials permit remote interactive administrative PowerShell execution? |
| **5986** | WinRM | TCP | Windows Remote Mgmt (HTTPS) | Secure remote administration. |
| **8080/8443** | HTTP-Alt | TCP | Secondary Web / Proxies | Development portals, Jenkins, Tomcat, administrative panels. |

## 4. Technical Deep Dive
### TCP vs. UDP Port Interpretation
- **TCP Port Scanning**: Deterministic. An open port returns SYN-ACK; a closed port returns RST-ACK.
- **UDP Port Scanning**: Inconclusive. UDP is connectionless. When a UDP packet is sent:
  - If the service responds with data, it is **OPEN**.
  - If an ICMP Type 3 Code 3 (Port Unreachable) packet returns, it is **CLOSED**.
  - If no response returns, it could be **OPEN or FILTERED** (packet dropped by firewall or application simply didn't reply).

## 5. Enumeration Perspective
During an Nmap scan, do not merely scan the top 1000 ports. High non-standard ports (e.g., 8000, 8080, 9000, 10000) often host administrative panels or internal microservices.

## 6. Attack Perspective
Services running on non-standard ports (e.g., SSH on port 2222 or HTTP on 8081) often suffer from relaxed security controls because administrators mistakenly rely on security through obscurity.

## 7. Defensive Perspective
Hardening policies mandate closing unnecessary ports, restricting administrative ports (22, 3389, 5985) to jump boxes via firewalls, and disabling legacy unencrypted protocols (Telnet, FTP, HTTP).

## 8. Real-World Example
In a past OSCP exam machine, standard web ports (80/443) were closed, but an Nmap full-port scan (`-p-`) discovered an open port on `4848` running an unauthenticated GlassFish administrative console, which allowed immediate deployment of a malicious WAR webshell.

## 9. Practical Lab Exercise
- **Objective**: Identify standard and non-standard services on a target.
- **Procedure**:
  1. Run an Nmap fast scan against a target:
     ```bash
     nmap -F <target_ip>
     ```
  2. Run a full-port scan against the same target:
     ```bash
     nmap -p- --min-rate 1000 <target_ip>
     ```
  3. Compare results: Identify whether any services exist beyond the default 1,000 ports.

## 10. Common Mistakes
- Scanning only the top 1,000 ports and missing high-port web consoles or backdoors.
- Forgetting to scan UDP ports (specifically 53, 161, 88).

## 11. Related Concepts
- [TCP/IP Protocol Suite](02-tcp-ip.md)
- [Nmap Network Scanning](../04-enumeration/02-nmap.md)
- [Network Enumeration Fundamentals](09-network-enumeration.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To rapidly associate open ports with candidate attack vectors and tools.
### Where does it appear during enumeration?
Immediately upon receiving initial Nmap port scan results.
### How could it become part of an attack path?
Identifying an exposed service (e.g., port 445 or 5985) that accepts discovered credentials.
### Which later OSCP topic depends on it?
Service enumeration, web testing, and Active Directory exploitation.

## 13. Key Takeaways
- Memorize ports 21, 22, 25, 53, 80, 88, 139, 161, 389, 443, 445, 1433, 2049, 3306, 3389, 5985.
- Always perform full-range TCP scans (`-p-`).

## 14. Knowledge Check
1. What service runs on port 5985 by default, and how is it used in an attack?
2. Why does UDP port scanning take significantly longer than TCP scanning?

## Sources
- IANA Service Name and Transport Protocol Port Number Registry.
- OffSec PEN-200 Course Material.
