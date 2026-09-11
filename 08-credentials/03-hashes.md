# Hash Formats, Identification & Cracking

> **Difficulty:** Intermediate  
> **Prerequisites:** [01 - Host Credential Discovery & Harvesting](01-credential-discovery.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Identifying captured hash types and cracking them offline with Hashcat and John)

---

## Learning Objectives
- [ ] Identify common hash formats: NTLM, Kerberos (AS-REP, TGS), Linux shadow (SHA-512, MD5, Yescrypt), and NetNTLMv2.
- [ ] Master offline hash cracking tools: `hashcat` and `john`.
- [ ] Understand hash mode numbers and rule-based cracking.
- [ ] Differentiate between crackable hashes and relayable hashes (NetNTLMv2).

---

## 1. What Is It?
Cryptographic hashing is a one-way mathematical function that converts arbitrary data into a fixed-length string. In authentication systems, operating systems store password hashes rather than plaintext passwords. Offline hash cracking is the process of guessing candidate passwords, hashing them with the same algorithm, and comparing the results until a match is found.

## 2. Why Does It Matter?
During the OSCP+ exam, you will extract hashes from Linux `/etc/shadow`, dump Windows SAM databases, intercept NetNTLMv2 challenge-responses, and capture Kerberos tickets (Kerberoasting). You must identify the hash format immediately and execute offline cracking without errors.

## 3. How Does It Work?
```text
Candidate Password ('Password123!') ──> [ Hash Algorithm (e.g., NTLM) ] ──> Computed Hash
                                                                                   │
                                                                   Matches Stolen Hash?
                                                                      ├── YES ──> Password Cracked!
                                                                      └── NO  ──> Try Next Password
```

## 4. Technical Deep Dive
### Hash Identification & Hashcat Mode Reference
| Hash Type | Source / Protocol | Example / Identifier | Hashcat Mode (`-m`) | John Format |
| :--- | :--- | :--- | :---: | :--- |
| **NTLM** | Windows SAM / NTDS.dit | `32-char hex: e8f9703b18b08...` | **1000** | `nt` |
| **NetNTLMv2** | Responder / SMB capture | `user::domain:challenge:hash...` | **5600** | `netntlmv2` |
| **Kerberos 5 TGS (Kerberoast)**| `GetUserSPNs.py` | `$krb5tgs$23$*user$domain*...` | **13100** | `krb5tgs` |
| **Kerberos 5 AS-REP** | `GetNPUsers.py` | `$krb5asrep$23$user@domain:...` | **18200** | `krb5asrep` |
| **Linux SHA-512** | `/etc/shadow` | `$6$salt$encryptedhash...` | **1800** | `sha512crypt` |
| **Linux MD5** | `/etc/shadow` (legacy) | `$1$salt$encryptedhash...` | **500** | `md5crypt` |
| **Linux Yescrypt** | `/etc/shadow` (modern) | `$y$j9T$salt$encryptedhash...` | **32000** | `yescrypt` |

### Hash Cracking Commands
#### Using Hashcat:
```bash
# Crack NTLM hashes
hashcat -m 1000 hashes.txt /usr/share/wordlists/rockyou.txt

# Crack Kerberoast TGS tickets
hashcat -m 13100 kerb_hashes.txt /usr/share/wordlists/rockyou.txt

# Crack AS-REP roast hashes
hashcat -m 18200 asrep_hashes.txt /usr/share/wordlists/rockyou.txt

# Crack NetNTLMv2 hashes
hashcat -m 5600 netntlm.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```

#### Using John the Ripper:
```bash
# John automatically detects most hash types
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
john --show hashes.txt
```

## 5. Enumeration Perspective
Identify the hash format before running cracking tools:
```bash
# Use hash-identifier or hashid
hashid -m '$krb5tgs$23$*...'
```

## 6. Attack Perspective
- **NTLM Hashes**: Can be cracked offline, OR used directly in **Pass-the-Hash (PtH)** attacks without cracking!
- **NetNTLMv2 Hashes**: CANNOT be used in Pass-the-Hash attacks; they must either be cracked offline or relayed via NTLM relay attacks.

## 7. Defensive Perspective
Enforce complex passwords to defeat dictionary cracking. Disable legacy LM and NTLMv1 protocols. Enforce Kerberos AES encryption over RC4 to make Kerberoasting computationally impractical.

## 8. Real-World Example
An Active Directory Kerberoasting attack against service account `svc_sql` returned a TGS ticket hash. Running Hashcat mode `13100` with `rockyou.txt` cracked the password in 14 seconds: `Password2026!`.

## 9. Practical Lab Exercise
- **Objective**: Crack an NTLM hash and a Kerberos ticket using Hashcat.
- **Procedure**:
  1. Create a test NTLM hash on Kali:
     ```bash
     echo -n "Password123!" | iconv -t utf16le | openssl md4
     ```
  2. Save the hash to `test.hash`.
  3. Crack using Hashcat:
     ```bash
     hashcat -m 1000 test.hash /usr/share/wordlists/rockyou.txt
     ```

## 10. Common Mistakes
- Trying to Pass-the-Hash with NetNTLMv2 hashes (PtH requires raw NTLM hashes).
- Using the wrong Hashcat mode number (e.g., using mode 1000 for Kerberos tickets).

## 11. Related Concepts
- [01 - Host Credential Discovery & Harvesting](01-credential-discovery.md)
- [01-networking/08-kerberos.md](../01-networking/08-kerberos.md)
- [Service Principal Names (SPNs) & Kerberoasting](../09-active-directory/05-spns.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
Offline hash cracking is the standard method for converting dumped hashes and Kerberos tickets into plaintext credentials.
### Where does it appear during enumeration?
Following SAM dumps, `/etc/shadow` reads, and Kerberoasting.
### How could it become part of an attack path?
Cracking a service account hash grants administrative access to internal hosts.
### Which later OSCP topic depends on it?
Active Directory exploitation and lateral movement.

## 13. Key Takeaways
- Memorize Hashcat modes: NTLM (1000), Kerberoast (13100), AS-REP (18200), NetNTLMv2 (5600).
- NTLM hashes can be passed (PtH); NetNTLMv2 hashes cannot.

## 14. Knowledge Check
1. What is the Hashcat mode number for cracking Kerberoast TGS tickets?
2. Why can an NTLM hash be used in a Pass-the-Hash attack, while a NetNTLMv2 hash cannot?

## Sources
- Hashcat Official Wiki (hashcat.net/wiki).
- John the Ripper Documentation.
