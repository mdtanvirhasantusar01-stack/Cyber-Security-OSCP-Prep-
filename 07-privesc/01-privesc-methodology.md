# Privilege Escalation Methodology

> **Difficulty:** Intermediate  
> **Prerequisites:** [02-linux/06-linux-privesc.md](../02-linux/06-linux-privesc.md), [03-windows/06-windows-privesc.md](../03-windows/06-windows-privesc.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (The overarching methodology for transforming low-privilege access into full administrative control)

---

## Learning Objectives
- [ ] Master the unified cross-platform privilege escalation model.
- [ ] Understand execution contexts, privilege delegation, and resource ownership.
- [ ] Differentiate between configuration-based escalation and vulnerability-based escalation.
- [ ] Ensure non-destructive verification of administrative identities.

---

## 1. What Is It?
Privilege escalation is the post-exploitation phase where an attacker elevates their authorization level on a compromised host: transitioning from an unprivileged service or standard user account to the supreme operating system authority—**`root` on Linux** or **`NT AUTHORITY\SYSTEM` on Windows**.

## 2. Why Does It Matter?
On the OSCP+ exam, low-privilege shells award only partial credit (10 points per machine). You must complete local privilege escalation to capture `proof.txt` and earn the full 20 points per standalone machine.

## 3. How Does It Work?
### The Unified Privilege Escalation Question Model
For every potential escalation lead, ask:
```text
1. What executes the candidate component?
2. Under which account context does it execute? (Must be root / SYSTEM)
3. What exact resource can the current user modify? (Script, binary, registry, environment)
4. Is the modified resource actually triggered? (Reboot, cron interval, service restart)
5. Can success be proved safely without destabilizing the target?
```

## 4. Technical Deep Dive
### Configuration vs. Vulnerability Escalation
- **Configuration-Based (90% of OSCP targets)**: Exploiting intended operating system features that were misconfigured by administrators:
  - Weak file permissions on scripts or service binaries.
  - Excessive sudo privileges (`sudo -l`).
  - SUID bits on general-purpose utilities (GTFOBins).
  - Unquoted service paths.
  - Stored cleartext passwords in configuration files or shell history.
- **Vulnerability-Based (10% of OSCP targets)**: Exploiting memory corruption or logic flaws in the kernel or third-party software (e.g., Dirty COW, PwnKit, PrintSpoofer).

## 5. Enumeration Perspective
Always enumerate configuration weaknesses before looking for kernel exploits. Kernel exploits are risky, may cause system crashes, and are rarely the intended path on modern OffSec exams.

## 6. Attack Perspective
When executing escalation:
- Always backup files before overwriting them (`cp binary binary.bak`).
- Use minimal, benign proof commands first (e.g., `id > /tmp/proof` or `whoami > C:\proof.txt`) before spawning reverse shells.

## 7. Defensive Perspective
Enforce principle of least privilege. Implement automated configuration compliance scanning (CIS-CAT). Remove unnecessary administrative rights and audit privileged access logs.

## 8. Real-World Example
A tester discovered a root cron job executing a script. The script was read-only, but the directory containing it was writable by `staff`. The tester deleted the script and created a new one with the same name, achieving root execution on the next cron cycle.

## 9. Practical Lab Exercise
- **Objective**: Evaluate an escalation vector using the 5-question model.
- **Procedure**:
  1. Identify a candidate vector on a lab machine.
  2. Answer the 5 validation questions in writing.
  3. Validate exploitability without causing service disruption.

## 10. Common Mistakes
- Relying on kernel exploits as a first resort.
- Modifying system files without making backups.

## 11. Related Concepts
- [Linux Privilege Escalation Playbook](02-linux-privesc.md)
- [Windows Privilege Escalation Playbook](03-windows-privesc.md)
- [Privilege Escalation Quick Reference](../15-cheatsheets/privesc.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To earn the essential 10 privilege escalation points on each exam target.
### Where does it appear during enumeration?
Immediately after gaining low-privilege shell access.
### How could it become part of an attack path?
Escalating from initial foothold to full system compromise.
### Which later OSCP topic depends on it?
Evidence capture, reporting, and lateral movement.

## 13. Key Takeaways
- Prioritize configuration misconfigurations over kernel exploits.
- Always backup files before modification.
- Answer the 5 validation questions before acting.

## 14. Knowledge Check
1. Why are configuration-based privilege escalations preferred over kernel exploits?
2. What are the 5 questions in the Unified Privilege Escalation Model?

## Sources
- OffSec PEN-200 Privilege Escalation Guidelines.
- GTFOBins & LOLBAS Projects.
