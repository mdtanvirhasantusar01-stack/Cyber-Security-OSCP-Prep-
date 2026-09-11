# Windows Operating System Fundamentals

> **Difficulty:** Beginner  
> **Prerequisites:** [00-foundations/01-information-security.md](../00-foundations/01-information-security.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Essential for navigating Windows standalone targets and domain-joined machines)

---

## Learning Objectives
- [ ] Understand the Windows architecture model (User Mode vs. Kernel Mode, Subsystems).
- [ ] Differentiate between the local administrative security model (`Administrator`, `SYSTEM`) and standard user accounts.
- [ ] Understand the NTFS filesystem structure, drive letters, and system folders (`C:\Windows`, `C:\Program Files`, `C:\Users`).
- [ ] Navigate Windows command-line environments (`cmd.exe` and PowerShell).

---

## 1. What Is It?
Microsoft Windows is an operating system architecture based on a hybrid kernel design. In enterprise cybersecurity and penetration testing, Windows represents the dominant platform for corporate endpoints, domain controllers, and line-of-business applications.

## 2. Why Does It Matter?
The majority of the OSCP+ exam points involve Windows: at least 1 or 2 standalone machines and the entire 40-point Active Directory network set. Understanding Windows architecture, user privileges, file paths, and administrative execution boundaries is mandatory to achieve passing marks.

## 3. How Does It Work?
### Windows Architecture Overview
```text
[ User Mode ]
  ├── User Applications (cmd.exe, powershell.exe, custom software)
  ├── Subsystems & APIs (Win32 API, Native NT API)
  └── Windows Services & LSASS (Local Security Authority Subsystem Service)
─────────────────────── System Call Interface (Syscalls) ───────────────────────
[ Kernel Mode ]
  ├── Executive Services (Memory Manager, Security Reference Monitor)
  ├── Windows Microkernel
  ├── Hardware Abstraction Layer (HAL)
  └── Device Drivers
```
### Security Contexts
- **`NT AUTHORITY\SYSTEM`**: The most powerful local account on a Windows machine; has unrestricted access to local system resources, the registry, and processes. Equivalent to `root` on Linux.
- **`Administrator` (RID 500)**: The built-in local administrator account; runs with administrative rights, but is subject to User Account Control (UAC) filtering in interactive sessions.
- **Standard Users**: Subject to restricted NTFS access control lists and integrity levels.

## 4. Technical Deep Dive
### Filesystem Structure & Hidden Streams
- `C:\Windows\System32`: Core system binaries, drivers, and DLLs.
- `C:\Program Files` and `C:\Program Files (x86)`: Installed software (frequent site of unquoted service paths and weak folder permissions).
- `C:\Users\<Username>`: User profiles containing Desktop, Documents, Downloads, AppData, and PowerShell history.
- `C:\Windows\Temp` and `C:\Users\<User>\AppData\Local\Temp`: World-writable temporary staging directories.

### Case Insensitivity & Path Formatting
Unlike Linux, Windows paths use backslashes (`\`) and are case-insensitive. In command prompts, paths containing spaces must be enclosed in quotation marks:
```cmd
cd "C:\Program Files\Custom Service"
```

## 5. Enumeration Perspective
Upon gaining an initial Windows shell:
```cmd
whoami /all                  :: Current user, SID, groups, and privileges
systeminfo                   :: OS version, architecture (x64), hotfixes
hostname                     :: Computer name
net users                    :: List local user accounts
net localgroup administrators:: List members of local admin group
```

## 6. Attack Perspective
Testers look for weak permissions on application directories in `C:\Program Files` or writable paths referenced by privileged services, allowing binary replacement or DLL hijacking.

## 7. Defensive Perspective
Enterprise defenders employ Windows Defender, AppLocker, and Device Guard (Application Control) to block unauthorized executables, and enforce NTFS permissions based on the principle of least privilege.

## 8. Real-World Example
A penetration tester obtained a web shell executing as `iis apppool\defaultapppool`. Navigating to `C:\Users\` was blocked, but enumerating `C:\inetpub\wwwroot\` revealed `web.config`, which contained hardcoded credentials for a local administrator.

## 9. Practical Lab Exercise
- **Objective**: Explore Windows basic system information and user contexts.
- **Procedure**:
  1. Open `cmd.exe` on a Windows VM.
  2. Inspect the current security context:
     ```cmd
     whoami /priv
     ```
  3. Query installed patches:
     ```cmd
     wmic qfe get HotFixID,Description,InstalledOn
     ```

## 10. Common Mistakes
- Confusing the local `Administrator` account with `NT AUTHORITY\SYSTEM`.
- Forgetting to quote file paths containing spaces in command-line arguments.

## 11. Related Concepts
- [Windows Users, Groups & Tokens](02-users-groups.md)
- [Windows Services & Registry](03-services.md)
- [PowerShell for Pentesters](04-powershell.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To navigate Windows targets and orient within newly compromised shells.
### Where does it appear during enumeration?
Immediately upon landing in a Windows shell (`cmd.exe` or PowerShell).
### How could it become part of an attack path?
Identifying Windows version, installed software, and hotfix status to locate unpatched vulnerabilities.
### Which later OSCP topic depends on it?
Windows privilege escalation and Active Directory exploitation.

## 13. Key Takeaways
- `SYSTEM` is the ultimate local privilege target on Windows.
- Standard paths include `C:\Windows\System32` and `C:\Program Files`.
- Always inspect `whoami /all` upon gaining access.

## 14. Knowledge Check
1. What is the fundamental difference between `Administrator` and `NT AUTHORITY\SYSTEM`?
2. Where are temporary writable folders located in Windows?

## Sources
- Windows Internals, Part 1 (Mark Russinovich).
- Microsoft Docs: Windows Security Architecture.
