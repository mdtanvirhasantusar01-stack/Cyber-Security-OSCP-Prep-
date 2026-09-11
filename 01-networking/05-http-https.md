# HTTP & HTTPS Protocols

> **Difficulty:** Beginner  
> **Prerequisites:** [02 - TCP/IP Protocol Suite](02-tcp-ip.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (The primary protocol for web application discovery, proxying, and exploitation)

---

## Learning Objectives
- [ ] Understand HTTP request and response structures, methods (GET, POST, PUT, DELETE), and status codes.
- [ ] Analyze HTTP headers, cookies, sessions, and authentication mechanisms.
- [ ] Understand TLS/SSL encryption mechanics and certificate validation.
- [ ] Inspect and modify HTTP traffic using `curl` and Burp Suite.

---

## 1. What Is It?
Hypertext Transfer Protocol (HTTP) is an application-layer protocol for transmitting hypermedia documents. It operates over TCP port 80 in cleartext and over TCP port 443 with TLS/SSL encryption (HTTPS).

## 2. Why Does It Matter?
The majority of initial footholds on the OSCP+ exam originate from web applications. Misconfigurations, injection flaws, and authentication weaknesses all manifest within HTTP transactions.

## 3. How Does It Work?
### HTTP Request Structure
```http
POST /login.php HTTP/1.1
Host: target.corp.local
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 35
Cookie: PHPSESSID=abcdef123456

username=admin&password=Password123%21
```
1. **Request Line**: Method (`POST`), URI path (`/login.php`), HTTP version.
2. **Headers**: Key-value pairs defining client metadata, hostnames, content types, and cookies.
3. **Empty Line**: Separates headers from body.
4. **Body**: Payload data (form parameters, JSON, XML, or file bytes).

### HTTP Response Structure
```http
HTTP/1.1 200 OK
Date: Fri, 11 Sep 2026 12:00:00 GMT
Server: Apache/2.4.52 (Ubuntu)
Set-Cookie: session=xyz789; Secure; HttpOnly
Content-Type: text/html; charset=UTF-8
Content-Length: 142

<html>...</html>
```

## 4. Technical Deep Dive
### Common HTTP Status Codes
- `200 OK`: Request succeeded.
- `301 / 302 Redirect`: Resource moved; pay attention to the `Location:` header.
- `401 Unauthorized`: Authentication required.
- `403 Forbidden`: Server refuses authorization.
- `404 Not Found`: Resource does not exist.
- `500 Internal Server Error`: Application crashed (frequently indicative of injection flaws or input errors).

### TLS Certificate Enumeration
When HTTPS is enabled, the TLS certificate contains valuable intelligence in its Subject and Subject Alternative Names (SAN) fields, often leaking internal domains, employee emails, or backend hostnames.

## 5. Enumeration Perspective
Interact with web services manually using `curl`:
```bash
# Inspect headers and redirects
curl -I http://10.10.10.50

# Follow redirects and dump headers
curl -vL http://10.10.10.50

# Inspect SSL certificate details
openssl s_client -connect 10.10.10.50:443 -showcerts
```

## 6. Attack Perspective
Attacks involve modifying parameters within the HTTP stream:
- Altering cookies to test session hijacking.
- Injecting payloads into headers (`User-Agent`, `Referer`) to test for log injection or command execution.
- Manipulating HTTP verbs (e.g., sending `PUT` to upload a webshell).

## 7. Defensive Perspective
Defenders implement HTTPS with strong ciphers, configure security headers (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`), mark session cookies as `HttpOnly` and `Secure`, and filter traffic through Web Application Firewalls (WAF).

## 8. Real-World Example
In a web assessment, viewing the TLS certificate of an HTTPS server on port 443 revealed a SAN for `dev-jenkins.internal.corp`. Adding that hostname to `/etc/hosts` routed the tester to an internal CI/CD console allowing unauthenticated script execution.

## 9. Practical Lab Exercise
- **Objective**: Analyze HTTP requests in Burp Suite.
- **Procedure**:
  1. Configure your browser to proxy through Burp Suite (`127.0.0.1:8080`).
  2. Navigate to a lab web application login page.
  3. Send the login request to Burp Repeater.
  4. Modify parameters and observe how status codes change.

## 10. Common Mistakes
- Relying exclusively on web browsers and missing hidden headers or cookies.
- Not checking HTTPS when HTTP returns an empty page or error.

## 11. Related Concepts
- [HTTP Protocol Deep Dive](../05-web-pentesting/01-http.md)
- [Burp Suite Interception & Analysis](../05-web-pentesting/02-burp-suite.md)
- [Web Directory & Content Enumeration](../05-web-pentesting/03-directory-enumeration.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To understand and exploit the primary attack surface on standalone machines.
### Where does it appear during enumeration?
Ports 80, 443, 8080, 8443 in initial Nmap scans.
### How could it become part of an attack path?
Web vulnerabilities yield the initial foothold (reverse shell) on target systems.
### Which later OSCP topic depends on it?
All Web Pentesting modules and web-based initial access.

## 13. Key Takeaways
- HTTP is stateless; sessions depend on cookies and tokens.
- Inspect headers, redirects, and SSL certificates for intelligence.

## 14. Knowledge Check
1. What does an HTTP 500 error code imply during input fuzzing?
2. What information can be gathered from an SSL certificate on port 443?

## Sources
- RFC 9110: HTTP Semantics.
- OWASP Web Security Testing Guide (WSTG).
