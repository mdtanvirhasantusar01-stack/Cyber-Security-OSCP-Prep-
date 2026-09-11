# Cybersecurity Overview & OSCP+ Exam Policies

> **Difficulty:** Beginner  
> **Prerequisites:** [01 - Information Security Fundamentals](01-information-security.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** Critical (Defines the exact rules, point allocations, prohibited tools, and passing criteria)

---

## Learning Objectives
- [ ] Understand the 2026 OSCP+ exam structure, target topology, and scoring criteria.
- [ ] Identify all permitted vs. prohibited tools and techniques (Metasploit restrictions, prohibited automated tools).
- [ ] Master the proof capture and documentation requirements for valid submission.

---

## 1. What Is It?
The Offensive Security Certified Professional+ (OSCP+) is a hands-on penetration testing certification administered by OffSec. It requires candidates to demonstrate practical penetration testing capabilities across standalone hosts and an Active Directory enterprise environment under a strict 23-hour and 45-minute practical exam window, followed by 24 hours to submit a professional technical report.

## 2. Why Does It Matter?
Failing to follow exam policies results in immediate failure regardless of technical skill. Using prohibited tools (e.g., automated SQL injection scanners, commercial suites, network spoofing, or AI chatbots) or submitting incomplete proof screenshots invalidates points.

## 3. How Does It Work?
The exam environment consists of:
- **3 Stand-Alone Targets**: 20 points each (10 points for low-privilege initial access, 10 points for local privilege escalation) = 60 points maximum.
- **1 Active Directory Set**: 1 Domain Controller + 2 domain-joined clients = 40 points total.
- **Passing Threshold**: 70 out of 100 points.

```text
Stand-Alone 1 (20 pts) ──┐
Stand-Alone 2 (20 pts) ──┼──> Target: 70+ Points Required to Pass
Stand-Alone 3 (20 pts) ──┤
Active Directory (40 pts) ┘
```

> ⚠️ Needs verification: Confirm current OffSec policy regarding 10 lab bonus points (awarded for completing 80% of PEN-200 topic exercises and 30 Challenge Lab flags) and active passing score combinations.
> ⚠️ Needs verification: Verify whether OffSec currently awards partial credit for individual client compromise in the AD set (e.g., 10, 10, 20 distribution) or enforces all-or-nothing domain compromise.

## 4. Technical Deep Dive
### Weighted Exam Domains
OffSec's Body of Knowledge assigns explicit weights to skill areas:
| Domain | Weight | Operational Focus |
| :--- | :---: | :--- |
| **Documenting Findings** | **33%** | Clear, reproducible attack steps, root cause, and remediation |
| **Active Directory** | **26%** | Kerberos attacks, LDAP queries, BloodHound, ACL abuse |
| **Escalating Privileges** | **18%** | Linux and Windows local privilege escalation |
| **Identifying Vulnerabilities** | **12%** | Comprehensive port scanning, banner grabbing, service mapping |
| **Exploiting Systems** | **11%** | Manual payload delivery, reverse shells, public exploit adaptation |

Notice that **Documenting Findings (33%)** and **Active Directory (26%)** represent nearly 60% of the evaluated domain weight.

### Strict Tool Restrictions
OffSec strictly prohibits:
- **Network Spoofing**: ARP, DNS, NBNS, or IP spoofing.
- **Commercial Tools & Scanners**: Nessus, Burp Suite Professional, etc.
- **Automatic Exploitation Tools**: SQLmap, automated exploit frameworks.
- **Mass Vulnerability Scanners**: Acunetix, Nexpose, etc.
- **AI Chatbots & Interactive LLMs**: ChatGPT, Gemini, Copilot, DeepSeek, Claude.
- **Metasploit Restriction**: Permitted on **one single target machine only**. Once Metasploit functionality is used against a machine, it becomes your designated Metasploit target. Metasploit cannot be used for pivoting.

### Permitted Tools
Nmap (including NSE scripts), Nikto, Burp Suite Free / Community, DirBuster, ffuf, Gobuster, BloodHound, SharpHound, Rubeus, PowerView, NetExec (`nxc`), Evil-WinRM, Chisel, Ligolo-ng, and custom Python/Bash scripts.

## 5. Enumeration Perspective
Because automated scanners are barred, enumeration must be methodical and manual. You must understand how to interpret raw service banners, query endpoints with `curl`, and analyze responses in Burp Suite Community.

## 6. Attack Perspective
Attacks must be surgical and verified. Blindly launching automated exploits risks destabilizing targets and violating exam rules. Exploit code downloaded from public repositories (Exploit-DB) must be read, analyzed, and modified manually.

## 7. Defensive Perspective
OffSec requires you to document the defensive root cause and remediation for every finding. A professional tester doesn't just show how to break in; they explain how to fix the vulnerability and detect exploitation.

## 8. Real-World Example
Candidates who achieve 100 points on practical machine compromises but submit poorly formatted reports or missing proof screenshots fail the examination. The exam mirrors professional consulting where an unproven finding cannot be billed to a client.

## 9. Practical Lab Exercise
- **Objective**: Validate proof capture requirements on a lab machine.
- **Procedure**:
  1. Access a target machine in your authorized lab.
  2. Open an interactive shell and run `whoami` and `ip a` (or `ipconfig`).
  3. Display the contents of `proof.txt` using `cat` or `type`.
  4. Take a clean screenshot showing: (a) the command, (b) the proof hash, (c) the IP address, and (d) the shell context.

## 10. Common Mistakes
- Using Metasploit on multiple targets accidentally.
- Forgetting to capture proof screenshots before reverting a machine.
- Submitting screenshots without the target IP address or shell command visible.
- Using prohibited tools like SQLmap in the exam environment.

## 11. Related Concepts
- [Core Security Principles & Methodology](04-security-principles.md)
- [Penetration Testing Reporting Methodology](../12-reporting/01-pentest-reporting.md)
- [Evidence Capture & Proof of Concept](../12-reporting/03-evidence.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To avoid disqualification and understand the exact rules of the exam engagement.
### Where does it appear during enumeration?
Dictates which tools (e.g. ffuf, Nmap) are allowed during the discovery phase.
### How could it become part of an attack path?
Forces manual verification of vulnerabilities instead of relying on automated tools.
### Which later OSCP topic depends on it?
All subsequent modules, especially Active Directory and Reporting.

## 13. Key Takeaways
- Pass mark is 70 points; 3 standalones (60 pts) + 1 AD set (40 pts).
- Documentation accounts for 33% of the body of knowledge.
- Metasploit is limited to 1 target; AI chatbots, automated exploitation, and spoofing are strictly barred.

## 14. Knowledge Check
1. What four elements MUST be visible in an OSCP proof screenshot?
2. What are the restrictions on Metasploit during the exam?

## Sources
- OffSec Official OSCP Exam Guide (help.offsec.com).
- OffSec AI Usage Policy in Exams.
