# PortSwigger Web Security Academy Practice Strategy

**Difficulty**: Beginner to Advanced  
**Prerequisites**: [Web Application Architecture](../05-web-pentesting/01-http.md), [HTTP Protocol](../05-web-pentesting/01-http.md)  
**Estimated Study Time**: Continuous Practice  

### OSCP Relevance
PortSwigger Academy is the gold standard for mastering web application security. While OSCP does not require deep binary exploitation, web vulnerabilities represent the most common initial access vector on the exam.

---

## High-Priority Modules for OSCP
1. **SQL Injection**:
   * Error-based, UNION attacks, and blind SQL injection.
   * Dumping database tables and executing OS commands (`xp_cmdshell`, `INTO OUTFILE`).
2. **File Upload Vulnerabilities**:
   * Content-Type bypass, extension blacklists/whitelists, `.htaccess` overrides, path traversal in filename.
3. **Command Injection**:
   * Blind command injection with time delays and out-of-band exfiltration.
4. **Server-Side Request Forgery (SSRF)**:
   * Bypassing local filters, accessing cloud metadata endpoints (`169.254.169.254`), accessing loopback admin interfaces.
5. **Path Traversal / LFI**:
   * Null byte injection, non-standard encodings, and log poisoning to RCE.

## Suggested Learning Approach
* Focus exclusively on **Apprentice** and **Practitioner** labs. (Mystery and Expert labs exceed OSCP scope).
* Replicate all browser-based exploits using `curl` and custom Python scripts to build command-line automation skills.
