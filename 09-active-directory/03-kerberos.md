# Kerberos Protocol & Authentication Mechanics

**Difficulty**: Advanced  
**Prerequisites**: [Active Directory Fundamentals](01-ad-fundamentals.md), [Authentication & Access Control](../03-windows/02-users-groups.md)  
**Estimated Study Time**: 4 hours  

### OSCP Relevance
1. **Is this tested on the OSCP exam?** Yes, Kerberos mechanics are central to the AD exploitation path (Kerberoasting, AS-REP roasting, Overpass-the-Hash, Silver/Golden tickets).
2. **What exam phase does this apply to?** Authentication, credential access, lateral movement, domain dominance.
3. **Typical point value / pass impact?** Direct requirement for completing the 40-point AD set.
4. **Common exam failure modes?** Time desynchronization (> 5 minutes clock skew) invalidating tickets, misunderstanding difference between TGT and TGS, using IP instead of FQDN.

---

## Learning Objectives
1. Explain the step-by-step Kerberos authentication handshake (AS-REQ/REP, TGS-REQ/REP, AP-REQ/REP).
2. Understand the roles of the Key Distribution Center (KDC), Authentication Service (AS), Ticket Granting Service (TGS), and KRBTGT account.
3. Identify how the Privilege Attribute Certificate (PAC) carries user group memberships and authorization data.
4. Diagnose and resolve Kerberos authentication errors (clock skew, name resolution, encryption downgrade).

---

## 1. Conceptual Overview
Kerberos is a ticket-based, symmetric-key authentication protocol designed to allow nodes to prove their identity over non-secure networks in a secure manner. In Active Directory, Kerberos v5 is the default authentication mechanism. Instead of sending passwords across the wire or repeatedly validating credentials, users authenticate once to the Key Distribution Center (KDC) to receive a **Ticket Granting Ticket (TGT)**, which is subsequently used to request specific **Service Tickets (TGS)** for target resources (e.g., SMB, MSSQL, HTTP).

```
+--------+            +-----------------------+            +---------------+
| Client |            | Key Distribution Ctr  |            | Target Server |
|        |            | (Domain Controller)   |            | (e.g. MSSQL)  |
+--------+            +-----------------------+            +---------------+
    |                             |                                |
    | 1. AS-REQ (Timestamp enc)   |                                |
    |---------------------------->|                                |
    | 2. AS-REP (TGT + SessKey)   |                                |
    |<----------------------------|                                |
    |                             |                                |
    | 3. TGS-REQ (TGT + SPN)      |                                |
    |---------------------------->|                                |
    | 4. TGS-REP (TGS Ticket)     |                                |
    |<----------------------------|                                |
    |                                                              |
    | 5. AP-REQ (TGS Ticket presented to Service)                  |
    |------------------------------------------------------------->|
    | 6. AP-REP (Mutual auth acknowledgment - optional)            |
    |<-------------------------------------------------------------|
```

## 2. Technical Deep-Dive & Architecture
1. **AS-REQ (Authentication Service Request)**:
   * Client sends username and a pre-authentication timestamp encrypted with the user's password-derived key (NTLM hash or AES key).
2. **AS-REP (Authentication Service Response)**:
   * KDC verifies the timestamp. If valid, KDC generates a **TGT**.
   * The TGT is encrypted with the secret key of the `krbtgt` domain service account. The response also includes a Logon Session Key encrypted with the user's secret key.
3. **TGS-REQ (Ticket Granting Service Request)**:
   * Client presents the encrypted TGT along with an Authenticator and the **Service Principal Name (SPN)** of the target service (e.g., `MSSQLSvc/db01.corp.local:1433`).
4. **TGS-REP (Ticket Granting Service Response)**:
   * KDC decrypts the TGT using the `krbtgt` key, checks user privileges in the PAC, generates a Service Ticket (TGS) encrypted with the **target service account's secret password key**, and returns it to the client.
5. **AP-REQ (Application Request)**:
   * Client delivers the TGS ticket directly to the target application server.
   * Target server decrypts the ticket using its own password hash and extracts the client's PAC.
6. **Privilege Attribute Certificate (PAC)**:
   * A data structure embedded inside tickets containing user SID, group SIDs, and privileges. Signed by both the KDC and the server to prevent privilege tampering.

## 3. Hands-on Commands & Syntax
### Inspecting Tickets in Windows
```powershell
# List cached Kerberos tickets in current session
klist

# Purge cached tickets
klist purge

# Request a ticket for a service using PowerShell
New-Object System.IdentityModel.Tokens.KerberosRequestorSecurityToken -ArgumentList "cifs/dc01.corp.local"
```

### Linux Ticket Management (Kerberos Tools)
```bash
# Obtain TGT using user password (stores in /tmp/krb5cc_*)
kinit jdoe@CORP.LOCAL

# List cached tickets
klist

# Set KRB5CCNAME environment variable to utilize ticket
export KRB5CCNAME=/tmp/krb5cc_1000
```

## 4. Tool Walkthroughs & Options
* **Rubeus**: Comprehensive C# toolset for raw Kerberos interaction, roasting, ticket requests, harvesting, and manipulation.
* **Impacket (`getTGT.py`, `ticketer.py`)**: Python suite for requesting, forging, and handling Kerberos tickets on Linux.

## 5. Step-by-Step Practical Workflow
1. Verify time sync with DC: Kerberos rejects tickets if clock skew exceeds 300 seconds (5 minutes).
2. Resolve DC FQDN in DNS.
3. Acquire initial TGT via `kinit` or user login.
4. Request TGS tickets for target services.
5. Present TGS tickets for remote administration (e.g., via WinRM or SMB).

## 6. Common Pitfalls & Defense Evasion
* *KRB_AP_ERR_SKEW*: Clock desynchronization between client and KDC. Fix: `sudo ntpdate <DC_IP>`.
* *Using IP instead of FQDN*: Kerberos requires SPN resolution via hostname; accessing `\\192.168.50.70\share` forces NTLM fallback instead of Kerberos.

## 7. Detection & Mitigation
* Event ID 4768: Kerberos TGT requested (AS-REQ).
* Event ID 4769: Kerberos Service Ticket requested (TGS-REQ).
* Event ID 4771: Kerberos pre-authentication failed (Wrong password or brute-force).

## 8. Hardening & Best Practices
* Enforce AES-256 encryption across all Kerberos interactions; disable legacy RC4-HMAC.
* Regularly rotate the `krbtgt` account password twice (forces invalidation of old tickets).

## 9. OSCP Exam Practical Tips & Time Management
* When dealing with AD machines in the exam, always add both the domain name (`corp.local`) and DC hostname (`dc01.corp.local`) to `/etc/hosts`.
* Check current ticket validity with `klist` before troubleshooting connection drops.

## 10. Exercises & Practice Scenarios
* Use Wireshark to capture an AS-REQ/AS-REP and TGS-REQ/TGS-REP exchange on a lab network. Identify which sections are encrypted and with which keys.

## 11. Real-World Penetration Testing Context
Understanding Kerberos internals separates automated script runners from senior security consultants. Enterprise breaches frequently leverage Kerberos ticket manipulation to bypass Multi-Factor Authentication (MFA) and persistence mechanisms.

## 12. Edge Cases & Advanced Scenarios
* Kerberos Unconstrained vs Constrained Delegation (S4U2self, S4U2proxy).
* Resource-Based Constrained Delegation (RBCD).
* > ⚠️ This topic requires additional research beyond raw source CS.txt. See HarmJ0y's Kerberos delegation research papers.

## 13. Cheatsheet / Quick Reference Table
| Kerberos Message | Code | Primary Purpose | Encrypted With |
| :--- | :--- | :--- | :--- |
| **AS-REQ** | 10 | Request TGT | Client Password Hash / Key |
| **AS-REP** | 11 | Deliver TGT | KRBTGT Account Key |
| **TGS-REQ** | 12 | Request Service Ticket | Presented TGT |
| **TGS-REP** | 13 | Deliver Service Ticket | Target Service Account Key |
| **AP-REQ** | 14 | Access Service | Target Service Account Key |

## 14. Troubleshooting Flowchart
```
[Kerberos Failure]
        |
   Check Error Code
   /              \
[KRB_AP_ERR_SKEW]   [KDC_ERR_S_PRINCIPAL_UNKNOWN]
        |                           |
Clock skew > 5 min             SPN does not exist or
Sync time with DC              Hostname not in DNS
```

---

## Sources & Further Reading
* [RFC 4120: The Kerberos Network Authentication Service (v5)](https://datatracker.ietf.org/doc/html/rfc4120)
* [Microsoft Kerberos Survival Guide](https://social.technet.microsoft.com/wiki/contents/articles/3633.kerberos-survival-guide.aspx)
* [SpecterOps: Kerberos & Active Directory Attacks](https://posts.specterops.io/)
