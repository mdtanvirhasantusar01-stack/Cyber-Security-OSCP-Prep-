# Web Application Enumeration

> **Difficulty:** Intermediate  
> **Prerequisites:** [01-networking/05-http-https.md](../01-networking/05-http-https.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Web discovery reveals hidden directories, admin portals, API endpoints, and vhosts)

---

## Learning Objectives
- [ ] Execute directory and file brute-forcing using `ffuf` and `gobuster`.
- [ ] Enumerate Virtual Hosts (vhosts) and subdomains via HTTP Host header fuzzing.
- [ ] Profile web technologies and CMS platforms (WordPress, Joomla, Drupal) using `whatweb` and `wpscan`.
- [ ] Inspect client-side source code, comments, JavaScript files, and robot directives.

---

## 1. What Is It?
Web application enumeration is the process of mapping an application's attack surface: discovering unlinked files, hidden administrative directories, backup archives, API routes, virtual hosts, and underlying technology stacks.

## 2. Why Does It Matter?
Applications rarely link directly to their vulnerable components. Admin login portals, database management scripts (`phpmyadmin`), install files, and backup archives are hidden from standard site navigation. Content discovery brute-forces these hidden endpoints.

## 3. How Does It Work?
### Fuzzing Techniques
- **Directory Discovery**: Requesting `/word/` from a wordlist to identify status codes 200, 301, 401, or 403.
- **File Discovery**: Appending relevant file extensions (`.php`, `.txt`, `.bak`, `.zip`, `.html`).
- **Virtual Host Discovery**: Altering the `Host:` request header to detect virtual host routing.

## 4. Technical Deep Dive
### Tool Comparison: `ffuf` vs. `gobuster`
`ffuf` is fast, flexible, and permits fuzzing any component of an HTTP request:
```bash
# Directory and file fuzzing with ffuf
ffuf -u http://10.10.10.50/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -e .php,.txt,.html -mc 200,301,302,401,403

# Virtual Host Fuzzing with ffuf
ffuf -u http://10.10.10.50/ -H "Host: FUZZ.target.corp" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs <default_response_size>
```
*Note*: When fuzzing vhosts, filter out default responses using `-fs <size>` (filter size) or `-fw <words>`.

### Key Discovery Wordlists (SecLists)
- Directories: `/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt`
- Files: `/usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt`
- Common Fast Discovery: `/usr/share/seclists/Discovery/Web-Content/common.txt`

### Manual Inspection Checklist
Before running brute-force tools, check:
1. `/robots.txt`: Lists directories explicitly hidden from search engine crawlers.
2. `/sitemap.xml`: XML map of application URLs.
3. Page Source: Inspect HTML comments (`<!-- TODO: Remove admin creds -->`) and developer notes.
4. JavaScript Assets: Inspect `.js` files for internal API endpoints, hardcoded JWT tokens, or backend routes.

## 5. Enumeration Perspective
When analyzing fuzzing output:
- `301 / 302`: Indicates a redirect. Pay attention to destination paths (`/admin/login.php`).
- `403 Forbidden`: Confirms the directory exists. Try file extensions inside it (`/admin/index.php`).

## 6. Attack Perspective
Discovering an unlinked upload directory (`/uploads/`) or a forgotten backup file (`/backup.zip`) frequently provides source code or webshell execution paths.

## 7. Defensive Perspective
Ensure directory listing is disabled (`Options -Indexes` in Apache). Remove staging files, `.git` repositories, and backups from production web roots. Implement strict virtual host configurations that drop unmatched host headers.

## 8. Real-World Example
In a target machine, directory fuzzing with extension `.bak` revealed `/config.php.bak`. The backup file displayed the raw PHP code containing database credentials and a secret salt, which allowed generating an administrative session cookie.

## 9. Practical Lab Exercise
- **Objective**: Discover hidden endpoints and virtual hosts using `ffuf`.
- **Procedure**:
  1. Run `ffuf` against a lab web target:
     ```bash
     ffuf -u http://<target_ip>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt
     ```
  2. Test for virtual hosts:
     ```bash
     ffuf -u http://<target_ip>/ -H "Host: FUZZ.<domain>" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
     ```

## 10. Common Mistakes
- Not specifying extensions (`-e .php,.txt,.bak`) during directory brute-forcing.
- Forgetting to filter default response sizes (`-fs`) during virtual host fuzzing, resulting in thousands of false positives.

## 11. Related Concepts
- [01-networking/05-http-https.md](../01-networking/05-http-https.md)
- [Web Directory & Content Enumeration](../05-web-pentesting/03-directory-enumeration.md)
- [Web Pentest Cheat Sheet](../15-cheatsheets/web.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
Directory and vhost discovery are the primary methods for finding vulnerable web components.
### Where does it appear during enumeration?
Immediately upon finding port 80 or 443 open.
### How could it become part of an attack path?
Locating an unauthenticated administrative interface or sensitive backup file.
### Which later OSCP topic depends on it?
All Web Pentesting modules.

## 13. Key Takeaways
- Use `ffuf` with SecLists raft-medium wordlists and extensions (`.php`, `.txt`).
- Always check `robots.txt`, HTML comments, and JS files first.

## 14. Knowledge Check
1. How do you filter out false-positive default response sizes in `ffuf` during vhost fuzzing?
2. Why is checking file extensions (`.bak`, `.old`) essential during content discovery?

## Sources
- ffuf Project (github.com/ffuf/ffuf).
- SecLists Wordlists (github.com/danielmiessler/SecLists).
