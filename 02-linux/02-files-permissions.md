# Linux Filesystem & Permissions

> **Difficulty:** Beginner  
> **Prerequisites:** [01 - Linux Operating System Fundamentals](01-linux-fundamentals.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Permissions, SUID bits, and capabilities are the most frequent Linux privilege escalation vectors)

---

## Learning Objectives
- [ ] Understand POSIX permissions: read (4), write (2), execute (1), and octal representation.
- [ ] Analyze special permission bits: SUID (4000), SGID (2000), and Sticky Bit (1000).
- [ ] Master Linux File Capabilities (`getcap`, `setcap`) as an alternative to SUID.
- [ ] Identify security vulnerabilities arising from weak permissions on critical files.

---

## 1. What Is It?
Linux permissions govern which users and processes can read, modify, or execute files and directories. Permissions are assigned across three categories: Owner (User), Group, and Others. In addition to standard rwx bits, Linux supports special attributes: **SUID** (Set User ID), **SGID** (Set Group ID), and **Linux Capabilities**.

## 2. Why Does It Matter?
Incorrect permissions represent one of the most common Linux privilege escalation vectors on the OSCP+ exam. A file owned by root that has the SUID bit set executes with root privileges regardless of who runs it; if that binary can be coerced into spawning a shell or reading arbitrary files, instant root access is achieved.

## 3. How Does It Work?
### Permission Layout
```text
- rws r-x r-x   1  root  root  12345  Sep 11 12:00  /usr/bin/passwd
│ └──┬──┘ └──┬──┘ └──┬──┘
│    │       │       └─ Others: Read, Execute
│    │       └───────── Group: Read, Execute
│    └───────────────── Owner: Read, Write, SUID enabled (s instead of x)
└─ File Type (- = file, d = directory, l = symlink)
```
- **Read (`r`, 4)**: View file contents or list directory files.
- **Write (`w`, 2)**: Modify file contents or create/delete files inside directory.
- **Execute (`x`, 1)**: Execute file as binary/script or traverse directory (`cd`).
- **SUID (`s`, 4000)**: File runs with the privileges of the file *owner*.
- **SGID (`s`, 2000)**: File runs with the privileges of the file *group*; new files inherit directory group.
- **Sticky Bit (`t`, 1000)**: On a directory (like `/tmp`), files can only be deleted by their owner or root.

## 4. Technical Deep Dive
### Linux Capabilities
To avoid granting full root privileges through SUID, modern Linux systems use fine-grained **Linux Capabilities** (defined in `capabilities(7)`):
- `cap_setuid`: Allows a process to arbitrary alter its UID (e.g., set UID to 0 / root).
- `cap_dac_read_search`: Bypasses file read permission checks (allows reading `/etc/shadow`).
- `cap_dac_override`: Bypasses file read, write, and execute checks.
- `cap_sys_admin`: Broad administrative power (can mount filesystems, load drivers).

```bash
# Enumerate all files with capabilities
getcap -r / 2>/dev/null
```

If `/usr/bin/python3` has `cap_setuid+ep`, any user can escalate to root:
```bash
/usr/bin/python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

### SUID Enumeration
```bash
# Find all SUID binaries on the system
find / -perm -u=s -type f 2>/dev/null
```

Compare discovered SUID binaries against [GTFOBins](https://gtfobins.github.io/) to identify known breakout techniques.

## 5. Enumeration Perspective
Look for:
1. SUID binaries in non-standard paths (`/opt`, `/home`, `/usr/local/bin`).
2. SUID binaries with custom names.
3. Linux capabilities attached to scripting interpreters (python, perl, ruby) or utilities (tar, vim).
4. World-writable critical files (`/etc/passwd`, `/etc/shadow`, `/etc/crontab`).

## 6. Attack Perspective
- **Writable `/etc/passwd`**: If `/etc/passwd` is writable, generate a password hash and append a new root user:
  ```bash
  openssl passwd -1 -salt newpass password123
  # Append: newroot:$1$newpass$abcdef123456:0:0:root:/root:/bin/bash
  ```
- **SUID Exploitation**: If a standard binary (e.g., `find`, `nmap`, `vim`, `bash`) has SUID set, consult GTFOBins for the exact breakout syntax:
  ```bash
  /usr/bin/find . -exec /bin/sh -p \; -quit
  ```

## 7. Defensive Perspective
Audit SUID binaries periodically. Strip SUID bits from binaries that do not strictly require them (`chmod u-s <binary>`). Ensure system files (`/etc/passwd`, `/etc/shadow`) are strictly owned by root with `644` and `600` permissions respectively.

## 8. Real-World Example
In an OSCP target, an administrator granted `cap_setuid+ep` to `/usr/bin/perl` for a custom monitoring script. Running a one-line Perl command: `perl -e 'use POSIX qw(setuid); POSIX::setuid(0); exec "/bin/sh";'` provided an immediate root shell.

## 9. Practical Lab Exercise
- **Objective**: Discover and exploit an SUID binary.
- **Procedure**:
  1. On your Linux VM, locate all SUID binaries:
     ```bash
     find / -perm -4000 -type f 2>/dev/null
     ```
  2. Locate an exploitable SUID candidate (e.g., a test copy of `cp` with SUID).
  3. Use `cp` to overwrite `/etc/passwd` with a crafted root entry.

## 10. Common Mistakes
- Confusing file permissions with directory permissions (directory write permission allows deleting any file within that directory unless sticky bit is set).
- Forgetting to check `getcap -r / 2>/dev/null` alongside SUID searches.

## 11. Related Concepts
- [Linux Users, Groups & Authentication](03-users-groups.md)
- [Linux Privilege Escalation Techniques](06-linux-privesc.md)
- [Privilege Escalation Quick Reference](../15-cheatsheets/privesc.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
SUID binaries and file capabilities are among the top 3 most common Linux privilege escalation vectors in the exam.
### Where does it appear during enumeration?
Local enumeration scripts (LinPEAS) and manual `find` commands.
### How could it become part of an attack path?
Direct execution of an SUID binary or capability-enabled interpreter spawns a root shell.
### Which later OSCP topic depends on it?
Linux privilege escalation playbooks and cheatsheets.

## 13. Key Takeaways
- SUID (`4000`) executes binary as the owner (root).
- Capabilities grant specific slices of root privileges without full SUID.
- GTFOBins is the authoritative index for Unix binary breakout syntax.

## 14. Knowledge Check
1. What command enumerates all files possessing Linux capabilities across the filesystem?
2. If `/usr/bin/find` has the SUID bit set, how can a root shell be spawned?

## Sources
- POSIX IEEE Std 1003.1-2017: File Permissions.
- Linux Programmer's Manual: `capabilities(7)`.
- GTFOBins (gtfobins.github.io).
