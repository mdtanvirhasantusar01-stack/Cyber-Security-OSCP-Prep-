# Windows Host Enumeration Methodology

> **Difficulty:** Intermediate  
> **Prerequisites:** [03-windows/05-windows-enumeration.md](../03-windows/05-windows-enumeration.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (Methodological execution of local Windows enumeration for privilege escalation)

---

## Learning Objectives
- [ ] Standardize the step-by-step methodology for interrogating newly compromised Windows shells.
- [ ] Audit user tokens, administrative privileges, and service permissions.
- [ ] Identify unquoted service paths, weak service configurations, and AlwaysInstallElevated settings.
- [ ] Hunt for stored passwords in unattended setup files, registry keys, and PowerShell history.
- [ ] Balance automated scripts (WinPEAS) with manual command verification.

---

## 1. What Is It?
Windows host enumeration methodology is the structured procedure of auditing a compromised Windows host to identify configuration flaws, insecure permissions, unquoted paths, token privileges, and stored credentials that lead to `SYSTEM` compromise.

## 2. Why Does It Matter?
Windows targets feature layered security models (ACLs, tokens, registry hives, UAC). Without a systematic methodology, testers drown in command output or miss critical privilege escalation paths like token impersonation or unquoted service paths.

## 3. How Does It Work?
### The 6-Stage Windows Local Enumeration Workflow
```text
Stage 1: Identity & Privileges   ──> whoami /all, whoami /priv, net user
Stage 2: Environment & History   ──> ConsoleHost_history.txt, env, systeminfo
Stage 3: Services & Tasks        ──> wmic service, unquoted paths, schtasks
Stage 4: Network & Connections   ──> netstat -ano, ipconfig, arp -a
Stage 5: Credentials & Registry  ──> Unattend.xml, web.config, AlwaysInstallElevated
Stage 6: Automated Verification  ──> WinPEAS execution & manual lead confirmation
```

## 4. Technical Deep Dive
### Manual Command Execution Sequence
Execute these commands in order upon landing in a Windows shell (`cmd.exe` or PowerShell):
```cmd
:: Stage 1
whoami /all
whoami /priv

:: Stage 2
systeminfo
type %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

:: Stage 3
wmic service get name,displayname,pathname,startmode | findstr /i "Auto" | findstr /i /v "C:\Windows\"
schtasks /query /fo LIST /v | findstr /i "TaskToRun"

:: Stage 4
netstat -ano | findstr /i "LISTENING"
ipconfig /all

:: Stage 5
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
type C:\Windows\Panther\Unattend.xml
type C:\Windows\Panther\Unattended.xml

:: Stage 6 (Deploy automated helper)
winpeas.exe quiet cmd
```

## 5. Enumeration Perspective
Analyze findings:
- If `SeImpersonatePrivilege` is enabled → Execute a Potato exploit (`PrintSpoofer`, `GodPotato`).
- If an unquoted service path exists in an auto-starting service → Check write permissions with `icacls`.
- If credentials appear in `ConsoleHost_history.txt` → Test with `netexec` or `Evil-WinRM`.

## 6. Attack Perspective
Windows host enumeration bridges low-privilege initial access to full domain takeover. Stored credentials found on a member workstation often grant access to the Active Directory Domain Controller.

## 7. Defensive Perspective
Enforce least privilege. Remove cleartext passwords from setup files and scripts. Disable `AlwaysInstallElevated`. Use LAPS to randomize local administrator passwords across all enterprise endpoints.

## 8. Real-World Example
On an exam target running as `LOCAL SERVICE`, checking `whoami /priv` revealed `SeImpersonatePrivilege`. Deploying `PrintSpoofer.exe -i -c cmd.exe` returned a shell running as `NT AUTHORITY\SYSTEM` in 2 seconds.

## 9. Practical Lab Exercise
- **Objective**: Execute the 6-stage Windows enumeration workflow on a lab machine.
- **Procedure**:
  1. Establish a shell on a Windows VM.
  2. Execute Stages 1 through 5 manually.
  3. Record all discovered service paths, privileges, and credentials in your study log.

## 10. Common Mistakes
- Forgetting to check `whoami /priv` and missing `SeImpersonatePrivilege`.
- Not checking `Panther\Unattend.xml` or PowerShell history for passwords.

## 11. Related Concepts
- [03-windows/05-windows-enumeration.md](../03-windows/05-windows-enumeration.md)
- [03-windows/06-windows-privesc.md](../03-windows/06-windows-privesc.md)
- [Windows & PowerShell Cheat Sheet](../15-cheatsheets/windows.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To methodically discover the local privilege escalation path to `SYSTEM` on Windows exam machines.
### Where does it appear during enumeration?
Immediately upon landing in a Windows shell.
### How could it become part of an attack path?
Uncovering token privileges, unquoted service paths, or stored administrative credentials.
### Which later OSCP topic depends on it?
Windows privilege escalation and Active Directory lateral movement.

## 13. Key Takeaways
- Follow the 6-stage Windows enumeration workflow.
- Always check `whoami /priv` and `Panther\Unattend.xml`.

## 14. Knowledge Check
1. If `whoami /priv` displays `SeImpersonatePrivilege Enabled`, what exploit family should be evaluated?
2. What registry values must be set for `AlwaysInstallElevated` to be vulnerable?

## Sources
- OffSec PEN-200 Windows Host Enumeration.
- WinPEAS (github.com/carlospolop/PEASS-ng).
