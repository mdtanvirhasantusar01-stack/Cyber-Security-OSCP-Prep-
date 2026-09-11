# Secrets, Tokens & API Key Extraction

> **Difficulty:** Intermediate  
> **Prerequisites:** [01 - Host Credential Discovery & Harvesting](01-credential-discovery.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** High (Extracting non-password secrets like SSH keys, DPAPI blobs, and JWT tokens)

---

## Learning Objectives
- [ ] Identify and extract SSH private keys (`id_rsa`, `id_ed25519`) and known hosts.
- [ ] Understand Windows Data Protection API (DPAPI) and LSA secret extraction.
- [ ] Decode and evaluate JSON Web Tokens (JWT) and API authentication keys.
- [ ] Harvest stored credentials from browser caches and KeePass databases.

---

## 1. What Is It?
Secrets, tokens, and cryptographic keys represent non-password authentication mechanisms. Modern applications and operating systems rely on API tokens, JSON Web Tokens (JWTs), SSH private keys, and encrypted credential vaults (DPAPI) to manage access without repeatedly prompting users for passwords.

## 2. Why Does It Matter?
Passwords are not the only credentials that grant access. Discovering an unencrypted SSH private key allows instant root access; extracting a KeePass master key or database reveals all enterprise credentials; decoding a JWT token may reveal weak HMAC signing keys.

## 3. How Does It Work?
### Non-Password Credential Types
- **SSH Private Keys**: Asymmetric cryptographic keys stored in `~/.ssh/id_rsa` or `~/.ssh/id_ed25519`. If unprotected by a passphrase, anyone with read access can authenticate as that user.
- **Windows DPAPI**: System-level encryption used by Windows to protect saved passwords in Edge/Chrome, Wi-Fi keys, and Remote Desktop Connection Manager.
- **JSON Web Tokens (JWT)**: Base64-encoded strings consisting of `Header.Payload.Signature` used in web session management.

## 4. Technical Deep Dive
### SSH Key Permissions & Extraction
When copying an SSH private key from a target machine to Kali, SSH enforces strict permission checks:
```bash
# If permissions are too open, SSH refuses to use the key!
chmod 600 id_rsa
ssh -i id_rsa user@10.10.10.50
```
If the private key is protected by a passphrase, convert and crack it with John:
```bash
ssh2john id_rsa > id_rsa.hash
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa.hash
```

### Windows LSA Secrets & DPAPI Extraction
With `SYSTEM` or administrative privileges:
```cmd
:: Dump LSA secrets and cached credentials using Impacket
secretsdump.py -sam sam.save -system system.save LOCAL
```

### KeePass Database Extraction
If a `.kdbx` file is discovered:
```bash
keepass2john database.kdbx > keepass.hash
john --wordlist=/usr/share/wordlists/rockyou.txt keepass.hash
```

## 5. Enumeration Perspective
Search specifically for key files and databases:
```bash
# Linux
find / -name "*.kdbx" -o -name "*.id_rsa" -o -name "*.pem" 2>/dev/null

# Windows
dir /s /b C:\Users\*.kdbx C:\Users\*.rdp C:\Users\*.vmdk
```

## 6. Attack Perspective
Harvesting secrets allows pivoting across environments without leaving forensic traces associated with password guessing.

## 7. Defensive Perspective
Protect private keys with strong passphrases. Avoid storing KeePass databases on shared network drives. Restrict administrative debug privileges (`SeDebugPrivilege`) to prevent dumping LSA secrets.

## 8. Real-World Example
On an exam machine, a hidden directory `/var/backups/.keys/` contained an unencrypted `backup_id_rsa`. Downloading the key, setting `chmod 600`, and executing `ssh -i backup_id_rsa root@10.10.10.50` provided an immediate root shell.

## 9. Practical Lab Exercise
- **Objective**: Extract an encrypted SSH key and crack its passphrase using `ssh2john`.
- **Procedure**:
  1. Locate a passphrase-protected SSH key on a lab machine.
  2. Extract hash: `ssh2john id_rsa > key.hash`.
  3. Crack with John: `john --wordlist=rockyou.txt key.hash`.
  4. Authenticate using the cracked passphrase.

## 10. Common Mistakes
- Forgetting to run `chmod 600 id_rsa` on Kali, causing SSH to reject the key.
- Overlooking `.kdbx` files in user `Downloads` or `Documents` folders.

## 11. Related Concepts
- [Host Credential Discovery & Harvesting](01-credential-discovery.md)
- [Hash Formats, Identification & Cracking](03-hashes.md)
- [Linux Users, Groups & Authentication](../02-linux/03-users-groups.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
SSH keys and KeePass vaults are standard vectors for initial access and privilege escalation.
### Where does it appear during enumeration?
File and backup discovery phases on Linux and Windows.
### How could it become part of an attack path?
Unlocking encrypted password managers or providing instant SSH logins.
### Which later OSCP topic depends on it?
Active Directory lateral movement and post-exploitation.

## 13. Key Takeaways
- Always `chmod 600` on stolen private keys.
- Check for `.kdbx` files and crack with `keepass2john`.
- Extract LSA secrets on Windows when running as `SYSTEM`.

## 14. Knowledge Check
1. Why does OpenSSH refuse to authenticate if an `id_rsa` file has `777` permissions?
2. What tool extracts password hashes from a KeePass `.kdbx` database?

## Sources
- OpenSSH Official Manual.
- Impacket SecretsDump Documentation.
