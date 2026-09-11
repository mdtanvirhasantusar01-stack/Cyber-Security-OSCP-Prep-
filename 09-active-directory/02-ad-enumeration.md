# Active Directory Enumeration

**Difficulty**: Intermediate  
**Prerequisites**: [Active Directory Fundamentals](01-ad-fundamentals.md), [Network Enumeration](../01-networking/09-network-enumeration.md)  
**Estimated Study Time**: 3.5 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, essential. You cannot compromise the AD set without comprehensive enumeration of users, groups, computers, and permissions.
2. **What exam phase does this apply to?** Internal reconnaissance and privilege escalation path identification.
3. **Typical point value / pass impact?** Direct foundation for 40 points in the AD set.
4. **Common exam failure modes?** Failing to discover SPNs, missing group memberships, or relying solely on noisy automated tools that crash or fail in restricted PowerShell environments.

---

## Learning Objectives
1. Enumerate domain users, computers, groups, and service accounts using native tools (`net`, `PowerShell`).
2. Utilize NetExec / CrackMapExec for rapid remote SMB/LDAP enumeration.
3. Query domain objects with PowerView without triggering AMSI blocks.
4. Export domain metadata for BloodHound graph analysis.

---

## 1. Conceptual Overview
Active Directory enumeration is the systematic interrogation of directory objects to uncover misconfigurations, excessive permissions, weak passwords, and privilege escalation paths leading from a low-privileged domain user to Domain Admin. Because AD is designed to let any authenticated user query directory metadata (to locate printers, shares, and colleagues), domain users inherently possess broad read permissions across the entire directory.

## 2. Technical Deep-Dive & Architecture
* **LDAP Filtering**: AD stores attributes in LDAP. Standard queries use filter syntax: `(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))` (filters for active, non-disabled users).
* **UserAccountControl (UAC) Flags**: Bitwise flags representing account settings:
  * `0x0002` (ACCOUNTDISABLE)
  * `0x0020` (PASSWD_NOTREQD)
  * `0x10000` (DONT_EXPIRE_PASSWORD)
  * `0x400000` (DONT_REQ_PREAUTH -> Target for AS-REP Roasting)
* **ServicePrincipalNames (SPN)**: Unique identifiers mapped to accounts running network services (Target for Kerberoasting).

## 3. Hands-on Commands & Syntax
### NetExec / CrackMapExec (Remote from Kali)
```bash
# Enumerate domain users
nxc smb 192.168.50.70 -u 'jdoe' -p 'Password123!' --users

# Enumerate password policy
nxc smb 192.168.50.70 -u 'jdoe' -p 'Password123!' --pass-pols

# Enumerate active logged-on sessions
nxc smb 192.168.50.0/24 -u 'jdoe' -p 'Password123!' --loggedon-users

# Check SMB shares across subnet
nxc smb 192.168.50.0/24 -u 'jdoe' -p 'Password123!' --shares
```

### Native PowerShell & ActiveDirectory Module
```powershell
# Get all domain users with email and description
Get-ADUser -Filter * -Properties Description,mail | Select-Object Name,SamAccountName,Description

# Find all Domain Admins
Get-ADGroupMember -Identity "Domain Admins" -Recursive | Select-Object Name,SamAccountName

# Find accounts with Kerberos pre-authentication disabled (AS-REP Roastable)
Get-ADUser -Filter 'userAccountControl -band 4194304' -Properties userAccountControl

# Find accounts with ServicePrincipalNames (Kerberoastable)
Get-ADUser -Filter {ServicePrincipalName -like "*"} -Properties ServicePrincipalName | Select-Object Name,ServicePrincipalName
```

### PowerView (Offensive PowerShell)
```powershell
# Bypass execution policy & load PowerView
powershell -ep bypass
. .\PowerView.ps1

# Enumerate domain controllers and computers
Get-DomainController
Get-DomainComputer -Properties dnshostname,operatingsystem

# Find local admin rights on remote machines (NetWkstaUserEnum / RPC)
Find-LocalAdminAccess
```

## 4. Tool Walkthroughs & Options
* **SharpHound.exe**: Official data collector for BloodHound. Generates JSON files containing domain relations, sessions, and ACLs.
* **bloodhound-python**: Python-based collector running directly from Kali over LDAP/SMB without touching the Windows target filesystem.
  ```bash
  bloodhound-python -u 'jdoe' -p 'Password123!' -d corp.local -dc dc01.corp.local -c All -ns 192.168.50.70
  ```

## 5. Step-by-Step Practical Workflow
1. Establish valid credential baseline (obtained from initial web foothold or memory dump).
2. Query password policy to verify `LockoutThreshold` (if 0, password spraying is safe; if > 0, spray cautiously).
3. Enumerate domain computers to map IP addresses to hostnames.
4. Run BloodHound collection (`bloodhound-python` or `SharpHound.exe`).
5. Query SPNs and Pre-Auth flags to queue roasting attacks.

## 6. Common Pitfalls & Defense Evasion
* *AMSI Blocks PowerView*: Microsoft Defender blocks standard PowerView signatures. Use string replacement, PowerShell reflection obfuscation, or stick to native `net.exe` / `Get-ADUser` / Python remote tools.
* *Excessive Kerberos Requests*: Firing hundreds of Kerberos ticket requests rapidly triggers behavioral SIEM alerts (Event 4769).

## 7. Detection & Mitigation
* High volumes of LDAP queries targeting `ServicePrincipalName` or `userAccountControl` attributes.
* Event ID 4662: Operation performed on an AD object.

## 8. Hardening & Best Practices
* Enforce fine-grained password policies.
* Audit descriptions on AD objects; never store plaintext passwords in user `Description` or `Comments` attributes.

## 9. OSCP Exam Practical Tips & Time Management
* In OSCP+, prefer `bloodhound-python` directly from Kali over running `SharpHound.exe` on Windows targets if Windows Defender is actively killing binaries.
* Always check the `Description` attribute of domain users (`Get-ADUser -Filter * -Properties Description`); exam machines frequently hide passwords or hints there.

## 10. Exercises & Practice Scenarios
* Practice running `bloodhound-python` against a lab DC and importing the resulting zip file into Neo4j/BloodHound GUI.
* Write a custom PowerShell one-liner to parse all users whose passwords never expire.

## 11. Real-World Penetration Testing Context
Attackers rarely stay on the initial breached machine; AD enumeration provides the map to navigate toward high-value crown jewels (e.g., SWIFT payment servers, executive emails).

## 12. Edge Cases & Advanced Scenarios
* Enumerate across Forest trusts (`Get-DomainTrust`, `Get-ForestTrust`).
* Finding unconstrained delegation servers (`Get-DomainComputer -Unconstrained`).

## 13. Cheatsheet / Quick Reference Table
| Objective | Tool / Command |
| :--- | :--- |
| **All Users** | `net user /domain` or `Get-ADUser -Filter *` |
| **Domain Admins** | `net group "Domain Admins" /domain` |
| **Password Policy**| `net accounts /domain` |
| **SPN Discovery** | `GetUserSPNs.py corp.local/user:pass -dc-ip <IP>` |
| **AS-REP Users** | `GetNPUsers.py corp.local/user:pass -dc-ip <IP>` |

## 14. Troubleshooting Flowchart
```
[Start AD Enumeration]
         |
    Do you have domain creds?
    /                     \
  [No]                   [Yes]
   |                       |
Try anonymous LDAP     Query Password Policy first
& SMB null sessions        |
                     Run bloodhound-python from Kali
                           |
                     Analyze paths to Domain Admin
```

---

## Sources & Further Reading
* [BloodHound Official Documentation & Repository](https://github.com/SpecterOps/BloodHound)
* [NetExec (nxc) Documentation](https://www.netexec.org/)
* [PowerView GitHub Repository](https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/PowerView.ps1)
