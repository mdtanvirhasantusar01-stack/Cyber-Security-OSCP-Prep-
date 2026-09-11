# Linux Users, Groups & Authentication

> **Difficulty:** Beginner  
> **Prerequisites:** [02 - Linux Filesystem & Permissions](02-files-permissions.md)  
> **Estimated Study Time:** 2.5 hours  
> **OSCP Relevance:** Critical (Understanding user identities, sudo policies, and group privileges is central to privilege escalation)

---

## Learning Objectives
- [ ] Understand user and group structures in `/etc/passwd`, `/etc/shadow`, and `/etc/group`.
- [ ] Analyze `sudo` policies, `sudo -l` output, and `sudoers` file syntax.
- [ ] Identify dangerous group memberships (e.g., `docker`, `lxd`, `disk`, `adm`, `video`).
- [ ] Audit SSH authentication keys and configuration files.

---

## 1. What Is It?
Linux user management governs identities, credentials, and access control. Every user has a unique User ID (UID); root is always UID 0. Users belong to a primary group and optional supplementary groups. Authentication is handled by Pluggable Authentication Modules (PAM), comparing entered secrets against password hashes stored in `/etc/shadow`.

## 2. Why Does It Matter?
When you obtain a low-privilege shell, checking user identity (`whoami`, `id`) and privileges (`sudo -l`) is the very first step. A single misconfigured `sudo` rule or membership in a privileged group (such as `lxd` or `docker`) allows immediate escalation to root.

## 3. How Does It Work?
### Core Identity Files
- `/etc/passwd`: Publicly readable file containing user accounts:
  ```text
  root:x:0:0:root:/root:/bin/bash
  john:x:1001:1001:John Doe:/home/john:/bin/bash
  ```
  *(The `x` indicates password hash is stored in `/etc/shadow`).*
- `/etc/shadow`: Restricted file (root only) containing salted password hashes:
  ```text
  john:$6$salt$encryptedhash...:19000:0:99999:7:::
  ```
  `$6$` indicates SHA-512; `$1$` indicates MD5; `$y$` indicates Yescrypt.
- `/etc/group`: Defines group memberships:
  ```text
  docker:x:999:john
  ```

## 4. Technical Deep Dive
### `sudo` Privileges (`sudo -l`)
Always run `sudo -l` immediately upon obtaining a shell:
```bash
sudo -l
```
Example vulnerable configurations:
1. **NOPASSWD on a binary**:
   ```text
   (ALL : ALL) NOPASSWD: /usr/bin/vim
   ```
   *Exploitation*: `sudo vim -c ':!/bin/sh'`
2. **`env_keep += LD_PRELOAD`**:
   If `env_keep` preserves `LD_PRELOAD`, any binary run via `sudo` can load a custom shared library that spawns a root shell during initialization.

### Dangerous Group Memberships
Checking `id` reveals group memberships that grant unintended root access:
- **`docker`**: Members can launch a container that mounts the host root directory:
  ```bash
  docker run -v /:/mnt --rm -it alpine chroot /mnt
  ```
- **`lxd` / `lxc`**: Members can import a privileged container image and mount the host disk.
- **`disk`**: Members have raw read/write access to `/dev/sda`, allowing them to read `/etc/shadow` directly from raw disk blocks.
- **`adm`**: Members can read log files in `/var/log`, which often contain passwords leaked in application errors.

## 5. Enumeration Perspective
```bash
id                  # Current UID, GID, and groups
whoami
sudo -l             # Check sudo privileges
cat /etc/passwd | grep -E "sh$" # List all users with login shells
```

## 6. Attack Perspective
- **Sudo Rule Abuse**: Reference GTFOBins for any binary listed in `sudo -l`.
- **SSH Key Harvesting**: Check `/home/<user>/.ssh/` for `id_rsa`, `id_ed25519`, and `authorized_keys`. Download private keys to log in via SSH with a full, stable TTY.

## 7. Defensive Perspective
Enforce strict `sudo` rules specifying exact arguments. Avoid wildcards (`*`) in `sudoers`. Never grant `NOPASSWD` access to general-purpose editors (vim, nano) or scripting interpreters (python, bash). Remove developers from the `docker` and `lxd` groups on production hosts.

## 8. Real-World Example
A developer added `john` to the `docker` group so he wouldn't need to type `sudo` to test containers. A compromised web application executing as `john` ran a single `docker run -v /:/mnt` command, took over the host filesystem, and retrieved the root SSH key.

## 9. Practical Lab Exercise
- **Objective**: Identify sudo privileges and escalate to root.
- **Procedure**:
  1. On your Linux VM, check sudo permissions:
     ```bash
     sudo -l
     ```
  2. If `/usr/bin/less` is permitted with `NOPASSWD`:
     ```bash
     sudo less /etc/hosts
     ```
  3. Inside `less`, type `!/bin/bash` and hit Enter.
  4. Verify your identity with `whoami` (should return `root`).

## 10. Common Mistakes
- Forgetting to run `sudo -l` because you do not have the user's password (many configurations use `NOPASSWD`).
- Overlooking group memberships in `id` output.

## 11. Related Concepts
- [Linux Filesystem & Permissions](02-files-permissions.md)
- [Linux Privilege Escalation Techniques](06-linux-privesc.md)
- [Host Credential Discovery & Harvesting](../08-credentials/01-credential-discovery.md)

## 12. OSCP Relevance
### Why does an OSCP student need this?
`sudo -l` is the fastest, highest-probability privilege escalation check on Linux targets.
### Where does it appear during enumeration?
Immediately upon landing in a shell.
### How could it become part of an attack path?
A single allowed binary in `sudo -l` yields an instant root shell.
### Which later OSCP topic depends on it?
Linux privilege escalation playbooks.

## 13. Key Takeaways
- Always run `id` and `sudo -l` first.
- Check for dangerous groups (`docker`, `lxd`, `disk`).
- Consult GTFOBins for sudo binary breakouts.

## 14. Knowledge Check
1. Why is membership in the `docker` group equivalent to root access?
2. What does `(root) NOPASSWD: /usr/bin/find` in `sudo -l` allow an attacker to do?

## Sources
- Sudoers Manual (`man 5 sudoers`).
- GTFOBins (gtfobins.github.io).
