# Nmap Command Cheatsheet

## Scan Types
| Command | Description |
| :--- | :--- |
| `nmap -sS -Pn <target>` | Fast SYN stealth scan (Default root) |
| `nmap -sT -Pn <target>` | TCP Connect scan (Mandatory through proxychains) |
| `nmap -sU -Pn <target>` | UDP scan |
| `nmap -p- --min-rate 1000 <target>` | Full 65,535 TCP port scan |
| `nmap -sV -sC -p <ports> <target>` | Service version detection & default scripts |

## Performance & Output
```bash
# Optimal initial scan
nmap -p- --min-rate 1000 -Pn -oA nmap_allports 192.168.50.70

# Targeted script scan on discovered open ports
nmap -sC -sV -p 22,80,445 -oA nmap_detailed 192.168.50.70
```
