# Linux Processes, Systemd & Services

> **Difficulty:** Intermediate  
> **Prerequisites:** [02 - Linux Filesystem & Permissions](02-files-permissions.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** High (Process enumeration reveals internal services, scheduled cron jobs, and background automation)

---

## Learning Objectives
- [ ] Enumerate running processes, process trees, and parent-child relationships (`ps`, `top`).
- [ ] Understand systemd service units, timers, and configuration files.
- [ ] Identify recurring scheduled tasks via `cron` and inspect crontab files.
- [ ] Monitor process execution in real-time using `pspy`.

---

## 1. What Is It?
Processes are running instances of programs in memory. On modern Linux distributions, `systemd` is the initial process (PID 1) responsible for bootstrapping user space and managing system services. In addition, `cron` runs scheduled background tasks at configured time intervals.

## 2. Why Does It Matter?
Initial network scans only reveal services listening on external interfaces. Process enumeration reveals internal background tasks, database connections listening exclusively on `127.0.0.1`, and privileged root scripts executed periodically by cron.

## 3. How Does It Work?
### Process Hierarchy
```text
systemd (PID 1)
├── sshd (PID 650) ──> sshd session (PID 1200) ──> bash (PID 1205)
├── cron (PID 680) ──> /bin/sh /opt/backup.sh (Executes every 5 mins as root)
└── apache2 (PID 720) ──> www-data worker (PID 850)
```
### Cron Job Configuration Files
- `/etc/crontab`: System-wide cron table.
- `/etc/cron.d/`: Directory containing package-specific cron jobs.
- `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/`.
- `/var/spool/cron/crontabs/`: Per-user crontabs.

## 4. Technical Deep Dive
### Cron Misconfigurations Leading to PrivEsc
1. **Writable Cron Scripts**: If `/etc/crontab` executes a script as root:
   ```text
   */5 * * * * root /opt/maintenance/cleanup.sh
   ```
   If `cleanup.sh` or its parent directory `/opt/maintenance/` is writable by regular users, modifying `cleanup.sh` to append a reverse shell will execute as root within 5 minutes.
2. **Relative Path Hijacking**: If crontab does not define an absolute path:
   ```text
   */5 * * * * root cleanup.sh
   ```
   And `PATH` includes a writable directory (e.g., `/usr/local/bin` or `/tmp`), placing a malicious `cleanup.sh` in that directory results in privileged execution.
3. **Wildcard Tar Injection**: If a root cron job runs `tar *` in a user-writable directory, creating files named `--checkpoint=1` and `--checkpoint-action=exec=sh shell.sh` tricks `tar` into executing arbitrary code.

### Monitoring Processes with `pspy`
Some cron jobs or automated scripts run so quickly that standard `ps aux` commands miss them. Using `pspy` (a command-line tool that snoops on processes via the `/proc` filesystem without requiring root) captures these fleeting executions.

## 5. Enumeration Perspective
```bash
# View running processes
ps aux
ps aux | grep root

# Inspect system crontab
cat /etc/crontab
ls -la /etc/cron.*

# Check active systemd timers
systemctl list-timers
```

## 6. Attack Perspective
- **Local Port Discovery**: Processes listening on `127.0.0.1` (e.g., MySQL on 3306, internal web admin on 8080) can be accessed locally or forwarded out via SSH local port forwarding.
- **Service Unit Exploitation**: If a `.service` file in `/etc/systemd/system/` is writable, alter `ExecStart=` to execute a reverse shell and restart the service (or wait for reboot).

## 7. Defensive Perspective
Ensure all scripts called by cron or systemd are owned by `root:root` with permissions `755` or `700`. Restrict write access to parent directories. Always specify absolute paths in crontabs and systemd unit files.

## 8. Real-World Example
A target had `/etc/crontab` executing `python3 /var/www/html/log_cleanup.py` every minute as root. The web directory `/var/www/html/` was writable by `www-data`. Modifying `log_cleanup.py` to spawn a reverse shell granted immediate root access 60 seconds later.

## 9. Practical Lab Exercise
- **Objective**: Enumerate cron jobs and inspect process trees.
- **Procedure**:
  1. Inspect the system crontab:
     ```bash
     cat /etc/crontab
     ```
  2. List user cron jobs:
     ```bash
     crontab -l
     ```
  3. Check internal listening ports using `ss`:
     ```bash
     ss -tuln
     ```
  4. Correlate internal ports with processes:
     ```bash
     ss -tulnp
     ```

## 10. Common Mistakes
- Looking only at `/etc/crontab` and missing jobs in `/etc/cron.d/` or systemd timers.
- Not checking permissions on the parent directory of a root script (if the parent directory is writable, an attacker can delete and replace the script even if the script itself is read-only).

## 11. Related Concepts
- [Linux Filesystem & Permissions](02-files-permissions.md)
- [Linux Privilege Escalation Techniques](06-linux-privesc.md)
- [Port Forwarding (Local & Remote)](../10-pivoting/02-port-forwarding.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
Cron jobs and internal services are primary vectors for privilege escalation and lateral access.
### Where does it appear during enumeration?
Local enumeration phase after obtaining initial access.
### How could it become part of an attack path?
Injecting commands into a cron script or exploiting an internal-only web interface.
### Which later OSCP topic depends on it?
Linux privilege escalation and port forwarding.

## 13. Key Takeaways
- Inspect `/etc/crontab`, `/etc/cron.d/`, and systemd timers.
- Check internal listening ports (`ss -tuln`) for local-only services.
- Always verify write permissions on both the script and its parent folder.

## 14. Knowledge Check
1. Why is write access to the parent folder of a cron script sufficient to compromise it?
2. What tool allows monitoring short-lived processes on Linux without root privileges?

## Sources
- Crontab Manual (`man 5 crontab`).
- Systemd System and Service Manager Documentation.
- pspy (github.com/DominicBreuker/pspy).
