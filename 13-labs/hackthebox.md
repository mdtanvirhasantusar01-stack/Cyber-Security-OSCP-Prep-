# HackTheBox Practice Strategy for OSCP

**Difficulty**: Intermediate to Advanced  
**Prerequisites**: [Linux PrivEsc](../07-privesc/02-linux-privesc.md), [Windows PrivEsc](../07-privesc/03-windows-privesc.md)  
**Estimated Study Time**: Continuous Practice  

### OSCP Relevance
HackTheBox (HTB) provides realistic, hardened machines that build deep critical thinking and enumeration discipline.

---

## The TJnull OSCP Preparation List
Security professional TJnull maintains the industry-standard curated list of HTB machines closely mirroring OSCP style and difficulty.

### Top Recommended Linux Machines
* *Lame* (Legacy service exploitation)
* *Beep* (Web enumeration, multiple exploitation vectors)
* *Cronos* (DNS zone transfer, SQL injection, cron privesc)
* *Bashed* (Web shell, sudo privesc)
* *Shocker* (Shellshock vulnerability)
* *Nibbles* (Admin portal, SUID privesc)

### Top Recommended Windows Machines
* *Legacy* (SMB vulnerabilities)
* *Blue* (EternalBlue MS17-010)
* *Devel* (FTP anonymous upload, token impersonation)
* *Optimum* (HTTP File Server, Windows kernel exploit)
* *Buff* (Web RCE, unquoted service path)
* *Active* (Active Directory GPP cpassword exploitation)

## Pro Labs Strategy
* **Dante**: Entry-level corporate network simulation with 12+ machines, dual-homed pivots, and basic AD. Excellent intermediate milestone.
* **Zephyr**: Intermediate Active Directory lab featuring modern defenses, Kerberos attacks, and BloodHound.

## Mindset & Discipline
* Resist guessing; every HTB machine has an intentional, logical exploitation pathway.
* When stuck, step back and re-enumerate: 90% of failures are due to incomplete initial enumeration.
