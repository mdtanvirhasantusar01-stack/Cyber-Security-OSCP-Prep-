# Risk Management & Lab Safety

> **Difficulty:** Beginner  
> **Prerequisites:** [01 - Information Security Fundamentals](01-information-security.md)  
> **Estimated Study Time:** 1.5 hours  
> **OSCP Relevance:** High (Essential for professional ethics, lab scope containment, and avoiding exam disqualification)

---

## Learning Objectives
- [ ] Understand legal authorization, scope boundaries, and ethical rules of engagement.
- [ ] Implement safe testing practices to prevent accidental service disruption or host lockouts.
- [ ] Assess risk using standardized methodologies (likelihood vs. impact).

---

## 1. What Is It?
Risk management is the process of identifying, evaluating, and mitigating risks within an organization. In penetration testing, risk management governs how tests are conducted: ensuring activities remain within the authorized scope, avoiding destructive commands, managing account lockout policies, and protecting sensitive data discovered during testing.

## 2. Why Does It Matter?
Crossing scope boundaries or crashing production systems transforms a legitimate penetration test into an illegal unauthorized intrusion or a catastrophic business outage. In the OSCP+ exam, attacking out-of-scope networks (e.g., student gateway systems) or employing destructive actions will lead to immediate exam termination.

## 3. How Does It Work?
Risk is calculated as:
$$\text{Risk} = \text{Likelihood} \times \text{Impact}$$

In penetration testing:
- **Likelihood**: How easily can an attacker discover and exploit this vulnerability?
- **Impact**: If exploited, what damage does it cause to the organization's CIA triad?

## 4. Technical Deep Dive
### Safe Operational Practices in Labs & Exams
1. **Account Lockout Awareness**: Before running password spraying or brute-force tools (Hydra, NetExec), always query the domain lockout policy (`net accounts` or LDAP policy). Spraying passwords without knowing the lockout threshold (`BadPasswordCount`) can lock out every administrative user in the domain.
2. **Non-Destructive Payloads**: When validating command injection or file writes, never delete files (`rm -rf`) or overwrite core binaries. Use harmless verification commands:
   ```bash
   id
   whoami
   echo "test_poc" > /tmp/proof_validation.txt
   ```
3. **Exploit Review**: Never execute public exploit code without reading it line-by-line. Many public scripts contain hardcoded shellcode, backdoors, or commands that wipe disks.
4. **Target Stability**: Memory corruption exploits or kernel exploits can cause blue screens of death (BSOD) or kernel panics. In an exam, crashing a machine wastes valuable time waiting for a proctor-approved revert.

## 5. Enumeration Perspective
During enumeration, note any environmental constraints:
- Are there high-availability clusters?
- Does the target have strict IDS/IPS rate limits?
- What are the domain password policy parameters?

## 6. Attack Perspective
Professional penetration testers maintain reversibility. Every file created must be tracked for cleanup; every configuration modified must be documented so it can be restored to its original state.

## 7. Defensive Perspective
Organizations manage risk by maintaining accurate asset inventories, implementing vulnerability management lifecycles, and restricting privileged administrative access through Privileged Access Management (PAM) tools.

## 8. Real-World Example
A penetration testing firm once ran an automated brute-force tool against an enterprise Active Directory domain during business hours. The tool exceeded the account lockout threshold, locking out 5,000 employees simultaneously and halting all company operations for four hours.

## 9. Practical Lab Exercise
- **Objective**: Check password lockout thresholds before launching an authentication attack.
- **Procedure**:
  1. On a domain-joined Windows machine, execute:
     ```powershell
     net accounts
     ```
  2. Identify `Lockout threshold`, `Lockout duration (mins)`, and `Lockout observation window (mins)`.
  3. Determine how many password guesses can safely be attempted per account.

## 10. Common Mistakes
- Executing exploits downloaded from Exploit-DB without checking target operating system version or payload parameters.
- Exceeding domain password lockout thresholds during Active Directory password spraying.
- Modifying target system files permanently without recording the original configuration.

## 11. Related Concepts
- [01 - Information Security Fundamentals](01-information-security.md)
- [02 - Password Attacks & Spraying](../08-credentials/02-password-attacks.md)
- [01 - Penetration Testing Reporting Methodology](../12-reporting/01-pentest-reporting.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To avoid locking domain accounts or crashing targets during the 24-hour practical exam.
### Where does it appear during enumeration?
When checking domain security policies via LDAP or NetExec.
### How could it become part of an attack path?
Guiding safe, calibrated password spraying attacks that do not trigger lockouts.
### Which later OSCP topic depends on it?
Active Directory password attacks and post-exploitation reporting.

## 13. Key Takeaways
- Always inspect domain lockout thresholds before spraying passwords.
- Verify exploit code before execution; maintain reversibility for all changes.
- Never exceed the authorized scope of engagement.

## 14. Knowledge Check
1. How do you determine the domain account lockout threshold in Active Directory?
2. What are the operational risks of executing unverified kernel exploits?

## Sources
- NIST SP 800-30: Guide for Conducting Risk Assessments.
- OffSec PEN-200 Course Guide.
