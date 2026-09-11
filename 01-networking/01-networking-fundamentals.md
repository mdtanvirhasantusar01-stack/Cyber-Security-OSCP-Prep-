# Networking Fundamentals

> **Difficulty:** Beginner  
> **Prerequisites:** [00-foundations/01-information-security.md](../00-foundations/01-information-security.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Fundamental for packet delivery, reachability, subnetting, and routing)

---

## Learning Objectives
- [ ] Understand OSI 7-layer and TCP/IP 4-layer network architecture models.
- [ ] Differentiate between Layer 2 switching (Ethernet/MAC/ARP) and Layer 3 routing (IP).
- [ ] Calculate IPv4 subnets, broadcast addresses, and usable host ranges for internal pivoting.
- [ ] Analyze reachability, default gateways, and network interface configurations.

---

## 1. What Is It?
Networking is the medium of communication that connects distinct computer systems. For penetration testers, networking fundamentals represent the physical and logical conduits through which reconnaissance is conducted, vulnerabilities are probed, shells are transmitted, and pivot tunnels are routed.

## 2. Why Does It Matter?
A penetration tester who does not understand networking will misinterpret scan results, configure reverse shells that cannot reach listeners, and fail to understand how internal network segmentation prevents lateral movement. If you do not understand routing, you may mistake an unreachable internal subnet for a dead network rather than a prime pivoting opportunity.

## 3. How Does It Work?
Network traffic flows through hierarchical models:
```text
OSI Model               TCP/IP Model         PDU / Units
──────────────────────────────────────────────────────────
7. Application   ┐
6. Presentation  ├────> Application          Data / Payloads
5. Session       ┘
4. Transport     ─────> Transport            Segments (TCP) / Datagrams (UDP)
3. Network       ─────> Internet             Packets (IP addresses)
2. Data Link     ┐
1. Physical      ├────> Network Access       Frames (MAC addresses) / Bits
                 ┘
```
- **Layer 2 (Data Link)**: Uses MAC addresses and ARP on local collision domains.
- **Layer 3 (Internet)**: Uses IP addresses (IPv4/IPv6) to route packets across disparate networks via gateways.
- **Layer 4 (Transport)**: Uses ports to multiplex communication between processes on the same host.

## 4. Technical Deep Dive
### Subnetting & CIDR Notation
Understanding CIDR notation is essential when discovering dual-homed compromised hosts:
- `/24` (255.255.255.0): 256 addresses (254 usable hosts). Common local LAN.
- `/16` (255.255.0.0): 65,536 addresses. Enterprise internal networks.
- `/30` (255.255.255.252): 4 addresses (2 usable hosts). Point-to-point links.

### Address Resolution Protocol (ARP)
On local subnets, IP addresses must be mapped to physical MAC addresses using ARP requests (`who has 192.168.1.1? tell 192.168.1.50`). ARP operates only within a Layer 2 broadcast domain; routers do not forward ARP broadcasts.

## 5. Enumeration Perspective
Upon gaining an initial foothold on a target machine, always inspect interface and routing tables:
```bash
# Linux
ip a
ip route
arp -a

# Windows
ipconfig /all
route print
arp -a
```
Look for additional network adapters (e.g., `eth1` with `10.10.10.5/24`) that indicate the host sits on an internal boundary.

## 6. Attack Perspective
When a compromised host has multiple interfaces (dual-homed), it bridges the external testing subnet and the internal private network. Testers establish pivoting tunnels (Chisel, Ligolo-ng) to route Layer 3 traffic through the compromised host into the internal subnet.

## 7. Defensive Perspective
Defenders implement micro-segmentation, VLANs, and firewall access control lists (ACLs) to ensure that even if a DMZ web server is compromised, it cannot initiate connections to the internal Domain Controller.

## 8. Real-World Example
In many enterprise engagements, an external web server compromised by an upload flaw had a second network interface on `172.16.50.0/24`. By checking `arp -a`, the tester identified the IP address of an internal unpatched database server that had no route to the internet.

## 9. Practical Lab Exercise
- **Objective**: Inspect interfaces and routing tables on a target host.
- **Procedure**:
  1. From your Kali Linux terminal, run `ip a` and `ip route`.
  2. Identify the active gateway and your subnet range.
  3. Calculate the network ID, broadcast IP, and total usable hosts for your assigned lab subnet.

## 10. Common Mistakes
- Setting a reverse shell payload callback to `127.0.0.1` or the target's IP instead of the tester's VPN IP (`tun0`).
- Ignoring secondary network interfaces after obtaining a low-privilege shell.
- Confusing Layer 2 MAC addresses with Layer 3 IP routability.

## 11. Related Concepts
- [TCP/IP Protocol Suite](02-tcp-ip.md)
- [Common TCP & UDP Ports](03-tcp-udp-ports.md)
- [Pivoting Fundamentals & Concepts](../10-pivoting/01-pivoting-fundamentals.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To identify dual-homed hosts and configure functional reverse shell listeners across network boundaries.
### Where does it appear during enumeration?
Immediately upon running `ip a` or `ipconfig` after gaining an initial shell.
### How could it become part of an attack path?
By revealing a hidden internal subnet leading to the Active Directory domain controller.
### Which later OSCP topic depends on it?
Pivoting, tunneling, and Active Directory exploitation.

## 13. Key Takeaways
- Layer 2 is local (MAC/ARP); Layer 3 is routed (IP).
- Always check for dual-homed network adapters on compromised hosts.

## 14. Knowledge Check
1. If a compromised host shows an interface with IP `10.10.10.45` and netmask `255.255.255.0`, what is the broadcast address and usable host range?
2. Why is an ARP request not routed past the local gateway?

## Sources
- RFC 791: Internet Protocol.
- RFC 826: An Ethernet Address Resolution Protocol.
