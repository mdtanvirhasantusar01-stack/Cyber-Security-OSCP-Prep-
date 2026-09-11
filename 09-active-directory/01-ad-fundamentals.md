# Active Directory Fundamentals

**Difficulty**: Intermediate  
**Prerequisites**: [Windows Fundamentals](../03-windows/01-windows-fundamentals.md), [Authentication & Access Control](../03-windows/02-users-groups.md), [Networking Fundamentals](../01-networking/01-networking-fundamentals.md)  
**Estimated Study Time**: 3.5 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, absolutely critical. The OSCP+ exam includes a mandatory 3-machine Active Directory set (40 points total: 10 points per client machine, 20 points for the Domain Controller).
2. **What exam phase does this apply to?** Lateral movement, privilege escalation, and domain dominance.
3. **Typical point value / pass impact?** 40 points. Passing without the AD set is mathematically extremely difficult or impossible depending on the exam iteration.
4. **Common exam failure modes?** Failing to understand Kerberos ticket flows, confusing domain users with local machine users, or missing basic LDAP queries.

---

## Learning Objectives
1. Explain the architectural components of an Active Directory Domain Service (Domain, Forest, Tree, OU, DC).
2. Understand core AD protocols: LDAP/LDAPS, Kerberos, DNS, RPC, SMB.
3. Distinguish between local security accounts (SAM) and centralized domain accounts (NTDS.dit).
4. Master the concept of Security Identifiers (SIDs), RIDs, and default well-known domain security groups.

---

## 1. Conceptual Overview
Active Directory Domain Services (AD DS) is Microsoft's centralized identity, authentication, and directory service infrastructure used by over 90% of enterprise environments. Rather than configuring individual user accounts, passwords, and security permissions on hundreds of distinct endpoints, AD allows administrators to store all user, group, and machine objects in a centralized relational database (`ntds.dit`) replicated across **Domain Controllers (DCs)**.

```
+---------------------------------------------------------+
|                  Active Directory Forest                |
|  +---------------------------------------------------+  |
|  |             Root Domain: corp.local               |  |
|  |  +---------------------+   +-------------------+  |  |
|  |  | Domain Controller   |   | Domain Controller |  |  |
|  |  | DC01 (Primary)      |---| DC02 (Replica)    |  |  |
|  |  +---------------------+   +-------------------+  |  |
|  |             |                                     |  |
|  |    +----------------+    +----------------+       |  |
|  |    | OU: Workstations|   | OU: Servers    |       |  |
|  |    | - DESKTOP-01   |    | - WEB-SRV01    |       |  |
|  |    | - DESKTOP-02   |    | - SQL-SRV01    |       |  |
|  |    +----------------+    +----------------+       |  |
|  +---------------------------------------------------+  |
+---------------------------------------------------------+
```

## 2. Technical Deep-Dive & Architecture
* **Forest & Domains**: A Forest is the top-level security and administrative boundary. A domain represents a partition within the forest sharing a single directory database and security policies.
* **Organizational Units (OUs)**: Logical containers within a domain used to organize objects (Users, Groups, Computers) and assign Group Policy Objects (GPOs).
* **Domain Controller (DC)**: The Windows Server hosting AD DS, providing Kerberos authentication (KDC), LDAP querying, and DNS name resolution.
* **Active Directory Database (`NTDS.dit`)**: An Extensible Storage Engine (ESE) database storing all domain objects, attributes, schema definitions, and hashed credentials.
* **Security Identifiers (SIDs)**: Unique string identifiers assigned to every security principal. Format: `S-1-5-21-<DomainIdentifier>-<RID>`.
  * RID 500: Built-in Administrator.
  * RID 501: Guest.
  * RID 512: Domain Admins.
  * RID 513: Domain Users.
  * RID 516: Domain Controllers.

## 3. Hands-on Commands & Syntax
### Windows Domain Enumeration (Native CLI)
```powershell
# Identify current logon context and domain
whoami /all
echo %USERDOMAIN%

# Identify Domain Controllers
net group "Domain Controllers" /domain
nltest /dclist:corp.local

# View domain password policy
net accounts /domain

# Query domain users and groups
net user /domain
net group "Domain Admins" /domain
net user jdoe /domain
```

### Linux / Kali Native Querying (LDAP)
```bash
# Query domain naming contexts via anonymous LDAP search
ldapsearch -x -H ldap://192.168.50.70 -s base namingContexts

# Query domain users with low-priv credentials
ldapsearch -x -H ldap://192.168.50.70 -D "jdoe@corp.local" -w "Password123!" -b "DC=corp,DC=local" "(objectClass=user)" sAMAccountName
```

## 4. Tool Walkthroughs & Options
* **PowerView (`Invoke-UserHunter`, `Get-DomainUser`)**: Legacy PowerShell module for offensive AD querying.
* **AD Module (`ActiveDirectory`)**: Official Microsoft signed module installed on RSAT systems; stealthier against AV.
* **CrackMapExec / NetExec (`nxc ldap`)**: Fast remote CLI tool for enumerating users, password policies, and computers via SMB and LDAP.

## 5. Step-by-Step Practical Workflow
1. Verify network connectivity to DC (Port 88 Kerberos, Port 389 LDAP, Port 53 DNS).
2. Configure Kali DNS resolution (`/etc/resolv.conf` -> point to DC IP).
3. Validate domain membership and current user SID via `whoami /all`.
4. Enumerate password lockout thresholds to avoid account lockouts.
5. Identify high-value targets (Domain Admins, Enterprise Admins, Key Servers).

## 6. Common Pitfalls & Defense Evasion
* *Failure to set DNS*: Running Kerberos attacks using IP addresses instead of FQDN (`corp.local`) causes Kerberos SPN lookup failures. Kerberos requires hostnames.
* *Account Lockout*: Running password spraying without first querying `net accounts /domain` can lock out the entire target organization.

## 7. Detection & Mitigation
* Event ID 4720: User account created.
* Event ID 4726: User account deleted.
* Event ID 4738: User account modified.
* Restrict RPC and LDAP access to authorized management subnets.

## 8. Hardening & Best Practices
* Enforce Least Privilege Administration (Active Directory Tiering Model).
* Implement LAPS (Local Administrator Password Solution) on all domain endpoints.
* Place Domain Admins into the `Protected Users` security group.

## 9. OSCP Exam Practical Tips & Time Management
* In the OSCP AD set, the target domain hostname is specified in your exam dashboard. Add the DC IP and hostname to `/etc/hosts` immediately.
* Synchronize clock with DC (`rdate -n <DC_IP>` or `ntpdate <DC_IP>`) before attempting Kerberos tickets; clock skew > 5 minutes invalidates Kerberos tickets.

## 10. Exercises & Practice Scenarios
* Deploy a local Windows Server 2022 DC in VirtualBox with 2 Windows 10 joined endpoints.
* Practice querying domain users using both native `net.exe` and PowerShell `ActiveDirectory` cmdlets.

## 11. Real-World Penetration Testing Context
In enterprise audits, gaining Domain Admin allows full control over identity, data, cloud federation (Entra ID Connect), and enterprise backups. Testers must be cautious not to corrupt AD schema or cause domain replication lockouts.

## 12. Edge Cases & Advanced Scenarios
* Multi-forest trust topologies (one-way vs two-way transitive trusts).
* RODC (Read-Only Domain Controllers) deployed in perimeter DMZs.
* > ⚠️ This topic requires additional research beyond raw source CS.txt. See Microsoft Documentation on Active Directory Forest Trusts.

## 13. Cheatsheet / Quick Reference Table
| Port | Protocol | Purpose |
| :--- | :--- | :--- |
| **53** | DNS | Domain Name Resolution (SRV records) |
| **88** | Kerberos | Authentication & Ticket Granting |
| **135** | RPC | Endpoint Mapper & DCOM |
| **139 / 445**| SMB | NetBIOS / SMB File Sharing & Named Pipes |
| **389 / 636**| LDAP / LDAPS | Directory Queries & Schema Navigation |
| **3268 / 3269**| Global Catalog| Forest-wide object queries |

## 14. Troubleshooting Flowchart
```
[Start AD Interaction]
         |
    Is DC DNS resolvable?
    /                   \
  [No]                 [Yes]
   |                     |
Add to /etc/hosts    Test Port 88 (Kerberos) & 389 (LDAP)
                         |
                   Credentials Valid?
                   /             \
                 [No]           [Yes]
                  |               |
            Anonymous LDAP   Proceed to User/Group Enumeration
```

---

## Sources & Further Reading
* [Microsoft Active Directory Domain Services Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
* [MITRE ATT&CK: Enterprise Identity Store (T1087.002)](https://attack.mitre.org/techniques/T1087/002/)
* [OffSec PEN-200 Active Directory Syllabus](https://www.offsec.com/courses/pen-200/)
