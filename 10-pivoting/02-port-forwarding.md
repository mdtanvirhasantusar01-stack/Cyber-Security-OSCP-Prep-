# Port Forwarding Techniques

**Difficulty**: Intermediate  
**Prerequisites**: [Pivoting Fundamentals](01-pivoting-fundamentals.md), [Networking Fundamentals](../01-networking/01-networking-fundamentals.md)  
**Estimated Study Time**: 3 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, constantly used to access internal web applications, databases, and services that are bound to loopback (`127.0.0.1`) or hidden internal subnets.
2. **What exam phase does this apply to?** Post-exploitation, internal enumeration, and remote exploitation.
3. **Typical point value / pass impact?** Essential bridge to access restricted services.
4. **Common exam failure modes?** Confusing Local (`-L`) and Remote (`-R`) SSH port forwarding syntax, or forgetting that privileged ports (<1024) require root on Kali.

---

## Learning Objectives
1. Master SSH Local, Remote, and Dynamic port forwarding syntax.
2. Forward ports natively on Windows using `netsh interface portproxy`.
3. Use Socat for bidirectional port redirection.
4. Expose internal loopback services to external networks for exploitation.

---

## 1. Conceptual Overview
Port forwarding creates an encrypted or plain tunnel between a local port on one machine and a remote port on another machine through an intermediate host. It allows an attacker on Kali to interact with an internal port as if it were running directly on their local machine.

```
+----------------+                               +----------------+
| Kali Linux     |                               | Target Server  |
| Local: 8080    | <===== [SSH Forward Tunnel] => | Internal: 80   |
+----------------+                               +----------------+
        |                                                ^
        +---- Point browser to http://127.0.0.1:8080 ----+
```

## 2. Technical Deep-Dive: Local vs Remote Forwarding
* **Local Port Forwarding (`-L`)**:
  * "Open a port on my machine (Kali) and forward connections to a destination reachable by the remote server."
  * Syntax: `ssh -L [local_bind_ip:]local_port:destination_ip:destination_port user@pivot_host`
  * Example: You want to browse an internal web application at `10.10.10.50:80` using your local Firefox on Kali.
* **Remote Port Forwarding (`-R`)**:
  * "Open a port on the remote server and forward connections back to a destination reachable by my machine."
  * Syntax: `ssh -R [remote_bind_ip:]remote_port:destination_ip:destination_port user@pivot_host`
  * Example: You have a netcat listener on Kali port `4444`. An internal host on `10.10.10.0/24` cannot reach Kali directly, but can reach the pivot host. You forward pivot port `4444` back to Kali port `4444` to catch a reverse shell.

## 3. Hands-on Commands & Syntax
### SSH Port Forwarding Scenarios
```bash
# Scenario 1: Local Port Forward (Access internal MySQL server on 10.10.10.50:3306)
ssh -N -L 3306:10.10.10.50:3306 user@192.168.50.75

# Scenario 2: Access internal service bound only to localhost on pivot machine
ssh -N -L 8080:127.0.0.1:80 user@192.168.50.75

# Scenario 3: Remote Port Forward (Catch reverse shell from internal host)
ssh -N -R 4444:192.168.50.20:4444 user@192.168.50.75
```
*Flag Breakdown*:
* `-N`: Do not execute remote commands (keep tunnel open).
* `-f`: Run in background (optional).

### Windows Native Port Forwarding (`netsh`)
```powershell
# Requires Local Administrator privileges
# Forward incoming connections on port 8080 to internal IP 10.10.10.50:80
netsh interface portproxy add v4tov4 listenport=8080 listenaddress=0.0.0.0 connectport=80 connectaddress=10.10.10.50

# Verify active portproxy rules
netsh interface portproxy show all

# Clean up / delete rule
netsh interface portproxy delete v4tov4 listenport=8080 listenaddress=0.0.0.0
```

### Socat Port Redirection
```bash
# Linux: Redirect all incoming connections on port 8080 to 10.10.10.50:80
socat TCP-LISTEN:8080,fork TCP:10.10.10.50:80

# Windows / Linux: Redirect reverse shell back to Kali
socat TCP-LISTEN:4444,fork TCP:192.168.50.20:4444
```

## 4. Step-by-Step Practical Workflow
1. Discover internal service during enumeration (e.g., pivot machine has port 8000 listening on `127.0.0.1`).
2. Run SSH local port forward or Socat on the pivot host.
3. Access service locally on Kali (`curl http://127.0.0.1:8080` or via browser).
4. Exploit the internal service.
5. If reverse shell is needed, configure remote port forward to route callback to Kali listener.

## 5. Common Pitfalls & Defense Evasion
* *GatewayPorts Disabled*: In SSH remote forwarding, the port binds only to `127.0.0.1` on the remote host unless `GatewayPorts yes` is configured in `/etc/ssh/sshd_config`.
* *Firewall Blocks Listenport*: When using `netsh`, ensure the Windows Firewall allows incoming connections on `listenport`.

## 6. Detection & Mitigation
* High volumes of traffic over SSH tunnel connections.
* Registry changes under `HKLM\SYSTEM\CurrentControlSet\Services\PortProxy\v4tov4`.

## 7. Hardening & Best Practices
* Disable `AllowTcpForwarding` in `sshd_config` on sensitive bastions.
* Restrict `netsh` usage to Domain Admins via group policy.

## 8. OSCP Exam Practical Tips & Time Management
* Whenever you compromise a Linux host with SSH credentials, local port forwarding is the cleanest way to interact with internal web apps without any proxychains lag.
* If a port is already in use on Kali, bind to a different port (e.g., `8888:10.10.10.50:80`).

## 9. Exercises & Practice Scenarios
* Configure an Apache server listening only on `127.0.0.1:80` on a Linux VM. Use SSH local forwarding to access it from Kali.

## 10. Real-World Penetration Testing Context
Port forwarding is indispensable during web assessments and cloud audits where internal management interfaces (e.g., Kubernetes API, Consul, Redis) are shielded from public ingress.

## 11. Edge Cases & Advanced Scenarios
* Port forwarding over Plink.exe (PuTTY command line) on Windows targets.
* Forwarding UDP ports (requires Socat; standard SSH only forwards TCP).

## 12. Cheatsheet / Quick Reference Table
| Forward Type | Syntax | Direction of Traffic |
| :--- | :--- | :--- |
| **Local Forward** | `ssh -L 8080:dest:80 user@pivot` | Kali -> Pivot -> Destination |
| **Remote Forward**| `ssh -R 4444:kali:4444 user@pivot` | Destination -> Pivot -> Kali |
| **Windows Netsh** | `netsh int portproxy add v4tov4 ...` | Target:Port -> Destination:Port |
| **Socat Relay** | `socat TCP-LISTEN:P1,fork TCP:Host:P2` | Ingress P1 -> Forwarded to Host:P2 |

## 13. Troubleshooting Flowchart
```
[Port Forward Attempt]
          |
    Connection refused?
    /                 \
  [Yes]               [No]
   |                    |
Check target service  Tunnel established!
is running.           Access via 127.0.0.1:<port>
Check firewall.
```

---

## Sources & Further Reading
* [OpenSSH Port Forwarding Manual](https://man.openbsd.org/ssh)
* [Microsoft Netsh Interface Portproxy Documentation](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-interface-portproxy)
