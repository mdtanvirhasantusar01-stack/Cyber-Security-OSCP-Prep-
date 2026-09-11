# Nmap Network Scanning

> **Difficulty:** Intermediate  
> **Prerequisites:** [01 - Reconnaissance & Enumeration Methodology](01-enumeration-methodology.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (The core port scanning and service discovery tool permitted and required on the exam)

---

## Learning Objectives
- [ ] Master Nmap scan types: SYN stealth (`-sS`), TCP Connect (`-sT`), and UDP (`-sU`).
- [ ] Optimize scan speed, timing templates (`-T4`, `--min-rate`), and port ranges (`-p-`).
- [ ] Leverage service version detection (`-sV`) and default Nmap Scripting Engine (`-sC`).
- [ ] Save scan outputs in all formats (`-oA`) for documentation and reporting.

---

## 1. What Is It?
Network Mapper (Nmap) is an open-source utility for network exploration, port scanning, and vulnerability detection. It sends crafted raw IP packets to target hosts and analyzes the responses to determine open ports, operating system fingerprints, service daemon versions, and potential misconfigurations.

## 2. Why Does It Matter?
Nmap is the first tool executed against any target on the OSCP+ exam. Misconfigured Nmap scans result in missed services, false negatives (classifying open ports as filtered due to slow timing or aggressive packet dropping), or wasted hours waiting for scans to complete.

## 3. How Does It Work?
### Nmap Scan Types Compared
- **SYN Stealth Scan (`-sS`, default as root)**: Sends SYN packet. If target replies SYN-ACK, Nmap immediately sends RST to tear down the connection without completing the 3-way handshake. Fast, quiet, does not establish application sockets.
- **TCP Connect Scan (`-sT`, default as non-root)**: Completes the full 3-way handshake using the OS `connect()` syscall. More reliable in proxy environments, but slower and heavily logged.
- **UDP Scan (`-sU`)**: Sends protocol-specific UDP datagrams or empty packets. Waits for response or ICMP port unreachable. Slower due to rate-limiting in target IP stacks.

## 4. Technical Deep Dive
### The Optimized OSCP 2-Stage Scanning Workflow
Never run a slow `-sC -sV -p-` scan from the start. Use this calibrated two-stage workflow:

#### Stage 1: Fast Full-Port Discovery
Scan all 65,535 TCP ports rapidly to identify open ports:
```bash
sudo nmap -p- --min-rate 1000 -T4 -n -v -oN nmap_ports.txt <target_ip>
```
- `-p-`: Scans all ports 1 through 65535.
- `--min-rate 1000`: Ensures Nmap sends at least 1,000 packets per second (completes in ~1-2 minutes).
- `-n`: Disables reverse DNS resolution (prevents DNS timeouts).
- `-v`: Verbose mode (prints open ports as soon as they are found).

#### Stage 2: Deep Targeted Service & Script Scan
Once open ports are known (e.g., 22, 80, 445, 8080), run detailed version detection and NSE scripts *only against those ports*:
```bash
sudo nmap -p22,80,445,8080 -sC -sV -oA nmap_deep <target_ip>
```
- `-sC`: Runs default safe NSE scripts (grabs banners, checks SMB shares, SSL certificates).
- `-sV`: Probes open ports to determine software daemon and version strings.
- `-oA nmap_deep`: Generates `.nmap`, `.gnmap`, and `.xml` outputs for easy searching and reporting.

#### Stage 3: Targeted UDP Scan
Check common critical UDP services in parallel:
```bash
sudo nmap -sU -p53,88,161,500,4500 -sV -oA nmap_udp <target_ip>
```

## 5. Enumeration Perspective
Read the `nmap_deep.nmap` output carefully:
- Look for service version numbers (e.g., `vsftpd 2.3.4`, `OpenSSH 7.4p1`).
- Check SSL certificate domains and Subject Alternative Names (SANs).
- Note OS detection hints and NetBIOS computer names.

## 6. Attack Perspective
Nmap output provides direct search terms for vulnerability databases:
```bash
searchsploit "Apache 2.4.49"
searchsploit "ProFTPD 1.3.5"
```

## 7. Defensive Perspective
Defenders configure firewalls to drop port scanning traffic, rate-limit ICMP unreachable responses, and alert on sudden bursts of SYN packets from single source addresses.

## 8. Real-World Example
Running Stage 1 discovered port `9001` open on a target. Stage 2 revealed `Supervisord 0.6.0`. Searching for that version revealed an unauthenticated JSON-RPC remote code execution exploit (CVE-2017-11610), providing an immediate initial shell.

## 9. Practical Lab Exercise
- **Objective**: Execute the 2-stage Nmap scanning workflow on a lab machine.
- **Procedure**:
  1. Run the Stage 1 fast discovery scan:
     ```bash
     sudo nmap -p- --min-rate 1000 -n -v -oN ports.txt <target_ip>
     ```
  2. Extract open ports:
     ```bash
     grep ^[0-9] ports.txt | cut -d '/' -f 1 | tr '
' ',' | sed s/,$//
     ```
  3. Run Stage 2 deep scan against the comma-separated ports with `-sC -sV -oA target_deep`.

## 10. Common Mistakes
- Running `-sC -sV -p-` together on a high-latency connection, causing the scan to take 45+ minutes.
- Forgetting `-oA` to save scan output, losing evidence required for the final exam report.

## 11. Related Concepts
- [01-networking/03-tcp-udp-ports.md](../01-networking/03-tcp-udp-ports.md)
- [Reconnaissance & Enumeration Methodology](01-enumeration-methodology.md)
- [Nmap Cheat Sheet](../15-cheatsheets/nmap.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
Nmap is the foundational tool for identifying reachable services on all exam targets.
### Where does it appear during enumeration?
Step 1 of testing every target.
### How could it become part of an attack path?
Accurate version detection pinpoints vulnerable services for exploit selection.
### Which later OSCP topic depends on it?
Web enumeration, service exploitation, and reporting evidence.

## 13. Key Takeaways
- Use the 2-stage scanning workflow: Fast discovery first (`-p- --min-rate 1000`), then deep inspection (`-sC -sV`).
- Always save output with `-oA`.

## 14. Knowledge Check
1. What is the difference between `-sS` and `-sT` scans?
2. Why is `--min-rate 1000` beneficial on lab networks?

## Sources
- Nmap Network Scanning (Gordon "Fyodor" Lyon).
- Nmap Official Documentation (nmap.org/book).
