# Lightweight Directory Access Protocol (LDAP)

> **Difficulty:** Intermediate  
> **Prerequisites:** [03 - Common TCP & UDP Ports](03-tcp-udp-ports.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (The core querying protocol for Active Directory domain reconnaissance)

---

## Learning Objectives
- [ ] Understand LDAP architecture, directory information trees (DIT), and distinguished names (DN).
- [ ] Query LDAP anonymously and with low-privilege domain credentials.
- [ ] Extract users, groups, computers, and SPNs via LDAP queries.
- [ ] Differentiate between cleartext LDAP (port 389) and LDAPS (port 636).

---

## 1. What Is It?
Lightweight Directory Access Protocol (LDAP) is an open, vendor-neutral application protocol used for managing and accessing distributed directory information services over IP. It operates on TCP port 389 (cleartext) and TCP port 636 (LDAPS over TLS). In Windows environments, LDAP is the primary database querying mechanism for Active Directory.

## 2. Why Does It Matter?
In the OSCP+ Active Directory exam section, you are provided initial low-privilege domain credentials. LDAP is the protocol used to map the entire domain: discovering all domain controllers, users, administrative groups, service accounts, and computers.

## 3. How Does It Work?
Active Directory objects are stored hierarchically and addressed using **Distinguished Names (DN)**:
```text
CN=Administrator,CN=Users,DC=corp,DC=local
│                 │        │       │
└─ Common Name    │        └───────┴─ Domain Components (corp.local)
                  └─ Container / Organizational Unit (OU)
```
- **Base DN**: Defines the search root (e.g., `DC=corp,DC=local`).
- **Scope**: Base, One-Level, or Subtree.
- **Filter**: Criteria defining objects to return (e.g., `(&(objectClass=user)(servicePrincipalName=*))`).

## 4. Technical Deep Dive
### Anonymous LDAP Binding
Historically, LDAP servers permitted unauthenticated (anonymous) queries. While modern Active Directory disables this by default, misconfigured domain controllers still permit anonymous enumeration:
```bash
# Querying root DSE anonymously
ldapsearch -x -H ldap://10.10.10.50 -s base namingcontexts
```

### Authenticated Domain Enumeration
With low-privilege domain credentials, LDAP reveals all domain information:
```bash
# Search for all users using ldapsearch
ldapsearch -x -H ldap://10.10.10.50 -D "user@corp.local" -w "Password123" -b "DC=corp,DC=local" "(objectClass=user)" sAMAccountName description
```

## 5. Enumeration Perspective
When port 389 is discovered open on a target:
1. Identify the domain name from the root DSE (`defaultNamingContext`).
2. Test anonymous bind.
3. Once credentials are obtained, extract all user descriptions (which frequently contain passwords).

## 6. Attack Perspective
- **Description Field Passwords**: Administrators often write initial passwords in the user `description` attribute.
- **SPN Discovery**: Querying for accounts with a non-null `servicePrincipalName` identifies Kerberoasting targets.
- **Unconstrained Delegation**: Querying for accounts with `TRUSTED_FOR_DELEGATION`.

## 7. Defensive Perspective
Enforce LDAP signing and LDAPS (channel binding). Restrict permissions so that sensitive attributes (like LAPS passwords or BitLocker keys) are only readable by authorized Tier-0 administrators.

## 8. Real-World Example
During domain enumeration, querying the `description` attribute of 2,000 domain users via LDAP revealed: `CN=backup_svc, description="Temporary password: Password2026!"`. That service account was a member of the Domain Admins group.

## 9. Practical Lab Exercise
- **Objective**: Query Active Directory users using `ldapsearch`.
- **Procedure**:
  1. Retrieve the base DN:
     ```bash
     ldapsearch -x -H ldap://<dc_ip> -s base
     ```
  2. Query all users with descriptions:
     ```bash
     ldapsearch -x -H ldap://<dc_ip> -D "DOMAIN\user" -w "pass" -b "DC=domain,DC=local" "(objectCategory=person)" sAMAccountName description
     ```

## 10. Common Mistakes
- Not checking user description attributes during initial AD enumeration.
- Forgetting to escape special characters in LDAP filter queries.

## 11. Related Concepts
- [Kerberos Authentication Protocol](08-kerberos.md)
- [Active Directory Architecture & Fundamentals](../09-active-directory/01-ad-fundamentals.md)
- [Active Directory Enumeration](../09-active-directory/02-ad-enumeration.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
LDAP is the engine powering domain reconnaissance tools (BloodHound, NetExec, PowerView).
### Where does it appear during enumeration?
Port 389 and 636 on Domain Controllers.
### How could it become part of an attack path?
Finding plaintext passwords in user descriptions or identifying Kerberoasting targets.
### Which later OSCP topic depends on it?
All Active Directory enumeration and exploitation modules.

## 13. Key Takeaways
- LDAP organizes AD objects via Distinguished Names (DNs).
- Query user descriptions and SPNs immediately upon getting domain credentials.

## 14. Knowledge Check
1. What LDAP filter syntax searches for all user accounts that possess an SPN?
2. What information does querying the Root DSE provide?

## Sources
- RFC 4511: Lightweight Directory Access Protocol (LDAP).
- Microsoft Active Directory Technical Reference.
