# Reconnaissance & Enumeration Methodology

> **Difficulty:** Intermediate  
> **Prerequisites:** [00-foundations/04-security-principles.md](../00-foundations/04-security-principles.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (The defining discipline for discovering valid attack paths and avoiding dead ends)

---

## Learning Objectives
- [ ] Internalize the discipline of cyclical enumeration: discovering, identifying, interpreting, and re-enumerating.
- [ ] Apply structured note-taking and attack-surface mapping to prevent missed vectors.
- [ ] Understand when to proceed with exploitation versus when to deepen enumeration.
- [ ] Master re-enumeration after obtaining new access credentials or shell privileges.

---

## 1. What Is It?
Enumeration is the active, systematic interrogation of target networks, services, applications, and operating systems to discover actionable attack surfaces. Rather than a one-time scanning task, enumeration is a continuous discipline performed at every tier of access: external, low-privilege internal, elevated local, and domain-wide.

## 2. Why Does It Matter?
90% of exam failures on the OSCP+ stem not from exploitation difficulty, but from incomplete enumeration. When candidates run into walls, it is almost always because they missed an exposed web directory, failed to enumerate a non-standard port, or did not re-enumerate the machine after obtaining initial shell access.

## 3. How Does It Work?
### The Cyclical Enumeration Architecture
```text
[ Initial Scope ] ──> Port Discovery ──> Service Fingerprinting ──> Web/Service Enum
                                                                           │
                                                                           ▼
[ Root / DC ] <── Re-enum Local <── Privilege Escalation <── Initial Shell Access
```
1. **Network Discovery**: Identify live hosts and reachable ports.
2. **Service Mapping**: Determine exact daemon versions, banners, and default behaviors.
3. **Application Probing**: Map directories, parameters, authentication prompts, and endpoints.
4. **Hypothesis Formation**: Correlate findings into viable attack paths.
5. **Re-Enumeration**: As soon as credentials or shells are achieved, repeat the loop from the new vantage point.

## 4. Technical Deep Dive
### The Attack Surface Ledger
Maintain an attack-surface ledger for every target machine in your notes:
```text
Target IP: 10.10.10.150
┌──────┬──────────┬────────────────────────────┬─────────────────────────────┬────────┐
│ Port │ Protocol │ Service / Version          │ Identified Attack Vectors   │ Status │
├──────┼──────────┼────────────────────────────┼─────────────────────────────┼────────┤
│ 22   │ TCP      │ OpenSSH 8.9p1 Ubuntu       │ Password auth enabled?      │ Tested │
│ 80   │ TCP      │ Apache 2.4.52 (WordPress)  │ Plugin vuln? User enum?     │ Active │
│ 445  │ TCP      │ Samba smbd 4.15.13         │ Null session? Backups?      │ Done   │
│ 3306 │ TCP      │ MySQL 8.0 (Local only)     │ Creds in wp-config.php?     │ Queued │
└──────┴──────────┴────────────────────────────┴─────────────────────────────┴────────┘
```
Never abandon a machine until every service row has been investigated deeply.

## 5. Enumeration Perspective
When scanning a host, ask:
- What services are exposed externally?
- What internal services are listening on `127.0.0.1`?
- What services are filtered by firewall rules that might be accessible via a pivot?

## 6. Attack Perspective
Attacks succeed because enumeration uncovered a gap between system assumptions: e.g., the developer assumed `/admin` was inaccessible, but directory fuzzing discovered `/admin_test/` was left unprotected.

## 7. Defensive Perspective
Defenders limit enumeration by minimizing exposed ports, disabling banner disclosures (e.g., `ServerTokens Prod` in Apache), implementing rate limiting, and alerting on port-scanning traffic.

## 8. Real-World Example
A student spent 6 hours attempting to exploit an Apache web server with no success. Taking a step back and performing a full-port scan (`-p-`), they discovered port `8000` listening on a custom Python web service with an unauthenticated command execution endpoint, granting a shell in 2 minutes.

## 9. Practical Lab Exercise
- **Objective**: Create a comprehensive attack surface ledger for a lab machine.
- **Procedure**:
  1. Perform a full-port scan of a lab target.
  2. Create a markdown table mapping every open port.
  3. List at least two specific investigation questions for each port before launching exploit tools.

## 10. Common Mistakes
- Relying on default Nmap scans (top 1000 ports only) and missing high-port services.
- Jumping to Metasploit immediately after seeing a service name without verifying version and configuration.
- Failing to re-enumerate after getting a low-privilege shell.

## 11. Related Concepts
- [00-foundations/04-security-principles.md](../00-foundations/04-security-principles.md)
- [Nmap Network Scanning](02-nmap.md)
- [Web Application Enumeration](03-web-enumeration.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To prevent rabbit holes and systematically uncover the intended exam attack path.
### Where does it appear during enumeration?
The entire reconnaissance and local discovery phase.
### How could it become part of an attack path?
By revealing the exact misconfiguration or version required for exploitation.
### Which later OSCP topic depends on it?
All exploitation, privilege escalation, and Active Directory modules.

## 13. Key Takeaways
- Enumeration is cyclical: re-enumerate after every increase in privileges.
- Maintain an attack surface ledger to track tested vs. untested vectors.

## 14. Knowledge Check
1. Why is re-enumeration essential after obtaining an initial low-privilege shell?
2. What is an attack surface ledger, and why is it critical for time management?

## Sources
- OffSec PEN-200 Enumeration Guidelines.
- NIST SP 800-115.
