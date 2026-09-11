# Server Message Block (SMB)

> **Difficulty:** Intermediate  
> **Prerequisites:** [03 - Common TCP & UDP Ports](03-tcp-udp-ports.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Foundational protocol for Windows enumeration, share access, and lateral movement)

---

## Learning Objectives
- [ ] Understand SMB architecture, dialect versions (SMBv1, SMBv2, SMBv3), and ports (139 and 445).
- [ ] Enumerate null sessions, guest sessions, and authenticated share access.
- [ ] Understand SMB signing requirements and its impact on relay attacks.
- [ ] Use `smbclient`, `smbmap`, and `netexec` for share enumeration.

---

## 1. What Is It?
Server Message Block (SMB) is a client-server communication protocol used for sharing access to files, printers, serial ports, and miscellaneous communications (named pipes) between nodes on a network. Modern SMB runs directly over TCP port 445; legacy implementations run over NetBIOS over TCP on port 139.

## 2. Why Does It Matter?
SMB is ubiquitous in Windows environments and Active Directory. Misconfigured SMB shares frequently expose plaintext passwords, backup archives, configuration files, and scripts. In Active Directory, SMB named pipes allow remote execution tools like `psexec` and `wmiexec` to operate.

## 3. How Does It Work?
```text
Client ──> TCP 445 ──> Negotiate Protocol ──> Session Setup (NTLM / Kerberos) ──> Tree Connect (Share)
```
- **Null Session**: Connecting with anonymous credentials (username `""` and password `""`).
- **Guest Session**: Connecting as the built-in `Guest` account.
- **IPC$ (Inter-Process Communication Share)**: Special share used for named pipes, allowing remote RPC enumeration.

## 4. Technical Deep Dive
### SMB Signing
SMB signing ensures that every SMB packet is cryptographically signed, preventing Man-in-the-Middle (MitM) attacks and NTLM relay attacks.
- If **SMB Signing is Disabled or Not Required**: An attacker can relay captured NTLM credentials to this host and achieve code execution.
- If **SMB Signing is Required**: Relay attacks will fail; authentication must be direct.

## 5. Enumeration Perspective
Always enumerate SMB using multiple tools:
```bash
# Check null session with netexec
nxc smb 10.10.10.50 -u '' -p ''

# Check guest session
nxc smb 10.10.10.50 -u 'guest' -p ''

# List shares with smbclient
smbclient -L //10.10.10.50 -N

# Check permissions with smbmap
smbmap -H 10.10.10.50
```

## 6. Attack Perspective
- **Sensitive Data in Shares**: Backup files (`.bak`), configuration files (`web.config`, `settings.json`), unattended install files (`unattend.xml`), or PowerShell scripts containing hardcoded credentials.
- **Writable Shares**: Uploading malicious DLLs, `.scf` or `.url` files to harvest hashes, or writing to web roots.
- **Remote Execution**: Discovered administrative credentials permit lateral movement via `psexec.py`, `smbexec.py`, or `netexec`.

## 7. Defensive Perspective
Disable SMBv1 entirely. Require SMB signing across all workstations and servers. Ensure administrative shares (`C$`, `ADMIN$`) are restricted to dedicated administrators. Restrict read/write permissions on network shares according to the principle of least privilege.

## 8. Real-World Example
In a standard OSCP machine scenario, an SMB share called `\10.10.10.50ackups` permitted anonymous read access. Inside was an archive containing an old `id_rsa` private key and a `database.php` file containing MySQL root credentials.

## 9. Practical Lab Exercise
- **Objective**: Enumerate and download files from an anonymous SMB share.
- **Procedure**:
  1. Scan SMB using `netexec`:
     ```bash
     nxc smb <target_ip> -u '' -p '' --shares
     ```
  2. Connect to an accessible share:
     ```bash
     smbclient // <target_ip>/sharename -N
     ```
  3. Recursively download files:
     ```bash
     mask ""
     recurse ON
     prompt OFF
     mget *
     ```

## 10. Common Mistakes
- Assuming port 445 requires credentials without testing null and guest sessions.
- Overlooking subdirectories inside large SMB shares.

## 11. Related Concepts
- [Common TCP & UDP Ports](03-tcp-udp-ports.md)
- [SMB Service Enumeration](../04-enumeration/04-smb-enumeration.md)
- [AD Lateral Movement Techniques](../09-active-directory/08-lateral-movement.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
SMB is present on virtually every Windows standalone machine and throughout the Active Directory set.
### Where does it appear during enumeration?
Ports 139 and 445.
### How could it become part of an attack path?
Finding credentials on shares, relaying NTLM hashes, or achieving remote execution via `psexec`.
### Which later OSCP topic depends on it?
Windows host enumeration, credential harvesting, and Active Directory lateral movement.

## 13. Key Takeaways
- Always test null and guest sessions on port 445.
- Note whether SMB signing is required or disabled.

## 14. Knowledge Check
1. What is the difference between a null session and a guest session on SMB?
2. What security risk exists when SMB signing is disabled?

## Sources
- Microsoft Docs: Server Message Block (SMB) Overview.
- NetExec Documentation.
