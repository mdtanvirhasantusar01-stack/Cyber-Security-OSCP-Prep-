# Pivoting & Network Segmentation Fundamentals

**Difficulty**: Intermediate  
**Prerequisites**: [Networking Fundamentals](../01-networking/01-networking-fundamentals.md), [TCP/IP Architecture](../01-networking/02-tcp-ip.md), [Subnetting](../01-networking/01-networking-fundamentals.md)  
**Estimated Study Time**: 3 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, critical. The OSCP+ exam requires pivoting to route traffic into internal subnets that are not directly routable from your Kali attack machine.
2. **What exam phase does this apply to?** Post-initial access, lateral movement, internal reconnaissance.
3. **Typical point value / pass impact?** Pivoting is the gatekeeper to the Active Directory domain set and internal standalone machines.
4. **Common exam failure modes?** Misconfiguring proxychains, using SYN scans over SOCKS proxies (which fail), or failing to identify dual-homed network interfaces.

---

## Learning Objectives
1. Understand network segmentation, DMZs, dual-homed hosts, and routing barriers.
2. Differentiate between Port Forwarding, SOCKS Proxying, and Network-Level Tunneling (VPN-style).
3. Identify internal network subnets on compromised hosts via interface routing tables.
4. Choose the appropriate pivoting tool based on target OS and network constraints.

---

## 1. Conceptual Overview
In enterprise networks, critical servers (Domain Controllers, databases, internal applications) are isolated behind firewalls within private subnets that cannot be reached directly from the Internet or external testing subnets. A **pivot** is the technique of utilizing an already-compromised machine (the "pivot host" or "jump box") to route network traffic, scans, and exploits into these hidden internal networks.

```
+----------------+            +------------------------------------+            +-------------------+
| Attacker Machine|            | Pivot Host (Dual-Homed)           |            | Internal Target   |
| (Kali Linux)   |            |                                    |            | (Domain Controller|
| 192.168.50.20  |            | eth0: 192.168.50.75 (External LAN) |            | 10.10.10.100      |
+----------------+            | eth1: 10.10.10.5    (Internal LAN) |            +-------------------+
        |                     +------------------------------------+                      ^
        |                                       |                                         |
        +======== [Encrypted Tunnel] ===========+                                         |
        |        (Chisel / SSH / Ligolo-ng)                                               |
        |                                                                                 |
        +---------------------------------------------------------------------------------+
                          Pivoted Traffic (Routed into 10.10.10.0/24)
```

## 2. Technical Deep-Dive & Core Concepts
* **Dual-Homed Host**: A computer equipped with two or more network interfaces connected to distinct physical or logical network segments (e.g., WAN and LAN).
* **Port Forwarding**: Forwarding traffic destined for a specific local port directly to a single IP and port on the remote network (1-to-1 mapping).
* **SOCKS Proxy**: A generic proxy protocol (SOCKS4/SOCKS5) that routes arbitrary TCP application traffic through an intermediary proxy server (1-to-Many mapping via tools like `proxychains`).
* **TUN Interface Tunneling (Ligolo-ng)**: Creates a virtual network adapter on the attack machine, routing entire IP subnets directly at the kernel layer without needing `proxychains`.

## 3. Hands-on Commands & Syntax
### Identifying Internal Subnets on Linux
```bash
# Display all network interfaces
ip a
ifconfig

# Check routing table for hidden subnets
ip route
netstat -rn

# Check ARP cache for neighboring internal IPs
ip neigh
arp -a
```

### Identifying Internal Subnets on Windows
```powershell
# Display IP configuration
ipconfig /all

# Display routing table
route print

# Display ARP table
arp -a

# Test connectivity to internal subnet
Test-NetConnection -ComputerName 10.10.10.100 -Port 445
```

## 4. Tool Decision Matrix
| Tool | Mechanism | Best Used When | Limitations |
| :--- | :--- | :--- | :--- |
| **Ligolo-ng** | TUN Interface | Modern full-subnet routing, fast scans | Requires root on Kali, agent on target |
| **Chisel** | SOCKS5 over HTTP | Outbound restrictive firewalls (Port 80/443) | Requires `proxychains`, TCP only |
| **SSH Tunneling** | Port Forward / SOCKS | SSH credentials available on pivot host | Requires SSH server on target |
| **Netsh** | Windows Portproxy | Native Windows pivot without dropping files | 1-to-1 port mapping only, needs Admin |

## 5. Step-by-Step Practical Workflow
1. Achieve initial access on target endpoint.
2. Run `ipconfig /all` or `ip a` to check for secondary network interfaces.
3. Check ARP cache (`arp -a`) to identify active internal IP addresses.
4. Select pivot strategy:
   * If root/admin and full routing needed -> **Ligolo-ng**.
   * If standard user or restrictive egress -> **Chisel Reverse SOCKS**.
5. Establish tunnel back to Kali machine.
6. Configure routing or `/etc/proxychains4.conf`.
7. Enumerate internal targets.

## 6. Common Pitfalls & Defense Evasion
* *Nmap Scans Over SOCKS Fail*: Running SYN stealth scans (`nmap -sS`) through `proxychains` fails because SOCKS proxies operate at the application layer and cannot generate raw TCP packets. **Always use `-sT -Pn` with proxychains!**
* *ICMP Ping Fails Through SOCKS*: SOCKS proxies do not forward ICMP traffic. Tools relying on ping sweeps will falsely report hosts as offline.

## 7. Detection & Mitigation
* Unusually high volumes of outbound SSH or HTTPS traffic originating from non-management endpoints.
* Network IDS detecting abnormal inter-subnet traffic flows.

## 8. Hardening & Best Practices
* Enforce strict micro-segmentation with zero-trust network policies.
* Block workstation-to-workstation inter-subnet communications at the hardware firewall level.

## 9. OSCP Exam Practical Tips & Time Management
* Test your pivot tools in advance! Ligolo-ng is universally considered the fastest and most stable pivoting tool for the OSCP exam environment.
* If an exploit fails through proxychains, consider using local port forwarding to expose the single target port directly to `127.0.0.1`.

## 10. Exercises & Practice Scenarios
* In a VirtualBox lab, configure two VMs on an internal-only network and one dual-homed VM bridging NAT and internal. Practice pivoting from Kali into the internal VM.

## 11. Real-World Penetration Testing Context
Enterprise breaches almost always involve pivoting: the initial breach occurs via phishing or edge VPNs, but the objectives (databases, intellectual property) live deep within isolated core enclaves.

## 12. Edge Cases & Advanced Scenarios
* Multi-hop pivoting (pivoting through 2 or 3 successive compromised servers).
* ICMP and DNS tunneling out of air-gapped environments.
* > ⚠️ This topic requires additional research beyond raw source CS.txt.

## 13. Cheatsheet / Quick Reference Table
| Technique | Protocol / Flag | Use Case |
| :--- | :--- | :--- |
| **Local Port Forward** | `ssh -L 8080:target:80` | Access single internal web server |
| **Remote Port Forward** | `ssh -R 4444:kali:4444` | Catch reverse shell from internal host |
| **Dynamic SOCKS** | `ssh -D 1080` | Route arbitrary TCP tools via proxychains |
| **TUN Routing** | `ligolo-ng` | Full subnet routing without proxychains |

## 14. Troubleshooting Flowchart
```
[Pivot Execution]
        |
    Is the target host reachable?
    /                           \
  [No]                         [Yes]
   |                             |
Did you use nmap -sT?        Proceed with internal
Did you disable ping (-Pn)?  enumeration
Are routes added correctly?
```

---

## Sources & Further Reading
* [OffSec PEN-200 Pivoting Module](https://www.offsec.com/)
* [Ligolo-ng Official Documentation](https://github.com/nico-cha30/ligolo-ng)
* [Chisel GitHub Repository](https://github.com/jpillora/chisel)
