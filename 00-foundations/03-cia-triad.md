# The CIA Triad

> **Difficulty:** Beginner  
> **Prerequisites:** [01 - Information Security Fundamentals](01-information-security.md)  
> **Estimated Study Time:** 1.5 hours  
> **OSCP Relevance:** High (The benchmark framework for assessing vulnerability impact and risk rating)

---

## Learning Objectives
- [ ] Define Confidentiality, Integrity, and Availability in both offensive and defensive contexts.
- [ ] Map common penetration testing findings to specific CIA triad violations.
- [ ] Articulate how vulnerability impact ratings in reporting derive from CIA impacts.

---

## 1. What Is It?
The CIA Triad is the foundational model of information security consisting of three core principles:
- **Confidentiality**: Ensuring that information is accessible only to those authorized to have access.
- **Integrity**: Safeguarding the accuracy and completeness of information and processing methods.
- **Availability**: Ensuring that authorized users have access to information and associated assets when required.

## 2. Why Does It Matter?
Every vulnerability exploited during a penetration test violates one or more tenets of the CIA triad. In the OSCP+ exam report, findings are categorized and prioritized based on their technical impact on Confidentiality, Integrity, and Availability.

## 3. How Does It Work?
```text
          [ Confidentiality ]
              /        \
             /          \
            /   SECURITY \
           /     TRIAD    \
          /                \
[ Integrity ] ──────────── [ Availability ]
```
- **Confidentiality Breaches**: LFI disclosing `/etc/shadow`, SQL injection leaking user tables, unauthorized share read access.
- **Integrity Breaches**: Arbitrary file upload overwriting web files, modifying database records, altering registry run keys.
- **Availability Breaches**: Crashing services via buffer overflow, resource exhaustion, database truncation. *(Note: DoS attacks are prohibited on the OSCP exam).*

## 4. Technical Deep Dive
In penetration testing, we evaluate CIA impacts according to CVSS metrics:
1. **Confidentiality Impact**: High when all system data can be read (e.g., obtaining `SYSTEM` on a Domain Controller and dumping NTDS.dit).
2. **Integrity Impact**: High when an attacker can modify any file, binary, or configuration on the target system.
3. **Availability Impact**: While testing in lab/exam environments, testers must avoid causing unintended denial of service. Exploits that crash processes without executing payloads destroy availability and violate exam stability guidelines.

## 5. Enumeration Perspective
When enumerating a host, identify which pillar of the triad is exposed:
- Does an API endpoint reveal user records without authentication? (Confidentiality)
- Does an anonymous FTP server allow file uploads into web directories? (Integrity)

## 6. Attack Perspective
Attackers chain minor triad violations. For example:
1. **Confidentiality Violation**: Path traversal exposes `wp-config.php` credentials.
2. **Integrity Violation**: Using database credentials to update admin password hash in `wp_users`.
3. **Full System Takeover**: Uploading a plugin webshell to achieve remote code execution.

## 7. Defensive Perspective
Defenders use cryptographic controls (AES-256, TLS) for Confidentiality; hashing (SHA-256), digital signatures, and ACLs for Integrity; and redundancy, backups, and load balancing for Availability.

## 8. Real-World Example
The 2017 Equifax breach began with an unpatched Apache Struts vulnerability violating Integrity (remote code execution), which directly escalated to a massive Confidentiality disaster compromising sensitive credit data for 147 million consumers.

## 9. Practical Lab Exercise
- **Objective**: Classify 5 findings under the CIA Triad.
- **Exercise**:
  1. An unquoted service path in Windows.
  2. An SMB share allowing read access to backups.
  3. A command injection flaw in a ping utility.
  4. A weak sudo configuration allowing `vim` as root.
  5. An SQL injection returning database version info.

## 10. Common Mistakes
- Viewing confidentiality loss as the only major risk; unauthorized integrity modifications are often far more dangerous for persistence.
- Causing denial of service in client/exam environments due to unvetted public exploit code.

## 11. Related Concepts
- [01 - Information Security Fundamentals](01-information-security.md)
- [04 - Core Security Principles & Methodology](04-security-principles.md)
- [Documenting Findings & Technical Details](../12-reporting/02-findings.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To write professional risk ratings and impact statements in the final exam report.
### Where does it appear during enumeration?
When assessing permissions on exposed files, shares, and API routes.
### How could it become part of an attack path?
Information disclosure (confidentiality) yields passwords that grant code execution (integrity).
### Which later OSCP topic depends on it?
Reporting and vulnerability impact analysis.

## 13. Key Takeaways
- Confidentiality = unauthorized reading; Integrity = unauthorized modification; Availability = operational access.
- Exploitation chains typically leverage a confidentiality leak to achieve integrity compromise.

## 14. Knowledge Check
1. Which CIA triad principle is violated when an attacker modifies a scheduled task script?
2. Why is availability testing strictly constrained during penetration testing engagements?

## Sources
- NIST FIPS PUB 199: Standards for Security Categorization of Federal Information.
- OWASP Risk Rating Methodology.
