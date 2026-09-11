# Domain Name System (DNS)

> **Difficulty:** Beginner  
> **Prerequisites:** [03 - Common TCP & UDP Ports](03-tcp-udp-ports.md)  
> **Estimated Study Time:** 2 hours  
> **OSCP Relevance:** High (Critical for host discovery, virtual host routing, and Active Directory domain mapping)

---

## Learning Objectives
- [ ] Understand hierarchical DNS resolution, root servers, and record types (A, AAAA, PTR, CNAME, MX, TXT, SRV).
- [ ] Execute forward and reverse DNS lookups, subdomain enumeration, and zone transfers (`AXFR`).
- [ ] Analyze the security implications of DNS in Active Directory environments (SRV records, DC locator).

---

## 1. What Is It?
The Domain Name System (DNS) is a distributed naming system that translates human-readable domain names (e.g., `corp.local`) into numerical IP addresses (e.g., `192.168.1.10`) over port 53 (UDP for standard queries, TCP for responses exceeding 512 bytes and zone transfers).

## 2. Why Does It Matter?
In web penetration testing, applications often rely on Virtual Hosting (vhosts). If you access an application via raw IP (`http://10.10.10.50`), the server returns a default page; accessing it via its DNS hostname (`http://intranet.corp.local`) routes to the internal application. In Active Directory, DNS is essential for locating Domain Controllers and global catalog servers.

## 3. How Does It Work?
### DNS Query Resolution Flow
```text
Client ──> Local Resolver ──> Root Server (.) ──> TLD Server (.com) ──> Authoritative Server (example.com)
```
### Essential DNS Record Types
- **A**: Maps hostname to IPv4 address.
- **AAAA**: Maps hostname to IPv6 address.
- **PTR**: Reverse lookup (IP to hostname).
- **CNAME**: Canonical name alias.
- **MX**: Mail exchange server.
- **TXT**: Text records (SPF, domain verification, notes).
- **SRV**: Service locator records (used in Active Directory for Kerberos and LDAP).

## 4. Technical Deep Dive
### DNS Zone Transfer (`AXFR`)
A Zone Transfer (`AXFR`) is a mechanism used by secondary DNS servers to synchronize zone files from a primary DNS server over TCP port 53. If misconfigured, anyone can request the entire zone file, leaking every host, IP, and internal server name in the enterprise:
```bash
# Querying a zone transfer using dig
dig axfr @<dns_server_ip> <domain_name>
```

### Active Directory SRV Records
In AD domains, computers query DNS to find domain services:
- `_ldap._tcp.dc._msdcs.<domain>`: Locates the Domain Controller running LDAP.
- `_kerberos._tcp.dc._msdcs.<domain>`: Locates the Domain Controller running Kerberos.

## 5. Enumeration Perspective
Always check if DNS (port 53) is open. If found:
1. Add the domain name and IP to `/etc/hosts`.
2. Attempt a zone transfer on all discovered domain names.
3. Perform reverse DNS lookups across the subnet:
   ```bash
   dnsrecon -r 10.10.10.0/24 -n <dns_server_ip>
   ```

## 6. Attack Perspective
- **Subdomain & Virtual Host Enumeration**: Discovering internal portals (`dev.corp.local`, `admin.corp.local`).
- **Zone Transfers**: Complete disclosure of internal network topography.
- **DNS Exfiltration**: Tunneling data out through DNS queries (`TXT` or subdomains) when egress firewalls block all other protocols.

## 7. Defensive Perspective
Restrict zone transfers strictly to authorized secondary DNS servers (`allow-transfer { trusted_servers; };` in BIND). Implement DNS logging and query monitoring.

## 8. Real-World Example
In a penetration test, attempting a zone transfer against an exposed authoritative DNS server leaked names for `vpn.corp.com`, `mail.corp.com`, and `staging-db.corp.com`. The staging server had default credentials, leading to immediate internal network access.

## 9. Practical Lab Exercise
- **Objective**: Perform a zone transfer and subdomain enumeration using `dig`.
- **Procedure**:
  1. Query domain name servers:
     ```bash
     dig ns megacorpone.com @10.10.10.50
     ```
  2. Attempt a zone transfer:
     ```bash
     dig axfr @10.10.10.50 megacorpone.com
     ```
  3. If failed, brute-force subdomains using a wordlist:
     ```bash
     gobuster dns -d megacorpone.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -r 10.10.10.50
     ```

## 10. Common Mistakes
- Forgetting to add hostnames to `/etc/hosts`, causing web browsers or `curl` to fail to resolve virtual hosts.
- Neglecting TCP port 53 (assuming DNS is exclusively UDP).

## 11. Related Concepts
- [Common TCP & UDP Ports](03-tcp-udp-ports.md)
- [HTTP & HTTPS Protocols](05-http-https.md)
- [Active Directory Architecture & Fundamentals](../09-active-directory/01-ad-fundamentals.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
To discover hidden virtual hosts and map domain infrastructure.
### Where does it appear during enumeration?
Whenever port 53 is open or HTTP redirects to a domain name.
### How could it become part of an attack path?
A zone transfer leaks internal server names; virtual host routing reveals unauthenticated admin panels.
### Which later OSCP topic depends on it?
Active Directory domain discovery and web virtual host routing.

## 13. Key Takeaways
- Always test for zone transfers (`dig axfr`).
- Always update `/etc/hosts` when domain names are identified.

## 14. Knowledge Check
1. What command attempts a DNS zone transfer using `dig`?
2. What record type does Active Directory use to locate Domain Controllers?

## Sources
- RFC 1035: Domain Names - Implementation and Specification.
- RFC 2782: A DNS RR for specifying the location of services (DNS SRV).
