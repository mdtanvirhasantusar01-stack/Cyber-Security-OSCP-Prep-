# Core Security Principles & Methodology

> **Difficulty:** Beginner  
> **Prerequisites:** [01 - Information Security Fundamentals](01-information-security.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (The central operating methodology for discovering, hypothesizing, and validating attack paths)

---

## Learning Objectives
- [ ] Master the cyclical penetration testing methodology loop: Observe → Enumerate → Hypothesize → Validate.
- [ ] Apply the Seven-Question Model to every discovered port, service, and misconfiguration.
- [ ] Understand the crucial distinction between a static finding and a viable attack path.
- [ ] Adopt the structured problem-solving definition of "Try Harder".

---

## 1. What Is It?
Methodology is the systematic framework that guides a penetration tester's decisions. Rather than randomly running exploit scripts, professional testing relies on an iterative scientific loop:
```text
Observe → Enumerate → Hypothesize → Validate → Exploit → Escalate → Pivot → Re-enumerate → Document → Repeat
```

## 2. Why Does It Matter?
Without a structured methodology, testers fall into "rabbit holes"—spending hours attempting to exploit a non-vulnerable service because they lack a systematic hypothesis-testing approach. OffSec's famous motto, "Try Harder", does not mean running more brute-force commands; it means increasing the rigor and quality of your reasoning.

## 3. How Does It Work?
### The Cyclical Enumeration Loop
```text
   ┌───────────────────────────────────────────────┐
   │                                               ▼
[ Discover ] ──> [ Identify ] ──> [ Enumerate Deeply ] ──> [ Interpret Evidence ]
                                                                   │
                                                                   ▼
[ Re-enumerate ] <── [ Escalate / Exploit ] <── [ Validate ] <── [ Hypothesize ]
```
Every time a new privilege or vantage point is achieved (e.g., getting a low-privilege shell, compromising a domain user), the attack surface changes. You must re-enumerate under the new identity.

## 4. Technical Deep Dive
### The Seven-Question Model
For every finding on a target, answer these seven questions before acting:
1. **What is it?** (Exact protocol, service name, version, and running context).
2. **Why does it exist?** (Business function, administrative tool, default component).
3. **How does it work technically?** (Authentication flow, listening port, underlying binary).
4. **How would enumeration reveal it?** (Port scan, banner grabbing, directory brute-forcing, RPC query).
5. **How could it become an attack path in an authorized lab?** (Known CVE, default credentials, misconfigured permissions, code injection).
6. **How should it be defended or detected?** (Patching, input validation, network filtering, logging).
7. **Which other concepts does it connect to?** (Does it expose credentials for SSH? Does it connect to an internal database? Does it run under a domain service account?).

### Finding versus Attack Path
A version number is evidence for a hypothesis, not proof of exploitability:
```text
Apache 2.4.49 Detected
       │
       ▼
Is the vulnerable module (mod_cgi) enabled?
       │
       ▼
Is the URI path accessible through the reverse proxy?
       │
       ▼
Can traversal escape the DocumentRoot?
       │
       ▼
Does the web user have execution permissions?
       │
       ▼
Viable Attack Path Confirmed!
```

## 5. Enumeration Perspective
Enumeration is evidence collection. Output from tools like Nmap, `curl`, and NetExec is raw evidence. Your job is to correlate this evidence into testable hypotheses.

## 6. Attack Perspective
An attack path is successful only when all prerequisite conditions are satisfied. If an exploit fails, do not blindly alter five variables at once; consult the troubleshooting tree to identify which prerequisite was violated.

## 7. Defensive Perspective
Understanding the attack loop allows defenders to insert tripwires at each stage: canary files in shares, honey tokens in Active Directory, and alerts on rapid port scans or Kerberos ticket requests.

## 8. Real-World Example
In complex enterprise pentests, initial access frequently comes from an unauthenticated API endpoint that discloses a single employee email. Correlating that email against an external password spraying attack yields a valid domain account, which then leverages an ACL edge in BloodHound to compromise the domain.

## 9. Practical Lab Exercise
- **Objective**: Apply the Seven-Question Model to an open service.
- **Procedure**:
  1. Scan a lab target and identify an exposed service (e.g., port 445 SMB).
  2. Complete the Seven-Question worksheet before launching any tool.
  3. Formulate two testable hypotheses (e.g., "Guest access is enabled", "Host is vulnerable to MS17-010").
  4. Test each hypothesis with minimal, controlled probes.

## 10. Common Mistakes
- Mistaking a CVE description for an immediate exploit path without checking target architecture or configuration.
- Giving up on a machine without re-enumerating after getting initial shell access.
- Randomly guessing passwords or spraying exploits without forming a clear hypothesis.

## 11. Related Concepts
- [01 - Information Security Fundamentals](01-information-security.md)
- [01 - Reconnaissance & Enumeration Methodology](../04-enumeration/01-enumeration-methodology.md)
- [05 - Exploit Troubleshooting & The Stuck Protocol](../06-exploitation/05-exploitation-troubleshooting.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
The exam is designed to test your ability to work through unfamiliar machines under time pressure using disciplined reasoning.
### Where does it appear during enumeration?
Throughout every phase of the exam, from initial TCP scans to domain controller takeover.
### How could it become part of an attack path?
By systematically identifying and testing multi-stage attack chains.
### Which later OSCP topic depends on it?
All exploitation, privilege escalation, and lateral movement modules.

## 13. Key Takeaways
- Penetration testing is an evidence-driven scientific process.
- Re-enumeration is mandatory every time your access level changes.
- "Try Harder" means thinking more clearly, not executing more random commands.

## 14. Knowledge Check
1. Why is re-enumeration necessary after obtaining a low-privilege shell?
2. What are the 7 questions in the Seven-Question Model?

## Sources
- OffSec PEN-200 Methodology Reference.
- NIST SP 800-115.
