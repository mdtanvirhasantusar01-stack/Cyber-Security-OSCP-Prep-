# Linux Host Enumeration Methodology

> **Difficulty:** Intermediate  
> **Prerequisites:** [02-linux/05-linux-enumeration.md](../02-linux/05-linux-enumeration.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (Methodological execution of local Linux enumeration for privilege escalation)

---

## Learning Objectives
- [ ] Standardize the step-by-step methodology for interrogating newly compromised Linux shells.
- [ ] Systematically audit SUID binaries, capabilities, sudo privileges, and cron jobs.
- [ ] Hunt for stored passwords, private keys, database connection strings, and history logs.
- [ ] Evaluate automated script output (LinPEAS) against manual confirmation checks.

---

## 1. What Is It?
Linux host enumeration methodology is the disciplined, structured process of gathering system data after establishing low-privilege shell access. It provides the empirical evidence required to validate local privilege escalation vectors.

## 2. Why Does It Matter?
Gaining an initial shell as `www-data` is only half the battle. Without a reliable host enumeration methodology, testers overlook easy privilege escalation vectors (e.g., misconfigured sudo rules or cleartext passwords in web roots) and waste hours on fruitless rabbit holes.

## 3. How Does It Work?
### The 6-Stage Linux Local Enumeration Workflow
```text
Stage 1: Identity & Privileges   ──> whoami, id, sudo -l, groups
Stage 2: Environment & History   ──> env, PATH, .bash_history, user home dirs
Stage 3: Running Processes & Net ──> ps aux, ss -tuln, internal services
Stage 4: Periodic Tasks & Units  ──> /etc/crontab, /etc/cron.*, systemd timers
Stage 5: Permissions & Binaries  ──> find SUID (4000), getcap, writable /etc/passwd
Stage 6: Automated Verification  ──> LinPEAS execution & manual lead confirmation
```

## 4. Technical Deep Dive
### Manual Command Execution Sequence
Execute these commands in order upon landing in a Linux shell:
```bash
# Stage 1
whoami && id
sudo -l

# Stage 2
env
echo $PATH
cat ~/.bash_history
ls -la /home/

# Stage 3
ps aux | grep -v "\["
ss -tuln

# Stage 4
cat /etc/crontab
ls -la /etc/cron.d/

# Stage 5
find / -perm -u=s -type f 2>/dev/null
getcap -r / 2>/dev/null
ls -la /etc/passwd /etc/shadow

# Stage 6
grep -r -i "password" /var/www/html/ 2>/dev/null | head -n 30
```

## 5. Enumeration Perspective
When analyzing output, classify leads into:
1. **Immediate Wins**: Sudo NOPASSWD binaries, writable `/etc/passwd`.
2. **High-Probability Leads**: Unusual SUID binaries in `/opt` or `/usr/local/bin`, root cron scripts.
3. **Investigation Leads**: Credentials in database config files, internal-only listening ports.

## 6. Attack Perspective
Host enumeration transforms low-privilege shells into root compromises. A password found in `/var/www/html/wp-config.php` should immediately be tested against local users discovered in `/etc/passwd` and against `sudo -l`.

## 7. Defensive Perspective
Harden systems using CIS Benchmarks: enforce strict `umask` defaults, restrict `/etc/cron*` permissions, disable shell history on service accounts, and implement AppArmor / SELinux profiles.

## 8. Real-World Example
On an exam target, running Stage 1 (`sudo -l`) showed:
```text
(ALL) NOPASSWD: /usr/bin/python3 /opt/cleanup.py
```
Checking Stage 5 permissions revealed `/opt/cleanup.py` was writable by `www-data`. Replacing the script contents with `import os; os.system('/bin/bash')` and running `sudo python3 /opt/cleanup.py` gave immediate root access.

## 9. Practical Lab Exercise
- **Objective**: Execute the 6-stage Linux enumeration workflow on a target shell.
- **Procedure**:
  1. Obtain a low-privilege shell on a lab VM.
  2. Execute Stages 1 through 5 manually.
  3. Document every lead in your notes before running LinPEAS.

## 10. Common Mistakes
- Running LinPEAS immediately without running `sudo -l` or checking `id`.
- Forgetting to check `ss -tuln` for internal databases or services.

## 11. Related Concepts
- [02-linux/05-linux-enumeration.md](../02-linux/05-linux-enumeration.md)
- [02-linux/06-linux-privesc.md](../02-linux/06-linux-privesc.md)
- [Linux Commands & PrivEsc Cheat Sheet](../15-cheatsheets/linux.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To systematically discover the privilege escalation vector on Linux standalone machines.
### Where does it appear during enumeration?
Immediately upon landing in a Linux reverse shell.
### How could it become part of an attack path?
Finding sudo rules, SUID binaries, or cron jobs that yield root access.
### Which later OSCP topic depends on it?
Linux privilege escalation playbooks.

## 13. Key Takeaways
- Follow the 6-stage workflow methodically.
- Always check `sudo -l` and internal ports (`ss -tuln`) first.

## 14. Knowledge Check
1. What command identifies all internal TCP ports listening on a Linux machine?
2. Why is credential reuse an essential test after finding database passwords in web configs?

## Sources
- OffSec PEN-200 Linux Enumeration.
- LinPEAS (github.com/carlospolop/PEASS-ng).
