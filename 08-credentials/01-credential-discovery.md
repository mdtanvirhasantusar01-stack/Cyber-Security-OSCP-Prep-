# Host Credential Discovery & Harvesting

> **Difficulty:** Intermediate  
> **Prerequisites:** [02-linux/05-linux-enumeration.md](../02-linux/05-linux-enumeration.md), [03-windows/05-windows-enumeration.md](../03-windows/05-windows-enumeration.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Discovered credentials unlock lateral movement and privilege escalation)

---

## Learning Objectives
- [ ] Master the Credential Locations Evidence Map from `CS.txt`.
- [ ] Hunt for cleartext passwords in configuration files, web roots, and setup logs.
- [ ] Extract stored credentials from Windows SAM, LSA secrets, and browser caches.
- [ ] Harvest SSH private keys and API tokens.

---

## 1. What Is It?
Credential discovery is the systematic searching of a compromised system to locate stored passwords, hashes, private keys, API tokens, and session tickets left in files, processes, or memory.

## 2. Why Does It Matter?
Credentials are the ultimate currency of penetration testing. A password discovered in a local web configuration file frequently unlocks SSH access as another user, provides `sudo` rights on the local host, or grants administrative domain credentials in Active Directory.

## 3. How Does It Work?
### Credential Locations Evidence Map (from `CS.txt`)
| Location | Why Credentials Appear | Pentesting Value & Risk |
| :--- | :--- | :--- |
| **Configuration Files** | Applications need database connection strings | Local database access, CMS admin accounts |
| **Shell History** | Users repeat administrative commands | Cleartext passwords passed as CLI arguments |
| **Environment Variables** | Container and service configuration at runtime | Database secrets, cloud API keys |
| **Backup Files (`.bak`, `.zip`)** | Developers archive files before updating | Historical passwords, source code, keys |
| **SSH Keys (`~/.ssh/`)** | Key-based remote administration | Direct SSH access without a password |
| **Web Source & JavaScript** | Developers hardcode backend connections | API keys, hardcoded admin credentials |
| **Windows Setup Files** | Automated OS installations | Administrator passwords in `Unattend.xml` |
| **Registry & Policy Files** | Applications store persistent configuration | Autologon credentials, VNC passwords |
| **Application Logs** | Debugging and authentication errors | Passwords submitted in URLs or parameters |
| **Network Shares (SMB/NFS)** | Users exchange operational documents | Password spreadsheets, VPN profiles |

## 4. Technical Deep Dive
### Linux Credential Hunting Commands
```bash
# Search web configuration files
grep -r -i "password" /var/www/ 2>/dev/null | grep -v "binary"
grep -r -i "db_pass" /var/www/ 2>/dev/null

# Search home directories for hidden files & history
ls -la /home/*/
cat /home/*/.bash_history 2>/dev/null

# Check environment variables
env

# Search for private keys
find / -name "id_rsa" -o -name "id_ed25519" 2>/dev/null
```

### Windows Credential Hunting Commands
```cmd
:: Check Unattended Installation files
type C:\Windows\Panther\Unattend.xml
type C:\Windows\Panther\Unattended.xml

:: Check PowerShell history
type %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

:: Check Registry Autologon credentials
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultUserName

:: Check web.config files in IIS
type C:\inetpub\wwwroot\web.config
```

## 5. Enumeration Perspective
Always inspect configuration files before attempting complex exploits. A single plaintext password can save hours of testing.

## 6. Attack Perspective
When a credential is found:
1. Test it against the current user for `sudo -l`.
2. Test it against other discovered local users.
3. Test it across other network services (SSH, WinRM, SMB).
4. If domain-joined, test it against the Active Directory domain controller.

## 7. Defensive Perspective
Enforce centralized secrets management (HashiCorp Vault, CyberArk). Never store passwords in scripts or configuration files. Purge installation logs (`Unattend.xml`) after system provisioning.

## 8. Real-World Example
In a standard exam machine, searching `/var/www/html/` for `password` revealed `wp-config.php`:
```php
define( 'DB_PASSWORD', 'SuperSecretPass2026!' );
```
Testing that password with `su john` succeeded, providing access to a user account with `sudo` permissions.

## 9. Practical Lab Exercise
- **Objective**: Search for credentials in configuration and history files.
- **Procedure**:
  1. Access a lab machine and execute the Linux or Windows credential hunting commands.
  2. Extract any discovered passwords and document them in your study log.

## 10. Common Mistakes
- Forgetting to check `.bash_history` and `ConsoleHost_history.txt`.
- Failing to test discovered database passwords against local system user accounts (credential reuse).

## 11. Related Concepts
- [Password Attacks & Spraying](02-password-attacks.md)
- [Hash Formats, Identification & Cracking](03-hashes.md)
- [Active Directory Lateral Movement](../09-active-directory/08-lateral-movement.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
Discovered credentials are the primary fuel for privilege escalation and lateral movement.
### Where does it appear during enumeration?
Local host inspection following initial shell access.
### How could it become part of an attack path?
Password reuse provides access to higher-privilege accounts.
### Which later OSCP topic depends on it?
Active Directory enumeration and lateral movement.

## 13. Key Takeaways
- Consult the Credential Locations Evidence Map.
- Always check `Panther\Unattend.xml` on Windows and `wp-config.php` on Linux.
- Test all discovered credentials for reuse across services.

## 14. Knowledge Check
1. Where are cleartext passwords frequently left following an automated Windows installation?
2. Why is credential reuse an essential test after finding database connection strings?

## Sources
- MITRE ATT&CK: T1552 - Unsecured Credentials.
- OffSec PEN-200 Credential Harvesting.
