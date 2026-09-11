# Linux Operating System Fundamentals

> **Difficulty:** Beginner  
> **Prerequisites:** [00-foundations/01-information-security.md](../00-foundations/01-information-security.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (Essential for navigating compromised Linux targets, executing payloads, and system triage)

---

## Learning Objectives
- [ ] Understand the Linux Filesystem Hierarchy Standard (FHS) and key directories (`/etc`, `/var`, `/opt`, `/tmp`, `/dev/shm`).
- [ ] Master basic shell interaction, command chaining, and I/O redirection.
- [ ] Identify critical system configuration files and sensitive data repositories.

---

## 1. What Is It?
Linux is a Unix-like, open-source operating system kernel that powers the vast majority of web servers, cloud infrastructure, and penetration testing distributions (Kali Linux). For penetration testers, Linux mastery entails navigating the filesystem, interacting with processes, modifying environment parameters, and manipulating file descriptors.

## 2. Why Does It Matter?
Roughly half of all standalone targets on the OSCP+ exam run Linux. Once an initial foothold is established, your shell provides direct access to the Linux filesystem. Knowing where applications store configuration files, where logs are written, and which directories are writable is essential to advancing the attack chain.

## 3. How Does It Work?
### The Linux Filesystem Hierarchy (FHS)
```text
/ (Root)
├── etc/          # System-wide configuration files (/etc/passwd, /etc/shadow, /etc/crontab)
├── var/          # Variable data: logs (/var/log), web roots (/var/www/html), mail spool
├── opt/          # Optional third-party software and custom administrative applications
├── home/         # User home directories (/home/user/.ssh/id_rsa, .bash_history)
├── root/         # Superuser home directory
├── tmp/          # Temporary files (world-writable, sticky bit enabled)
└── dev/shm/      # Shared memory RAM disk (world-writable, in-memory execution)
```

## 4. Technical Deep Dive
### Command Chaining & Redirection
- `;`: Sequential execution (`command1 ; command2`).
- `&&`: Logical AND; executes right-hand command only if left succeeds.
- `||`: Logical OR; executes right-hand command only if left fails.
- `|`: Pipe; passes stdout of command1 to stdin of command2.
- `>`, `>>`: Output redirection (overwrite vs. append).
- `2>&1`: Redirects stderr (file descriptor 2) to stdout (file descriptor 1).
- `/dev/null`: Special bit-bucket file discarding all data written to it.

```bash
# Silence errors during discovery
find / -name "*.conf" 2>/dev/null
```

### In-Memory File Execution
World-writable directories with execution permissions are critical for dropping payloads:
- `/tmp`: Standard location, but may be mounted with `noexec` on hardened systems.
- `/dev/shm`: Shared memory tmpfs filesystem; writes directly to RAM, frequently bypassing disk logging and `noexec` restrictions.

## 5. Enumeration Perspective
Immediately upon landing on a Linux target:
```bash
uname -a            # Kernel version and architecture (x86_64 vs i686)
cat /etc/os-release # OS distribution (Debian, Ubuntu, CentOS, Alpine)
df -h               # Mounted filesystems and free space
mount               # Check for noexec, nosuid on /tmp
```

## 6. Attack Perspective
Attackers utilize world-writable directories (`/tmp`, `/dev/shm`) to stage enumeration scripts (LinPEAS), compiled exploit binaries, and reverse shell utilities without needing root privileges.

## 7. Defensive Perspective
System administrators harden Linux systems by mounting `/tmp` with `noexec,nosuid,nodev` flags in `/etc/fstab`, preventing users from executing binaries placed in temporary folders.

## 8. Real-World Example
In a CTF target, `/tmp` was mounted `noexec`, preventing LinPEAS from running. Navigating to `/dev/shm`, which was mounted with standard read/write/execute permissions, allowed immediate script execution.

## 9. Practical Lab Exercise
- **Objective**: Explore the Linux filesystem and manipulate file descriptors.
- **Procedure**:
  1. On your Kali machine, search for all `.conf` files in `/etc` without error output:
     ```bash
     find /etc -type f -name "*.conf" 2>/dev/null | grep -i "pass"
     ```
  2. Verify writable space in `/dev/shm`:
     ```bash
     touch /dev/shm/test.txt && ls -la /dev/shm/test.txt && rm /dev/shm/test.txt
     ```

## 10. Common Mistakes
- Staging files in directories that require root privileges instead of `/tmp` or `/dev/shm`.
- Not redirecting `stderr` to `/dev/null` during `find` searches, cluttering output with thousands of "Permission denied" errors.

## 11. Related Concepts
- [Linux Filesystem & Permissions](02-files-permissions.md)
- [Linux Users, Groups & Authentication](03-users-groups.md)
- [Linux Host Enumeration](05-linux-enumeration.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To navigate, stage payloads, and explore compromised Linux targets efficiently.
### Where does it appear during enumeration?
Immediately after gaining low-privilege initial access.
### How could it become part of an attack path?
Finding world-writable execution paths or sensitive configurations.
### Which later OSCP topic depends on it?
Linux host enumeration and privilege escalation.

## 13. Key Takeaways
- Use `/tmp` or `/dev/shm` for staging tools and payloads.
- Filter `find` command noise using `2>/dev/null`.

## 14. Knowledge Check
1. Why is `/dev/shm` frequently preferred over `/tmp` for payload staging?
2. What does the expression `2>&1` accomplish in bash?

## Sources
- Filesystem Hierarchy Standard (FHS 3.0).
- GNU Bash Reference Manual.
