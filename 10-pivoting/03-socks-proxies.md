# SOCKS Proxies & Proxychains Configuration

**Difficulty**: Intermediate  
**Prerequisites**: [Pivoting Fundamentals](01-pivoting-fundamentals.md), [Port Forwarding](02-port-forwarding.md)  
**Estimated Study Time**: 3 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, essential for routing command-line tools (Nmap, CrackMapExec, Impacket) into internal target networks.
2. **What exam phase does this apply to?** Internal network enumeration and exploitation.
3. **Typical point value / pass impact?** Direct requirement for interacting with the Active Directory network.
4. **Common exam failure modes?** Misconfigured `/etc/proxychains4.conf`, trying to send ICMP pings or UDP packets through SOCKS, or using default SYN scans.

---

## Learning Objectives
1. Understand SOCKS4 vs SOCKS5 protocols (authentication, UDP support, DNS resolution).
2. Configure SSH Dynamic Port Forwarding (`ssh -D`) and Chisel SOCKS proxies.
3. Master `/etc/proxychains4.conf` settings (`strict_chain`, `quiet_mode`, `proxy_dns`).
4. Execute network enumeration and exploit tools accurately through proxy chains.

---

## 1. Conceptual Overview
A SOCKS proxy is an application-layer proxy server that exchanges network packets between client and server applications through a proxy tunnel. Unlike single-port forwarding, a SOCKS proxy can route traffic destined for **any** IP address and **any** port. By pairing a SOCKS proxy with **Proxychains** (a tool that hooks dynamic network socket calls via `LD_PRELOAD`), an attacker can force arbitrary CLI tools on Kali to route their traffic directly into the remote internal network.

```
+-------------------------------------------------------------+
| Attack Machine (Kali)                                       |
|                                                             |
| [Nmap / Impacket / Browser]                                 |
|          |                                                  |
|          v (Hooked by proxychains)                          |
| [SOCKS Listener: 127.0.0.1:1080]                            |
+-------------------------------------------------------------+
         |
         | [Encrypted SOCKS Tunnel]
         v
+-------------------------------------------------------------+
| Pivot Host                                                  |
|                                                             |
| [SOCKS Server / SSH Daemon / Chisel]                        |
+-------------------------------------------------------------+
         |
         +-----> Dispatches TCP connections to ANY internal IP
                 (10.10.10.50, 10.10.10.100, etc.)
```

## 2. Technical Deep-Dive & Architecture
* **SOCKS4 vs SOCKS5**:
  * SOCKS4: Supports only IPv4 TCP connections. No authentication, no remote DNS resolution.
  * SOCKS5: Supports IPv4, IPv6, optional authentication, UDP (theoretically), and **remote DNS resolution** (proxy resolves domain names on the target network).
* **Proxychains Mechanics**:
  * Injects `libproxychains4.so` into dynamically linked binaries.
  * Intercepts `connect()`, `gethostbyname()`, and related libc socket calls.
  * Statically linked binaries or Go binaries compiled without cgo cannot be intercepted by proxychains!

## 3. Hands-on Commands & Syntax
### 1. Establish SOCKS Proxy via SSH
```bash
# Open dynamic SOCKS5 proxy on local port 1080
ssh -N -D 1080 user@192.168.50.75
```

### 2. Configure `/etc/proxychains4.conf`
```ini
# Edit configuration file: sudo nano /etc/proxychains4.conf

# Use strict chaining (traffic must pass through proxy)
strict_chain

# Enable remote DNS resolution (vital for resolving Active Directory FQDNs)
proxy_dns

# Suppress annoying connection logs in terminal output
quiet_mode

[ProxyList]
# protocol  ip          port
socks5      127.0.0.1   1080
```

### 3. Execute Tools Through Proxychains
```bash
# Nmap scan through proxy (MUST use -sT and -Pn)
proxychains nmap -sT -Pn -p 22,80,445,3389 10.10.10.50

# Enumerate SMB via NetExec
proxychains nxc smb 10.10.10.50 -u 'jdoe' -p 'Password123!'

# Dump hashes via Impacket
proxychains impacket-secretsdump corp.local/admin:pass@10.10.10.100 -just-dc

# Launch Firefox through proxy
proxychains firefox &
```

## 4. Step-by-Step Practical Workflow
1. Verify SOCKS listener is running: `ss -antlp | grep 1080`.
2. Configure `/etc/proxychains4.conf` matching the port (`socks5 127.0.0.1 1080`).
3. Test connectivity with a quick curl: `proxychains curl -s http://10.10.10.50`.
4. Scan target ports using TCP connect mode (`-sT`).
5. Execute exploits through proxychains.

## 5. Common Pitfalls & Defense Evasion
* *SYN Stealth Scans Fail*: `proxychains nmap -sS <target>` will immediately error or hang. You MUST use `-sT -Pn`.
* *UDP Tools Fail*: Most SOCKS proxies (including SSH `-D`) do not support UDP; SNMP walks, TFTP, and UDP DNS lookups will fail.
* *Static Binaries*: Go or Rust binaries compiled statically ignore `LD_PRELOAD` and will bypass the proxy, leaking traffic or failing to connect.

## 6. Detection & Mitigation
* Network firewalls detecting high-concurrency SOCKS handshakes over loopback.
* Anomaly detection on proxy endpoints routing traffic to unauthorized internal subnets.

## 7. Hardening & Best Practices
* Restrict egress ports on jump hosts.
* Implement network access control lists (NACLs) preventing DMZ hosts from accessing corporate core subnets.

## 8. OSCP Exam Practical Tips & Time Management
* Uncomment `quiet_mode` in `/etc/proxychains4.conf`. Otherwise, thousands of `|S-chain|...` lines will flood your terminal, making output unreadable.
* If a web application requires browser testing through SOCKS, use the **FoxyProxy** browser extension configured for `SOCKS5 127.0.0.1:1080` instead of running `proxychains firefox`.

## 9. Exercises & Practice Scenarios
* Set up an SSH dynamic SOCKS proxy to a lab Linux VM. Route an Nmap TCP scan and an Impacket command through proxychains into an internal VM.

## 10. Real-World Penetration Testing Context
SOCKS proxies remain a staple for external-to-internal pivot phases during compliance audits and red team assessments due to zero deployment overhead when SSH is available.

## 11. Edge Cases & Advanced Scenarios
* Chaining multiple SOCKS proxies in series (`dynamic_chain` in proxychains).
* Authenticated SOCKS5 proxies with username/password credentials.

## 12. Cheatsheet / Quick Reference Table
| Configuration / Command | Purpose |
| :--- | :--- |
| `ssh -D 1080 user@host` | Open SOCKS5 proxy on local port 1080 |
| `proxy_dns` | Resolve domain names through target proxy |
| `quiet_mode` | Suppress proxychain connection status logs |
| `proxychains nmap -sT -Pn` | Standard syntax for scanning via proxy |

## 13. Troubleshooting Flowchart
```
[Proxychains Tool Execution]
             |
       Connection Fails?
       /               \
     [Yes]             [No]
      |                  |
Check ss -antlp (1080)  Tool executes successfully!
Is -sT and -Pn used?
Is static binary used?
```

---

## Sources & Further Reading
* [Proxychains-NG GitHub Repository](https://github.com/rofl0r/proxychains-ng)
* [RFC 1928: SOCKS Protocol Version 5](https://datatracker.ietf.org/doc/html/rfc1928)
