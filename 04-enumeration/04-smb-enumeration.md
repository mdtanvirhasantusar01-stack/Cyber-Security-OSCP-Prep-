# SMB Service Enumeration

> **Difficulty:** Intermediate  
> **Prerequisites:** [01-networking/06-smb.md](../01-networking/06-smb.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (Essential for Windows standalone hosts and Active Directory reconnaissance)

---

## Learning Objectives
- [ ] Master SMB enumeration tooling: `netexec` (`nxc`), `smbclient`, `smbmap`, and `rpcclient`.
- [ ] Enumerate null sessions, guest accounts, and authenticated shares.
- [ ] Audit share permissions (Read, Write) and download files recursively.
- [ ] Query user accounts, groups, and domain SID via `rpcclient`.

---

## 1. What Is It?
SMB service enumeration is the systematic extraction of information from Windows or Samba file sharing services (TCP ports 139 and 445). It reveals host operating system versions, domain names, network shares, access permissions, user lists, and sensitive files.

## 2. Why Does It Matter?
SMB is frequently misconfigured to permit anonymous (null) or guest connections. In both standalone Windows targets and Active Directory challenge sets, readable shares often contain configuration files, software installers, credentials, or backup archives that provide immediate attack paths.

## 3. How Does It Work?
```text
NetExec / smbclient ──> TCP 445 ──> Session Setup (Null / Guest / User) ──> Query Shares & Permissions
```

## 4. Technical Deep Dive
### Tool-by-Tool Enumeration Workflow
#### 1. NetExec (`nxc`) - Rapid Assessment
`nxc` is the primary reconnaissance tool:
```bash
# Check host details, domain, SMB signing status, and anonymous access
nxc smb 10.10.10.50 -u '' -p ''

# Check guest account
nxc smb 10.10.10.50 -u 'guest' -p ''

# Check authenticated user and list shares
nxc smb 10.10.10.50 -u 'user' -p 'pass' --shares
```

#### 2. `smbmap` - Permission Verification
Quickly shows Read (R) and Write (W) permissions across all shares:
```bash
smbmap -H 10.10.10.50
smbmap -H 10.10.10.50 -u 'user' -p 'pass'
```

#### 3. `smbclient` - Interactive Exploration & File Retrieval
Connect to an accessible share:
```bash
smbclient //10.10.10.50/ShareName -N
# or authenticated:
smbclient //10.10.10.50/ShareName -U 'user%pass'
```
Commands inside `smbclient`:
```text
ls                     :: List directory contents
cd <dir>               :: Change directory
get <file>             :: Download single file
recurse ON             :: Enable recursive mode
prompt OFF             :: Disable confirmation prompts
mget *                 :: Download all files in folder
```

#### 4. `rpcclient` - Low-Level Domain & User Queries
When null sessions are permitted on IPC$, `rpcclient` extracts user accounts and domain information:
```bash
rpcclient -U "" -N 10.10.10.50
rpcclient $> enumdomusers          :: List domain users
rpcclient $> enumdomgroups         :: List domain groups
rpcclient $> queryuser <username>  :: Query user details & description
rpcclient $> lookupnames <user>    :: Get user SID
```

## 5. Enumeration Perspective
Examine:
- **`IPC$`**: Enables anonymous RPC enumeration via `rpcclient`.
- **`SYSVOL` / `NETLOGON`**: Present on Domain Controllers. Look for Group Policy Preferences passwords in `.xml` files.
- Non-standard shares: e.g., `\backups`, `\shared`, `\software`, `\finance`.

## 6. Attack Perspective
- **Read Access**: Downloading scripts, unattended setup files, or database backups containing passwords.
- **Write Access**: Dropping a malicious file or webshell if the share maps to a web root.
- **SMB Signing Disabled**: Identifies the host as a candidate for NTLM relay attacks.

## 7. Defensive Perspective
Disable anonymous (null) and guest access. Restrict IPC$ share queries. Ensure SMB signing is enforced (`RequireSecuritySignature = 1`). Enforce strict file system ACLs on shares.

## 8. Real-World Example
An SMB null session on port 445 revealed a share named `DepartmentShares`. Inside the `IT` folder was a script named `deploy_agent.ps1` containing a hardcoded local administrator password.

## 9. Practical Lab Exercise
- **Objective**: Enumerate SMB shares and extract files using `smbclient`.
- **Procedure**:
  1. Test anonymous access with `netexec`:
     ```bash
     nxc smb <target_ip> -u '' -p '' --shares
     ```
  2. Connect interactively with `smbclient`:
     ```bash
     smbclient //<target_ip>/public -N
     ```
  3. Recursively download all files and inspect them for passwords using `grep`.

## 10. Common Mistakes
- Giving up on SMB when `smbclient` fails without trying `guest` authentication.
- Forgetting to test for null sessions on `IPC$` using `rpcclient`.

## 11. Related Concepts
- [01-networking/06-smb.md](../01-networking/06-smb.md)
- [Active Directory Enumeration](../09-active-directory/02-ad-enumeration.md)
- [Active Directory Attack Cheat Sheet](../15-cheatsheets/active-directory.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
SMB is present on almost every Windows exam machine and all Domain Controllers.
### Where does it appear during enumeration?
Ports 139 and 445.
### How could it become part of an attack path?
Finding credentials in share files or executing commands remotely.
### Which later OSCP topic depends on it?
Windows host exploitation and Active Directory lateral movement.

## 13. Key Takeaways
- Check null (`''`) and guest (`'guest'`) credentials on every SMB host.
- Use `rpcclient` to query users if IPC$ is accessible.

## 14. Knowledge Check
1. What `rpcclient` command enumerates all domain users over a null session?
2. How do you recursively download all files from an SMB share using `smbclient`?

## Sources
- NetExec Documentation.
- Microsoft Docs: Server Message Block (SMB).
