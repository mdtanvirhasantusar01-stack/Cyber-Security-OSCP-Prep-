# BloodHound & Graph Theory in Active Directory

**Difficulty**: Intermediate  
**Prerequisites**: [Active Directory Fundamentals](01-ad-fundamentals.md), [AD Enumeration](02-ad-enumeration.md), [AD ACLs](06-ad-acls.md)  
**Estimated Study Time**: 3 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, BloodHound is the single most effective tool for navigating complex Active Directory relationships on the OSCP+ exam.
2. **What exam phase does this apply to?** Attack path visualization, privilege escalation planning, and domain dominance.
3. **Typical point value / pass impact?** Directly accelerates solving the 40-point Active Directory set.
4. **Common exam failure modes?** Inability to install or run Neo4j/BloodHound locally, uploading raw binaries that get deleted by Defender, or failing to run custom Cypher queries.

---

## Learning Objectives
1. Understand graph theory fundamentals applied to Active Directory (Nodes, Edges, Paths).
2. Collect AD relationship data using `SharpHound.exe` and `bloodhound-python`.
3. Set up and operate the Neo4j database and BloodHound interface.
4. Execute built-in and custom Cypher queries to pinpoint the fastest path to Domain Admin.

---

## 1. Conceptual Overview
Active Directory is too interconnected for manual inspection: a standard user might belong to a group that has local admin rights on a workstation, which hosts an active session for a helpdesk user, who has write permissions on an OU containing a Domain Admin account. **BloodHound** models Active Directory as a mathematical graph:
* **Nodes**: Security principals (Users, Groups, Computers, Domains, OUs, GPOs).
* **Edges**: Relationships and permissions (`MemberOf`, `AdminTo`, `HasSession`, `GenericAll`, `WriteDacl`, `AllowedToDelegate`).
By calculating the shortest path between any node and the `Domain Admins` group, BloodHound reveals non-obvious attack chains that would take days to discover manually.

```
(User: jdoe) 
     | [MemberOf]
     v
(Group: Tier-2 Helpdesk)
     | [AdminTo]
     v
(Computer: WS-DEV-04) <--- [HasSession] --- (User: srv_admin)
                                                  | [GenericAll]
                                                  v
                                            (Group: Domain Admins)
```

## 2. Technical Deep-Dive & Architecture
* **Ingestors (Collectors)**:
  * `SharpHound.exe` (C# binary compiled for .NET)
  * `SharpHound.ps1` (PowerShell script)
  * `bloodhound-python` (Pure Python remote collector utilizing LDAP/SMB)
* **Storage (Neo4j)**: A high-performance graph database storing nodes and relationships. Communicates via the Bolt protocol (`bolt://localhost:7687`).
* **Client UI**: Electron-based interface that queries Neo4j via Cypher queries and renders interactive visual graphs.

## 3. Hands-on Commands & Syntax
### Data Collection from Kali (Remote, Stealthy)
```bash
# Collect all data types from domain
bloodhound-python -u 'jdoe' -p 'Password123!' -d corp.local -dc dc01.corp.local -c All -ns 192.168.50.70

# Result: Generates timestamped zip file containing JSON files:
# users.json, computers.json, groups.json, domains.json, acls.json
ls -la *bloodhound.zip
```

### Data Collection on Windows Endpoint (`SharpHound.exe`)
```powershell
# Run all collection methods and output zip file
.\SharpHound.exe -c All --outputdirectory C:\Windows\Temp

# Loop session collection to catch active user logons
.\SharpHound.exe -c All,LoggedOn --loop --loopduration 01:00:00
```

### Neo4j & BloodHound Execution on Kali
```bash
# Start Neo4j graph service
sudo neo4j start

# Launch BloodHound GUI
bloodhound &
```

## 4. Tool Walkthroughs & Options
* **Pre-Built Queries in BloodHound GUI**:
  1. *Find Shortest Paths to Domain Admins*
  2. *Find Shortest Paths to High Value Targets*
  3. *Shortest Paths from Owned Principals* (Mark owned nodes by right-clicking -> "Mark User as Owned")
  4. *Find Users with Foreign Domain Group Membership*
* **Useful Custom Cypher Queries**:
  ```cypher
  // Find all Kerberoastable users
  MATCH (u:User {hasspn:true}) RETURN u

  // Find all computers where Domain Users have local admin
  MATCH (c:Computer)-[:AdminTo]->(u:User) RETURN c, u
  ```

## 5. Step-by-Step Practical Workflow
1. Acquire initial domain credentials.
2. Run `bloodhound-python` from Kali to avoid dropping binaries on Windows targets.
3. Start local Neo4j database (`sudo neo4j start`).
4. Launch BloodHound and drag-and-drop the generated `.zip` file into the canvas.
5. Search for your current user, right-click, and select "Mark User as Owned".
6. Click "Shortest Paths from Owned Principals" to identify your step-by-step path to Domain Admin.

## 6. Common Pitfalls & Defense Evasion
* *SharpHound Signature Detection*: Defender aggressively blocks `SharpHound.exe`. Always prioritize `bloodhound-python` from Kali when possible.
* *Session Collection Failures*: `bloodhound-python` requires administrative rights to enumerate active sessions via NetSessionEnum; without admin rights, session edges may be missing.

## 7. Detection & Mitigation
* Mass LDAP traffic requesting thousands of user/group objects in rapid succession.
* Detection of SharpHound named pipe artifacts or process executions.

## 8. Hardening & Best Practices
* Eliminate circular nested group memberships.
* Audit administrative privileges and minimize users in high-privilege groups.

## 9. OSCP Exam Practical Tips & Time Management
* Spend 10 minutes importing and analyzing BloodHound data before attempting random exploits. It frequently reveals that you only need one simple command (e.g., adding yourself to a group) to win the entire domain set.

## 10. Exercises & Practice Scenarios
* Import sample BloodHound databases (e.g., from the BloodHound repository) and practice navigating the UI and running Cypher queries.

## 11. Real-World Penetration Testing Context
BloodHound revolutionized commercial penetration testing and Red Teaming by mathematically proving attack paths, allowing consultants to demonstrate business risk without needing to actually disrupt production services.

## 12. Edge Cases & Advanced Scenarios
* BloodHound Enterprise (BHE) continuous attack path management.
* Azure / Entra ID attack path mapping using AzureHound.
* > ⚠️ This topic requires additional research beyond raw source CS.txt.

## 13. Cheatsheet / Quick Reference Table
| Node / Edge | Meaning in Active Directory |
| :--- | :--- |
| **Node: User** | Standard or privileged user account |
| **Node: Computer** | Workstation or Domain Controller |
| **Edge: MemberOf** | Object belongs to security group |
| **Edge: AdminTo** | Principal has Local Administrator on computer |
| **Edge: HasSession** | User has an active interactive/network session |
| **Edge: GenericAll** | Full control over target node |

## 14. Troubleshooting Flowchart
```
[BloodHound Execution]
         |
    Start Neo4j (sudo neo4j start)
         |
    Import ZIP File
    /             \
[Empty Canvas]    [Data Populated]
    |                    |
Check credentials   Mark current user as "Owned"
Re-run collector         |
                    Query "Shortest Paths to Domain Admins"
```

---

## Sources & Further Reading
* [SpecterOps BloodHound Documentation](https://bloodhound.readthedocs.io/en/latest/)
* [BloodHound Python Collector (fox-it)](https://github.com/dirkjanm/BloodHound.py)
* [Neo4j Cypher Manual](https://neo4j.com/docs/cypher-manual/current/)
