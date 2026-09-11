# Windows Users, Groups & Tokens

> **Difficulty:** Intermediate  
> **Prerequisites:** [01 - Windows Operating System Fundamentals](01-windows-fundamentals.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Tokens and integrity levels govern Windows access control, impersonation, and UAC)

---

## Learning Objectives
- [ ] Understand Windows Access Tokens: Primary tokens, Impersonation tokens, and token stealing.
- [ ] Master Mandatory Integrity Control (MIC) and Integrity Levels (Low, Medium, High, System).
- [ ] Understand User Account Control (UAC) mechanics and elevation prompts.
- [ ] Identify high-privilege token rights (`SeImpersonatePrivilege`, `SeBackupPrivilege`).

---

## 1. What Is It?
Windows access control relies on **Access Tokens** to identify the security context of a process or thread. When a user logs in, Windows generates an access token containing the user's Security Identifier (SID), group SIDs, assigned privileges, and an Integrity Level. Every process spawned by that user inherits a copy of this token.

## 2. Why Does It Matter?
In Windows penetration testing, privilege escalation frequently involves token manipulation: either exploiting special privileges assigned to a token (such as `SeImpersonatePrivilege`) or bypassing UAC to elevate a medium-integrity token to high integrity.

## 3. How Does It Work?
### Mandatory Integrity Control (MIC) Levels
```text
Untrusted       (Restricted sandboxes / AppContainers)
     ↓
Low             (Web browsers, restricted network processes)
     ↓
Medium          (Standard interactive user processes)
     ↓
High            (Elevated administrator processes - UAC approved)
     ↓
System          (Operating system core, services, drivers)
```
- **The "No-Write-Up" Rule**: A process running at Medium integrity cannot modify or inject code into a process running at High or System integrity, even if both processes are owned by the same administrative user account.

### User Account Control (UAC)
When an administrator logs on, Windows issues **two tokens**:
1. A **Filtered Token** (Medium integrity, administrative groups disabled) for everyday tasks.
2. An **Elevated Token** (High integrity, full admin rights) invoked only when an application requests elevation (`Run as administrator`) and receives UAC consent.

## 4. Technical Deep Dive
### Token Privileges of Interest for Pentesters
Running `whoami /priv` displays token privileges. Key privileges include:
- **`SeImpersonatePrivilege`**: Allows a process to impersonate any client for which it has a handle. Present in service accounts (e.g., `iis apppool`, `LOCAL SERVICE`, `NETWORK SERVICE`). Exploitable via the "Potato" family (GodPotato, SweetPotato, PrintSpoofer) to achieve instant `SYSTEM` code execution.
- **`SeAssignPrimaryTokenPrivilege`**: Similar to impersonation; allows assigning tokens to child processes.
- **`SeBackupPrivilege`**: Bypasses all file read access control lists; allows reading the SAM, SYSTEM, and NTDS.dit registry hives to extract password hashes.
- **`SeRestorePrivilege`**: Bypasses all file write access control lists; allows overwriting any system binary or DLL.
- **`SeDebugPrivilege`**: Allows attaching to and reading memory of any running process, including LSASS (extracting cleartext credentials and tickets via Mimikatz).

### Impersonation vs. Primary Tokens
- **Primary Token**: Assigned to a process upon creation; represents the process's default security identity.
- **Impersonation Token**: Assigned to a thread temporarily, allowing a server process (like a web server) to act on behalf of a connecting client.

## 5. Enumeration Perspective
Always run `whoami /all` immediately:
```cmd
whoami /all
```
Look for:
1. Is `SeImpersonatePrivilege` enabled? (Immediate potato exploit path).
2. Is the user in local `Administrators`, but the token integrity is Medium? (UAC bypass candidate).

## 6. Attack Perspective
- **Potato Exploits (`SeImpersonatePrivilege`)**: Trick a `SYSTEM` process (via RPC/COM) into connecting to a rogue named pipe created by the attacker, capture the `SYSTEM` impersonation token, and spawn a `SYSTEM` shell.
- **UAC Bypass**: Execute a trusted auto-elevating Windows binary (e.g., `fodhelper.exe`, `computerdefaults.exe`) that executes commands defined in the current user's registry hive (`HKCU:\Software\Classes\ms-settings\Shell\Open\command`).

## 7. Defensive Perspective
Disable administrative rights for standard end-users. Set UAC slider to "Always Notify". Ensure service accounts running web applications do not possess unnecessary privileges.

## 8. Real-World Example
A tester gained initial access via an ASP.NET file upload vulnerability, resulting in a shell as `iis apppool\web`. Running `whoami /priv` revealed `SeImpersonatePrivilege Enabled`. Running `PrintSpoofer.exe -i -c cmd.exe` immediately escalated the shell to `NT AUTHORITY\SYSTEM`.

## 9. Practical Lab Exercise
- **Objective**: Inspect token privileges and test for impersonation capabilities.
- **Procedure**:
  1. In a Windows lab shell, run:
     ```cmd
     whoami /priv
     ```
  2. Identify whether `SeImpersonatePrivilege` or `SeDebugPrivilege` is listed.
  3. Query current token integrity level using PowerShell:
     ```powershell
     [System.Security.Principal.WindowsIdentity]::GetCurrent().Owner
     ```

## 10. Common Mistakes
- Having administrative credentials but running tools in a Medium integrity shell without bypassing UAC, causing privileged operations to fail.
- Assuming `SeImpersonatePrivilege` can only be abused via Metasploit (standalone executables like `PrintSpoofer` or `GodPotato` are permitted on the OSCP exam).

## 11. Related Concepts
- [Windows Services & Registry](03-services.md)
- [Windows Privilege Escalation Techniques](06-windows-privesc.md)
- [Privilege Escalation Quick Reference](../15-cheatsheets/privesc.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
`SeImpersonatePrivilege` is one of the most common escalation paths on Windows web servers.
### Where does it appear during enumeration?
`whoami /priv` output.
### How could it become part of an attack path?
Spawning a `SYSTEM` shell via token impersonation or bypassing UAC.
### Which later OSCP topic depends on it?
Windows privilege escalation and credential harvesting from LSASS.

## 13. Key Takeaways
- `whoami /priv` reveals critical privilege escalation opportunities (`SeImpersonatePrivilege`).
- UAC enforces a Medium integrity boundary even for administrative users.

## 14. Knowledge Check
1. What does `SeImpersonatePrivilege` allow an attacker to achieve?
2. Why does an administrative user still require UAC elevation?

## Sources
- Microsoft Docs: Access Tokens and Security Contexts.
- Windows Internals: Mandatory Integrity Control (MIC).
