# Lateral Movement Techniques in Active Directory

**Difficulty**: Advanced  
**Prerequisites**: [Active Directory Fundamentals](01-ad-fundamentals.md), [Authentication & Access Control](../03-windows/02-users-groups.md), [Reverse Shells](../06-exploitation/03-reverse-shells.md)  
**Estimated Study Time**: 3.5 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, absolutely mandatory for moving from the initial client foothold to the intermediate server and Domain Controller.
2. **What exam phase does this apply to?** Lateral movement and internal pivot execution.
3. **Typical point value / pass impact?** Direct requirement to compromise the 3-machine AD chain.
4. **Common exam failure modes?** Relying solely on PsExec when SMB write access is blocked, failing to test WinRM, or not knowing how to Pass-the-Hash over remote protocols.

---

## Learning Objectives
1. Compare lateral movement protocols: WinRM, WMI, SMB (PsExec), and RDP.
2. Execute remote command execution using Evil-WinRM, WMIexec, and SMBexec.
3. Master Pass-the-Hash (PtH) techniques to execute remote commands without knowing plaintext passwords.
4. Understand Pass-the-Ticket (PtT) and Overpass-the-Hash (Pass-the-Key) mechanics.

---

## 1. Conceptual Overview
Once an attacker compromises a host and extracts credentials (plaintext passwords, NTLM hashes, or Kerberos tickets), they must leverage these credentials to traverse the network toward their target. Lateral movement is the process of authenticating to and executing commands on adjacent endpoints using legitimate administrative management protocols.

```
+---------------+     1. Extract NTLM Hash     +--------------------+
| Client Host 1 | ---------------------------> | Admin: NTLM Hash   |
| (Foothold)    |                              +--------------------+
+---------------+                                        |
       |                                                 |
       | 2. Pass-the-Hash over WinRM (Port 5985)         |
       |    or WMI (Port 135)                            |
       v                                                 v
+--------------------+                         +--------------------+
| Client Host 2      |                         | Domain Controller  |
| (Database / Admin) | ----------------------> | (Final Objective)  |
+--------------------+   3. DCSync / Domain    +--------------------+
                            Dominance
```

## 2. Technical Deep-Dive & Protocol Comparison
* **WinRM (Windows Remote Management - Port 5985 HTTP / 5986 HTTPS)**:
  * Uses SOAP over HTTP. Native management interface for PowerShell Remoting.
  * Extremely clean; does not drop service executables to disk.
  * Standard tool: `evil-winrm`.
* **WMI / DCOM (Windows Management Instrumentation - Port 135 RPC + Dynamic High Ports)**:
  * Uses RPC to spawn processes under `Win32_Process.Create`.
  * Does not create Windows services; leaves fewer forensic artifacts than PsExec.
  * Standard tool: `wmiexec.py`.
* **SMB / Named Pipes (Port 445)**:
  * Uploads an executable to `ADMIN$` or `C$`, creates a Windows Service (`Service Control Manager`), starts the service to execute the payload, and deletes the service.
  * Highly monitored; easily flagged by modern EDR.
  * Standard tool: `psexec.py`, `smbexec.py`.

## 3. Hands-on Commands & Syntax
### Evil-WinRM (Preferred Lateral Movement Tool)
```bash
# Interactive shell using plaintext password
evil-winrm -i 192.168.50.71 -u 'Administrator' -p 'Password123!'

# Interactive shell using NTLM Hash (Pass-the-Hash)
evil-winrm -i 192.168.50.71 -u 'Administrator' -H 'aad3b435b51404eeaad3b435b51404ee:8846f7eaee8fb117ad06bdd830b7586c'
```

### Impacket Remote Execution Suite
```bash
# WMI Execution (Pass-the-Hash)
impacket-wmiexec -hashes :8846f7eaee8fb117ad06bdd830b7586c corp.local/Administrator@192.168.50.71

# SMBexec (Semi-interactive shell without dropping binary)
impacket-smbexec -hashes :8846f7eaee8fb117ad06bdd830b7586c corp.local/Administrator@192.168.50.71

# PsExec (Creates service - use only if others fail)
impacket-psexec -hashes :8846f7eaee8fb117ad06bdd830b7586c corp.local/Administrator@192.168.50.71
```

### Windows Native PowerShell Remoting
```powershell
# Establish remote interactive session
Enter-PSSession -ComputerName srv01.corp.local -Credential (Get-Credential)

# Execute command block on remote host
Invoke-Command -ComputerName srv01.corp.local -ScriptBlock { Get-Process; whoami }
```

## 4. Tool Walkthroughs & Options
* **Evil-WinRM Options**:
  * `-s /opt/scripts`: Auto-loads local PowerShell scripts into remote session memory.
  * `-e /opt/binaries`: Auto-executes local executables without copying them permanently.
  * `menu`: Built-in features (Bypass-401, Dll-Loader, Invoke-Binary).
* **CrackMapExec / NetExec**:
  * Execute commands across an entire subnet:
    `nxc smb 192.168.50.0/24 -u Administrator -H <HASH> -x "whoami"`

## 5. Step-by-Step Practical Workflow
1. Harvest credentials (passwords, NTLM hashes) from current compromised host.
2. Identify reachable endpoints via port scanning (5985, 135, 445).
3. Test credentials using NetExec (`nxc smb` and `nxc winrm`). Look for `(Pwn3d!)` indicator.
4. Establish remote interactive shell via `evil-winrm`.
5. Conduct local situational awareness on the new machine and repeat.

## 6. Common Pitfalls & Defense Evasion
* *UAC Remote Restrictions (`LocalAccountTokenFilterPolicy`)*: If connecting using a local (non-domain) account other than RID 500 (`Administrator`), Windows strips administrative tokens over the network, denying access even if the password is correct.
* *PsExec Service Failures*: Antivirus frequently deletes the `psexec` service binary immediately upon upload. Always try WinRM and WMI first.

## 7. Detection & Mitigation
* Event ID 4624: Logon Type 3 (Network Logon).
* Event ID 7045: A service was installed in the system (PsExec artifact).
* Event ID 4104: PowerShell Script Block Logging (captures WinRM commands).

## 8. Hardening & Best Practices
* Restrict lateral movement with Windows Defender Firewall rules (block inbound 445 and 5985 from peer workstations).
* Enable Local Administrator Password Solution (LAPS) to prevent shared local administrator passwords across workstations.

## 9. OSCP Exam Practical Tips & Time Management
* **Order of Preference for Shells**:
  1. WinRM (`evil-winrm`) -> Fast, stable, reliable PowerShell shell.
  2. WMI (`wmiexec.py`) -> Quiet, reliable, RPC-based.
  3. PsExec (`psexec.py`) -> Last resort due to AV alerts.

## 10. Exercises & Practice Scenarios
* Practice moving laterally between two Windows lab machines using Pass-the-Hash with both `evil-winrm` and `wmiexec.py`.

## 11. Real-World Penetration Testing Context
In commercial red teams, lateral movement must be executed silently without generating suspicious service creation logs that trigger SOC analyst escalation.

## 12. Edge Cases & Advanced Scenarios
* Lateral movement over DCOM (`MMC20.Application`, `ShellWindows`).
* RDP Session Hijacking (`tscon.exe`).
* > ⚠️ This topic requires additional research beyond raw source CS.txt.

## 13. Cheatsheet / Quick Reference Table
| Protocol | Port | Impacket / Kali Tool | Native Command |
| :--- | :--- | :--- | :--- |
| **WinRM** | 5985 / 5986 | `evil-winrm` | `Enter-PSSession` |
| **WMI** | 135 | `wmiexec.py` | `wmic /node:...` |
| **SMB** | 445 | `smbexec.py` / `psexec.py` | `sc.exe \\host create` |
| **RDP** | 3389 | `xfreerdp` | `mstsc.exe` |

## 14. Troubleshooting Flowchart
```
[Attempt Lateral Movement]
            |
    Is Port 5985 open?
    /                \
  [Yes]              [No]
   |                   |
evil-winrm        Is Port 135/445 open?
                  /                  \
                [Yes]                [No]
                 |                     |
             wmiexec.py         Firewall Blocked /
             psexec.py          Need Port Forward
```

---

## Sources & Further Reading
* [MITRE ATT&CK: Lateral Movement (TA0008)](https://attack.mitre.org/tactics/TA0008/)
* [Evil-WinRM GitHub Repository](https://github.com/Hackplayers/evil-winrm)
* [Microsoft WinRM Architecture & Security](https://learn.microsoft.com/en-us/windows/win32/winrm/about-windows-remote-management)
