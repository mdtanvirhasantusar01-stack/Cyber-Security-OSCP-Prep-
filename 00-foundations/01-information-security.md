# Information Security Fundamentals

> **Difficulty:** Beginner  
> **Prerequisites:** None  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** High (Establishes the security model, trust boundaries, and professional testing mindset)

---

## Learning Objectives
- [ ] Define the fundamental concepts of Information Security and distinguish between threats, vulnerabilities, and risks.
- [ ] Understand security trust boundaries and how unauthorized access violates system assumptions.
- [ ] Articulate the difference between automated vulnerability scanning and objective-based penetration testing.

---

## 1. What Is It?
Information Security (InfoSec) is the practice of protecting information and information systems from unauthorized access, use, disclosure, disruption, modification, or destruction. In the context of offensive cybersecurity and penetration testing, InfoSec defines the rules of engagement, trust boundaries, and protective controls that an attacker attempts to circumvent and that a tester evaluates.

## 2. Why Does It Matter?
In offensive security, you cannot exploit what you do not understand. Information security principles explain *why* controls exist, *how* trust boundaries are constructed, and *where* architecture fails. Flaws rarely occur in isolated components; they occur at the boundaries where systems, users, and networks interface.

## 3. How Does It Work?
Information systems establish trust boundaries:
```text
[ External / Untrusted Network ] 
              │
      (Firewall / DMZ)
              ↓
[ Semi-Trusted Zone / Web App ] 
              │
    (Authentication / ACLs)
              ↓
[ Internal Trusted Core / Active Directory / Databases ]
```
Penetration testers evaluate the integrity of these trust boundaries by identifying weaknesses in people, processes, and technologies that allow unauthorized transit from untrusted to trusted contexts.

## 4. Technical Deep Dive
An effective security model relies on three fundamental constructs:
1. **Vulnerability**: A flaw or weakness in system design, implementation, or operation and management that could be exploited to violate system security policy.
2. **Threat**: Any circumstance or event with the potential to adversely impact organizational operations, assets, or individuals through unauthorized access, destruction, disclosure, or modification.
3. **Risk**: A measure of the extent to which an entity is threatened by a potential circumstance or event, typically evaluated as a function of the likelihood of a vulnerability being exploited and the resulting adverse impact.

NIST SP 800-115 emphasizes that penetration testing goes beyond automated vulnerability discovery: it validates the exploitability of vulnerabilities and models real-world adversary behavior.

## 5. Enumeration Perspective
During reconnaissance, an ethical hacker identifies where trust boundaries are enforced:
- Are management ports exposed directly to the public internet?
- Does an application blindly trust user-supplied headers or cookies?
- Is internal service communication unauthenticated?

## 6. Attack Perspective
Attackers do not view systems as isolated boxes; they view them as interconnected chains of trust. A low-severity finding (e.g., directory listing revealing usernames) becomes critical when paired with credential spraying, leading to internal network access and domain takeover.

## 7. Defensive Perspective
Defenders implement defense-in-depth: layering perimeter firewalls, network segmentation, strong multi-factor authentication, endpoint detection and response (EDR), and principle of least privilege so that the failure of a single control does not compromise the enterprise.

## 8. Real-World Example
In many historic breaches, attackers gained initial access through an unpatched third-party vendor portal (a low-security external asset), bypassed weak internal segmentation, and leveraged unsegmented network routes to compromise central databases containing millions of records.

## 9. Practical Lab Exercise
- **Objective**: Identify trust boundaries in a sample scenario.
- **Procedure**:
  1. Review a target network diagram containing an external web server, DMZ, and internal domain controller.
  2. List all points where user input crosses from an untrusted client to an internal process.
  3. Determine what security controls should exist at each boundary.

## 10. Common Mistakes
- Confusing vulnerability assessment (running a scanner to list flaws) with penetration testing (validating attack paths).
- Viewing security findings in isolation rather than exploring how multiple minor weaknesses correlate into an attack path.

## 11. Related Concepts
- [The CIA Triad](03-cia-triad.md)
- [Core Security Principles & Methodology](04-security-principles.md)
- [Reconnaissance & Enumeration Methodology](../04-enumeration/01-enumeration-methodology.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
OSCP exams evaluate your ability to think like an attacker while maintaining the rigor of a professional security tester. Understanding security models prevents rabbit holes and guides systematic methodology.
### Where does it appear during enumeration?
When analyzing service exposures and network topologies.
### How could it become part of an attack path?
By identifying architectural assumptions that fail when inputs cross trust boundaries.
### Which later OSCP topic depends on it?
Active Directory security relationships and pivoting across network segments.

## 13. Key Takeaways
- Security is systemic; vulnerabilities exist where trust boundaries are weakly enforced.
- Penetration testing validates exploitability and maps attack paths, unlike passive scanning.

## 14. Knowledge Check
1. What is the fundamental difference between a vulnerability and an attack path?
2. Why is network segmentation critical in preventing lateral movement?

## Sources
- NIST SP 800-115: Technical Guide to Information Security Testing and Assessment.
- OffSec PEN-200 Course Syllabus.
