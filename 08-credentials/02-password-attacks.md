# Password Attacks & Spraying

> **Difficulty:** Intermediate  
> **Prerequisites:** [01 - Host Credential Discovery & Harvesting](01-credential-discovery.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Essential for network authentication attacks without triggering account lockouts)

---

## Learning Objectives
- [ ] Differentiate between Brute-Force, Password Spraying, Credential Stuffing, and Dictionary Attacks.
- [ ] Understand Active Directory account lockout policies and safety thresholds.
- [ ] Execute targeted password spraying using `netexec` and `hydra`.
- [ ] Avoid account lockouts in lab and exam environments.

---

## 1. What Is It?
Password attacks are authentication-based attacks aimed at discovering valid user credentials:
- **Brute-Force**: Testing thousands of password guesses against a *single* user account.
- **Password Spraying**: Testing a *single* commonly used password (e.g., `SeasonYear!`) against *many* user accounts.
- **Credential Stuffing**: Reusing known username/password pairs obtained from external breaches across target services.
- **Dictionary Attack**: Testing a targeted wordlist of candidate passwords against known usernames.

## 2. Why Does It Matter?
In Active Directory environments, brute-forcing a single account will quickly exceed the account lockout threshold (`BadPasswordCount`), locking the user out and breaking the attack path. **Password spraying** tests one safe password across all domain users, completely evading lockout thresholds while frequently compromising accounts that use seasonal defaults.

## 3. How Does It Work?
```text
BRUTE FORCE (Dangerous):
User 'admin' ──> Pass1, Pass2, Pass3, Pass4, Pass5 ──> [ ACCOUNT LOCKED OUT! ]

PASSWORD SPRAYING (Safe):
User 1 ──> 'Fall2026!'
User 2 ──> 'Fall2026!'
User 3 ──> 'Fall2026!' ──> [ SUCCESS! Valid Authentication ]
User 4 ──> 'Fall2026!'
(BadPasswordCount = 1 per account; lockout threshold NOT exceeded)
```

## 4. Technical Deep Dive
### Checking Account Lockout Thresholds First
Before launching *any* network authentication attack, check the domain policy:
```bash
# Using netexec over SMB
nxc smb 10.10.10.50 -u '' -p '' --pass-pol

# Using net accounts on Windows
net accounts
```
Key attributes to note:
- `Account Lockout Threshold`: e.g., 5 attempts. (If 0 or None, accounts do not lock out).
- `Lockout Observation Window`: e.g., 30 minutes.
- *Rule*: Never exceed `Threshold - 2` attempts within the observation window.

### Password Spraying Execution
#### Spraying Active Directory with NetExec:
```bash
# Spraying a single password across a user list
nxc smb 10.10.10.50 -u users.txt -p 'Welcome2026!' --continue-on-success

# Spraying WinRM
nxc winrm 10.10.10.50 -u users.txt -p 'Welcome2026!' --continue-on-success
```

#### Spraying SSH / Web Forms with Hydra:
```bash
# Targeted SSH spray (1 attempt per user)
hydra -L users.txt -p 'Company2026!' ssh://10.10.10.50 -t 4
```

## 5. Enumeration Perspective
Build accurate user lists before spraying:
- Enumerate users via SMTP `VRFY`.
- Enumerate users via LDAP anonymous binding.
- Harvest usernames from employee bios or email addresses on company websites.

## 6. Attack Perspective
Effective seasonal passwords to spray:
- `SeasonYear!` (e.g., `Summer2026!`, `Fall2026!`)
- `CompanyYear!` (e.g., `Corp2026!`)
- `Welcome1!`, `Password123!`

## 7. Defensive Perspective
Enforce strong password policies (15+ characters). Implement Multi-Factor Authentication (MFA) on all external and administrative services. Monitor domain controllers for Event ID 4625 (Failed Logon) bursts across multiple accounts.

## 8. Real-World Example
During an internal assessment, querying the domain password policy revealed a lockout threshold of 10. Spraying `Winter2026!` across 500 domain users yielded 8 valid accounts, one of which was a member of the Helpdesk Admins group.

## 9. Practical Lab Exercise
- **Objective**: Query password policy and execute a safe password spray.
- **Procedure**:
  1. Check the target domain password policy:
     ```bash
     nxc smb <dc_ip> -u 'guest' -p '' --pass-pol
     ```
  2. Generate a small candidate user list.
  3. Execute a single-password spray using `netexec`.

## 10. Common Mistakes
- Spraying passwords without checking the lockout policy first and locking out target domain accounts.
- Brute-forcing a single user with a massive wordlist like `rockyou.txt` over a network protocol.

## 11. Related Concepts
- [00-foundations/05-risk-management.md](../00-foundations/05-risk-management.md)
- [Host Credential Discovery & Harvesting](01-credential-discovery.md)
- [Active Directory Enumeration](../09-active-directory/02-ad-enumeration.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
Password spraying is the primary method for gaining initial domain user credentials in Active Directory labs.
### Where does it appear during enumeration?
Network authentication phase against SMB, WinRM, and SSH.
### How could it become part of an attack path?
Yielding valid credentials to compromise domain-joined workstations.
### Which later OSCP topic depends on it?
Active Directory exploitation and lateral movement.

## 13. Key Takeaways
- Always check password policy (`--pass-pol`) before spraying.
- Password spraying tests one password across many accounts to avoid lockouts.
- Use seasonal patterns (`SeasonYear!`).

## 14. Knowledge Check
1. Why is password spraying safer than brute-forcing in Active Directory?
2. What NetExec flag displays the domain password and lockout policy?

## Sources
- NetExec Documentation: Password Spraying.
- MITRE ATT&CK: T1110.003 - Password Spraying.
