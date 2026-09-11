# Cybersecurity & OSCP+ Master Glossary

A comprehensive reference dictionary of essential terminology, protocol concepts, and offensive/defensive constructs across the OSCP+ syllabus.

---

## A
- **Access Control List (ACL)**: In Windows/Active Directory, a list of access control entries (ACEs) specifying permissions for security principals over an object.
- **Active Directory (AD)**: Microsoft directory service used to manage enterprise identity, network resources, authentication, and authorization policies.
- **AlwaysInstallElevated**: A Windows registry setting (`HKLM` and `HKCU`) that allows regular users to execute `.msi` Windows Installer packages with elevated `NT AUTHORITY\SYSTEM` privileges.
- **AS-REP Roasting**: An offensive technique targeting Active Directory user accounts that have the "Do not require Kerberos preauthentication" (`DONT_REQ_PREAUTH`) attribute enabled, allowing attackers to request encrypted authentication tickets without credentials and crack them offline.
- **Authentication**: The process of verifying the claimed identity of a user, process, or device (e.g., verifying a password, certificate, or ticket).
- **Authorization**: The process of determining whether an authenticated identity has permission to perform a specific action or access a particular resource.

## B
- **Bind Shell**: A payload that opens a network listener on the target machine, requiring the attacker to initiate an inbound connection to obtain command execution.
- **BloodHound**: A penetration testing tool that utilizes graph theory and a Neo4j database to reveal hidden, unintended relationship-based attack paths in Active Directory environments.
- **Brute-Force Attack**: An attack technique attempting many password guesses against a single target user account.

## C
- **Capabilities (Linux)**: Fine-grained privileges in the Linux kernel (e.g., `CAP_SETUID`, `CAP_DAC_OVERRIDE`) granted to executables, allowing specific root operations without conferring full root privileges.
- **Chisel**: A fast, cross-platform TCP/UDP tunnel transported over HTTP and secured via SSH, commonly used for network pivoting and port forwarding.
- **CIA Triad**: The three foundational pillars of information security: Confidentiality, Integrity, and Availability.
- **Command Injection**: A vulnerability occurring when untrusted user input is passed directly to a system shell without sanitization, resulting in arbitrary OS command execution.
- **Credential Stuffing**: Reusing compromised username and password pairs obtained from third-party breaches across other target services.
- **Cron**: A time-based job scheduling daemon in Unix-like systems executing scripts or commands automatically at specified intervals.

## D
- **DACL (Discretionary Access Control List)**: An Active Directory or Windows access list identifying which principals are granted or denied permissions to an object.
- **Domain Controller (DC)**: A Windows server that handles security authentication requests (Kerberos, LDAP) and manages access to domain resources.
- **Dynamic Link Library (DLL) Hijacking**: An attack where a program searches for a required DLL in an insecure directory search order, allowing an attacker to place a malicious DLL that executes with the application's privileges.

## E
- **Evil-WinRM**: The ultimate WinRM shell for pentesting Windows environments with valid credentials, supporting interactive command execution and in-memory scripts.
- **Exploitation**: The process of taking advantage of a known flaw, vulnerability, or misconfiguration to produce unexpected behavior or gain unauthorized access.

## F
- **File Inclusion (LFI/RFI)**: A web vulnerability where an application includes local or remote files based on unsanitized user input, often leading to source code disclosure or remote code execution.

## I
- **Impacket**: A collection of Python classes for working with network protocols (SMB, MSRPC, Kerberos, LDAP), fundamental for Windows and AD exploitation.
- **Integrity Level (Windows)**: A security classification assigned to processes and objects (Untrusted, Low, Medium, High, System) that dictates access boundaries under Mandatory Integrity Control (MIC).
- **Insecure Direct Object Reference (IDOR)**: A vulnerability where an application exposes references to internal objects (database IDs, filenames) without adequate authorization checks.

## K
- **Kerberos**: A ticket-based network authentication protocol designed to provide strong authentication for client/server applications using secret-key cryptography.
- **Kerberoasting**: An attack targeting service accounts associated with Service Principal Names (SPNs), extracting TGS service tickets from the Domain Controller and attempting offline password cracking.
- **Key Distribution Center (KDC)**: The trusted third-party service within Kerberos (hosted on the Domain Controller) that issues Ticket Granting Tickets (TGTs) and Service Tickets (TGSs).

## L
- **Lateral Movement**: Techniques an attacker uses to extend access from one compromised host to other systems within a network.
- **Ligolo-ng**: An advanced tunneling and pivoting tool that establishes a virtual TUN interface on the attacker host, enabling seamless layer 3 routing through target networks.
- **Local Privilege Escalation (LPE)**: The act of exploiting a flaw, misconfiguration, or credential exposure to transition from low-privilege access to administrative privileges (root or SYSTEM) on the local host.

## N
- **NetExec (nxc)**: The modern post-exploitation and network automation toolkit (successor to CrackMapExec) for assessing Windows and Active Directory environments.
- **Nmap**: The premier network exploration, port scanning, and service fingerprinting utility.

## P
- **Pass-the-Hash (PtH)**: An authentication technique where an attacker uses an NTLM password hash instead of the plaintext password to authenticate against remote services via SMB or RPC.
- **Pass-the-Ticket (PtT)**: An authentication attack where an attacker injects a stolen Kerberos ticket (TGT or TGS) into the current session to authenticate without needing the user's password.
- **Password Spraying**: An attack technique that tests a small number of commonly used passwords across a broad list of user accounts to evade account lockout thresholds.
- **Path Traversal**: A flaw allowing an attacker to navigate outside the intended application directory structure using dot-dot-slash (`../`) sequences.
- **Pivoting**: Routing network traffic through a compromised system to interact with internal, segmented subnets that were previously unreachable.
- **Privilege Escalation**: Moving from an initial, restricted access tier to a higher level of authorization or complete system takeover.

## R
- **Reverse Shell**: A payload that initiates an outbound network connection from the compromised target back to an attacker-controlled listener, providing interactive shell access.
- **Rubeus**: A comprehensive C# toolset for raw Kerberos interaction and abuse on Windows systems.

## S
- **Security Identifier (SID)**: A unique value used by Windows to identify a security principal (user, group, computer account).
- **Service Principal Name (SPN)**: A unique identifier for a service instance in Active Directory used by Kerberos to associate a service with a logon account.
- **SOCKS Proxy**: An internet protocol that exchanges network packets between a client and server via a proxy server, enabling proxychains to route multi-tool traffic through internal pivots.
- **SQL Injection (SQLi)**: An injection flaw occurring when untrusted data is concatenated into a database query, enabling unauthorized database access or command execution.
- **SUID (Set User ID)**: A special Linux permission bit that executes a binary with the privileges of the file owner rather than the user executing the file.

## T
- **Ticket Granting Service (TGS)**: A component of the Kerberos KDC that issues encrypted service tickets for specific SPNs.
- **Ticket Granting Ticket (TGT)**: An authentication ticket issued by the Kerberos AS proving the user's identity, used to request service tickets from the TGS.
- **Tokens (Windows)**: Kernel objects that identify the security context of a process or thread, including user identity, group memberships, and administrative privileges.

## U
- **User Account Control (UAC)**: A Windows security architecture feature that restricts administrative applications from running with full administrative tokens unless explicitly elevated.
- **Unquoted Service Path**: A vulnerability in Windows where a service binary path contains spaces and lacks quotation marks, causing the operating system to check intermediate executable names in parent directories.

## W
- **WinRM**: Windows Remote Management, a SOAP-based protocol allowing remote system administration over ports 5985 (HTTP) and 5986 (HTTPS).
