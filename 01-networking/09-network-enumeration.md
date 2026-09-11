# Network Enumeration Fundamentals

> **Difficulty:** Intermediate  
> **Prerequisites:** [03 - Common TCP & UDP Ports](03-tcp-udp-ports.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Translates raw port scan data into structured attack-surface reasoning)

---

## Learning Objectives
- [ ] Analyze multi-service exposure scenarios and correlate disparate open ports.
- [ ] Understand SNMP enumeration (UDP 161) and community string extraction.
- [ ] Perform SMTP user verification and banner analysis.
- [ ] Formulate testable attack hypotheses from initial port combinations.

---

## 1. What Is It?
Network enumeration is the active process of querying exposed services to map software versions, supported protocols, authentication requirements, and system configuration. It moves beyond simply identifying that a port is open to discovering *what software is listening, how it is configured, and what trust boundaries it exposes*.

## 2. Why Does It Matter?
Standalone hosts rarely present a single open port. Attack paths arise from the correlation between services: a web vulnerability that leaks an SSH key, or an anonymous SMB share that reveals credentials for a custom service.

## 3. How Does It Work?
Network enumeration follows a scenario-based reasoning model:
```text
Scan Ports ──> Group Related Services ──> Query Metadata ──> Form Multi-Step Hypothesis
```

## 4. Technical Deep Dive
### Multi-Port Scenario Reasoning
The raw research in `CS.txt` defines four fundamental multi-service scenarios:

#### Scenario A: Ports 22 (SSH) and 80 (HTTP)
- **Observations**: A minimal Linux web server.
- **Investigative Questions**:
  1. What web technology, framework, CMS, and plugins are running?
  2. Does the web application disclose usernames, employee lists, or developer comments?
  3. Does directory brute-forcing reveal backups (`.bak`, `.zip`), configuration files, or git repositories (`.git`)?
  4. Can credentials discovered on the web application be reused for SSH?
  5. Does SSH enforce public-key authentication, or is password authentication enabled?

#### Scenario B: Ports 80 (HTTP), 139 (NetBIOS), and 445 (SMB)
- **Observations**: Windows server or Linux Samba service hosting a web application.
- **Investigative Questions**:
  1. What is the computer hostname, domain, or workgroup?
  2. Is anonymous or guest access enabled on SMB?
  3. Can we read shares that correlate with web directories (e.g., `wwwroot`, `htdocs`)?
  4. Are web application credentials exposed in SMB documents?
  5. Can a file uploaded via the web application be accessed or executed via SMB?

#### Scenario C: Port UDP 161 (SNMP)
- **Observations**: Simple Network Management Protocol active on UDP.
- **Investigative Questions**:
  1. Does the service respond to standard community strings (`public`, `private`)?
  2. Does SNMP MIB enumeration disclose running processes, software versions, network interfaces, or internal routing tables?
  3. Are usernames or administrative passwords exposed in process command-line arguments?
  4. Tools: `snmpwalk -v2c -c public <ip>`, `onesixtyone`.

#### Scenario D: An Unusual / Custom High Port (e.g., 31337, 8888, 50000)
- **Observations**: Proprietary service or unmapped daemon.
- **Investigative Questions**:
  1. What is the raw protocol response? (Connect using `nc -vn <ip> <port>`).
  2. Does the service send an ASCII banner or binary headers?
  3. Does it expect HTTP, TLS, SSH, or custom line-delimited commands?
  4. Does entering unexpected input return descriptive stack traces?

## 5. Enumeration Perspective
Always enumerate UDP 161 specifically during network discovery:
```bash
# Scan SNMP with onesixtyone
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt 10.10.10.50

# Walk MIB tree if community string found
snmpwalk -v2c -c public 10.10.10.50 1.3.6.1.2.1.25.4.2.1.2 # Process names
snmpwalk -v2c -c public 10.10.10.50 1.3.6.1.2.1.25.4.2.1.4 # Process paths
```

## 6. Attack Perspective
Network enumeration transforms isolated ports into unified attack chains. Disclosing an internal interface IP via SNMP directs you to set up a pivot; finding usernames via SMTP `VRFY` feeds your password spraying wordlist.

## 7. Defensive Perspective
Harden systems by closing unused ports, replacing SNMPv1/v2c with encrypted SNMPv3 requiring authentication, and disabling SMTP user verification commands (`disable_vrfy_command = yes` in Postfix).

## 8. Real-World Example
In a practical machine, an SNMP scan with community string `public` exposed running processes. One process was `/usr/bin/python3 /opt/backup.py --password=SecretBackupPass123!`. That password was reused to log into SSH as user `backupuser`.

## 9. Practical Lab Exercise
- **Objective**: Enumerate SNMP processes and correlate with open ports.
- **Procedure**:
  1. Probe target for SNMP:
     ```bash
     sudo nmap -sU -p 161 --script snmp-info,snmp-processes <target_ip>
     ```
  2. Extract running processes:
     ```bash
     snmpwalk -v2c -c public <target_ip> hrSWRunName
     ```
  3. Correlate identified software with discovered listening TCP ports.

## 10. Common Mistakes
- Treating ports as disconnected silos rather than parts of an integrated system.
- Skipping UDP scans and missing SNMP or TFTP.

## 11. Related Concepts
- [Common TCP & UDP Ports](03-tcp-udp-ports.md)
- [Reconnaissance & Enumeration Methodology](../04-enumeration/01-enumeration-methodology.md)
- [Nmap Network Scanning](../04-enumeration/02-nmap.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To analyze initial Nmap scans and formulate high-probability attack paths.
### Where does it appear during enumeration?
The transition from raw port scan results to active target interaction.
### How could it become part of an attack path?
Correlating services (e.g. web + SSH, or web + SMB) to achieve initial access.
### Which later OSCP topic depends on it?
All exploitation and privilege escalation modules.

## 13. Key Takeaways
- Correlate multi-port findings (Web + SSH, Web + SMB).
- Never ignore UDP 161 (SNMP) — it frequently leaks processes and credentials.

## 14. Knowledge Check
1. In Scenario A (Ports 22 & 80), why is credential reuse an essential hypothesis?
2. What critical information can SNMP enumeration leak about target processes?

## Sources
- RFC 1157: Simple Network Management Protocol (SNMP).
- OffSec PEN-200 Enumeration Guidelines.
