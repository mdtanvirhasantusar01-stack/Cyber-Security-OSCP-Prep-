# Evidence Collection & Screenshot Standards

**Difficulty**: Beginner  
**Prerequisites**: [Pentest Reporting Fundamentals](01-pentest-reporting.md)  
**Estimated Study Time**: 2 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, strict compliance with OffSec screenshot guidelines is mandatory to pass.
2. **What exam phase does this apply to?** During active exploitation and post-exploitation.
3. **Typical point value / pass impact?** An unverified flag without a compliant screenshot receives **zero points**.
4. **Common exam failure modes?** Cropping out terminal prompts, failing to show the target IP address in the screenshot, or submitting blurry, unreadable images.

---

## Learning Objectives
1. Understand OffSec screenshot requirements for `local.txt` and `proof.txt`.
2. Organize evidence directories and terminal logs during live testing.
3. Automate terminal logging with `script` and screenshot capture with `flameshot`.
4. Validate evidence completeness before terminating lab or exam access.

---

## 1. Conceptual Overview
In cybersecurity auditing and certification exams, an assertion without reproducible evidence is invalid. Penetration testers must preserve an unbroken chain of custody for every compromised machine, captured flag, and high-impact vulnerability. For the OSCP exam, evidence serves as legal and technical proof that you performed the work on the designated target machine during your allotted testing window.

```
+--------------------------------------------------------------------------+
| Compliant Exam Screenshot Anatomy                                       |
|                                                                          |
| +----------------------------------------------------------------------+ |
| | Terminal Window (UNCROPPED - Window Title & Prompt Visible)          | |
| |                                                                      | |
| | kali@kali:~$ nc -lvnp 4444                                           | |
| | Connection received on 192.168.50.115 48920                          | |
| | www-data@target:~$ whoami                                            | |
| | www-data                                                             | |
| | www-data@target:~$ ip a || ipconfig                                  | |
| | 2: eth0: <BROADCAST,MULTICAST,UP> inet 192.168.50.115/24             | |
| | www-data@target:~$ cat /home/user/local.txt                          | |
| | 7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c                                     | |
| | www-data@target:~$                                                   | |
| +----------------------------------------------------------------------+ |
+--------------------------------------------------------------------------+
```

## 2. Technical Requirements for OSCP Screenshots
* **Four Mandatory Elements in a Single Image**:
  1. An interactive shell showing the command prompt.
  2. The command and output of `whoami` (Windows) or `id` (Linux).
  3. The command and output of `ipconfig` (Windows) or `ip a` (Linux) matching the target IP.
  4. The command and output of `type proof.txt` (Windows) or `cat proof.txt` (Linux).
* **Uncropped Format**: The screenshot must capture the entire terminal window or desktop; do not crop tightly around just the flag string.
* **Readable Resolution**: PNG format preferred over lossy JPEG to prevent compression artifacts.

## 3. Hands-on Commands & Organization
### Evidence Directory Structure
```bash
# Recommended directory layout for exam / lab evidence
mkdir -p ~/exam/{targets,evidence,notes,tools}
mkdir -p ~/exam/targets/{target_1,target_2,ad_set}
mkdir -p ~/exam/evidence/{screenshots,hashes,scans}
```

### Capturing Terminal Logs (The `script` Command)
```bash
# Record all terminal I/O to a timestamped typescript file
script -t 2> timing.log -a ~/exam/evidence/terminal_session.log

# When finished, exit to save the log:
exit
```

### Screenshot Tools on Kali
* **Flameshot**: Powerful GUI screenshot tool with annotation features:
  ```bash
  flameshot gui -p ~/exam/evidence/screenshots/
  ```
* **Scrot**: Command-line screenshot utility:
  ```bash
  scrot -u ~/exam/evidence/screenshots/target1_proof.png
  ```

## 4. Verification Checklist Before Concluding Exam
- [ ] Every captured flag (`local.txt`, `proof.txt`) submitted to the web dashboard.
- [ ] Every flag verified with an uncropped screenshot showing `whoami`, `ip a`/`ipconfig`, and `cat`/`type`.
- [ ] All custom exploit scripts saved in your report assets folder.
- [ ] Nmap scans for all targets saved in raw format (`-oA`).

---

## Sources & Further Reading
* [OffSec Exam Guide: Screenshot Requirements](https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide)
* [Flameshot Documentation](https://flameshot.org/)
