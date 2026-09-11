# Web Application Cheatsheet

## Directory Busting (Feroxbuster / Gobuster)
```bash
feroxbuster -u http://192.168.50.70 -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -x php,html,txt -t 50
gobuster dir -u http://192.168.50.70 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,txt
```

## Reverse Shell One-Liners
```bash
# Bash Reverse Shell Pattern
[BASH-REVERSE-SHELL PAYLOAD OMITTED: /dev/tcp/[ATTACKER_IP]/[ATTACKER_PORT]]

# Python3 Reverse Shell Pattern
[PYTHON-REVERSE-SHELL PAYLOAD OMITTED: socket/subprocess to [ATTACKER_IP]:[ATTACKER_PORT]]

# PHP Reverse Shell Pattern
[PHP-REVERSE-SHELL PAYLOAD OMITTED: fsockopen to [ATTACKER_IP]:[ATTACKER_PORT]]
```
