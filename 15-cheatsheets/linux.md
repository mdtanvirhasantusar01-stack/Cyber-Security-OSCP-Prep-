# Linux Command Cheatsheet

## System Discovery
```bash
id; whoami; uname -a
cat /etc/os-release
cat /etc/passwd | grep -v "nologin"
ip a; ip route; netstat -tulpn
```

## Privilege Escalation Checks
```bash
sudo -l
find / -perm -u=s -type f 2>/dev/null
getcap -r / 2>/dev/null
crontab -l; ls -la /etc/cron*
cat /etc/exports
```
