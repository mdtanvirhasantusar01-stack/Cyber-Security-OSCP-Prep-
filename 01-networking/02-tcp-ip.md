# TCP/IP Protocol Suite

> **Difficulty:** Beginner  
> **Prerequisites:** [01 - Networking Fundamentals](01-networking-fundamentals.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (Governs connection establishment, packet filtering, and socket behavior)

---

## Learning Objectives
- [ ] Master the TCP 3-way handshake (SYN, SYN-ACK, ACK) and connection teardown.
- [ ] Understand TCP sequence and acknowledgement numbers.
- [ ] Contrast connection-oriented TCP with connectionless UDP.
- [ ] Analyze how firewalls and NAT affect inbound and outbound packet delivery.

---

## 1. What Is It?
The Transmission Control Protocol / Internet Protocol (TCP/IP) suite is the conceptual and technical framework that drives internet and enterprise communication. TCP provides reliable, ordered, and error-checked delivery of a stream of bytes between applications, while UDP provides lightweight, connectionless transmission.

## 2. Why Does It Matter?
All service scanning, reverse shells, and exploit payloads operate over TCP or UDP. Understanding TCP packet flags explains how Nmap SYN scans operate, why firewalls filter packets, and how connection drops occur during reverse shell execution.

## 3. How Does It Work?
### The TCP 3-Way Handshake
```text
Client                                  Server
  │                                       │
  │────── SYN (Seq=X) ───────────────────>│ (Port is OPEN)
  │                                       │
  │<───── SYN-ACK (Seq=Y, Ack=X+1) ───────│
  │                                       │
  │────── ACK (Seq=X+1, Ack=Y+1) ────────>│
  │                                       │
[ Connection Established - Socket Active ]
```
- **SYN**: Client synchronizes sequence numbers.
- **SYN-ACK**: Server acknowledges and sends its own sequence number.
- **ACK**: Client acknowledges server; connection is established.
- **RST**: Port is CLOSED or firewall resets connection.

## 4. Technical Deep Dive
### TCP Flags and Their Security Meaning
- **SYN**: Initiate connection. Used in stealth scans (`nmap -sS`).
- **ACK**: Acknowledge received data or used in firewall mapping scans (`nmap -sA`).
- **FIN**: Gracefully terminate connection.
- **RST**: Immediately abort connection. A closed port returns RST-ACK in response to SYN.
- **PSH**: Push buffered data immediately to application.
- **URG**: Urgent pointer.

### Network Address Translation (NAT) & Private Ranges
RFC 1918 defines private address spaces:
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

When a target sits behind NAT, an inbound connection from your attacker machine cannot reach internal private IPs directly without port forwarding or pivoting.

## 5. Enumeration Perspective
When scanning:
- Receiving **SYN-ACK** proves the port is **OPEN** and accepting connections.
- Receiving **RST-ACK** proves the port is **CLOSED** (host is up, but no service is listening).
- Receiving **No response** or an ICMP unreachable error indicates the port is **FILTERED** (firewall dropped probe).

## 6. Attack Perspective
When executing a reverse shell:
```bash
# Attacker sets listener on port 4444
nc -lvnp 4444
```
The target machine initiates the 3-way handshake outbound to your listener. Because outbound traffic is often permitted through firewalls while inbound traffic is blocked, reverse shells succeed where bind shells fail.

## 7. Defensive Perspective
Stateful inspection firewalls track the state of TCP connections. They permit incoming packets only if they match an established outbound session, blocking unsolicited inbound SYN packets.

## 8. Real-World Example
Testers frequently encounter restricted egress environments where firewalls block all outbound ports except common web ports (80, 443, 53). Setting your reverse shell listener on port `443` or `53` allows the TCP handshake to pass unrestricted through corporate egress filters.

## 9. Practical Lab Exercise
- **Objective**: Capture and inspect a 3-way handshake using `tcpdump`.
- **Procedure**:
  1. Start a packet capture on Kali:
     ```bash
     sudo tcpdump -i any port 8000 -n
     ```
  2. In another terminal, start a netcat listener:
     ```bash
     nc -lvnp 8000
     ```
  3. Connect to it:
     ```bash
     nc 127.0.0.1 8000
     ```
  4. Observe the `[S]`, `[S.]`, and `[.]` packet flags in the `tcpdump` output.

## 10. Common Mistakes
- Assuming an unresponding port is dead without considering that a firewall is dropping SYN packets.
- Launching bind shells against targets protected by NAT or perimeter firewalls.

## 11. Related Concepts
- [Common TCP & UDP Ports](03-tcp-udp-ports.md)
- [Nmap Network Scanning](../04-enumeration/02-nmap.md)
- [Reverse Shells & Bind Shells](../06-exploitation/03-reverse-shells.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To choose the right listener ports (e.g. 443/53) and diagnose failed network connections.
### Where does it appear during enumeration?
When interpreting Nmap scan results (open vs closed vs filtered).
### How could it become part of an attack path?
Bypassing perimeter egress firewall rules using standard web ports.
### Which later OSCP topic depends on it?
Pivoting, port forwarding, and reverse shell reliability.

## 13. Key Takeaways
- TCP 3-way handshake: SYN → SYN-ACK → ACK.
- Filtered port = firewall drop; Closed port = RST packet received.
- Reverse shells originate outbound from the target, bypassing inbound firewall restrictions.

## 14. Knowledge Check
1. What packet flag does a listening service return upon receiving a SYN packet?
2. Why is port 443 often chosen for reverse shell listeners?

## Sources
- RFC 793: Transmission Control Protocol.
- RFC 1918: Address Allocation for Private Internets.
