# Windows Command Cheatsheet

## System Discovery
```cmd
whoami /all
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
net user; net localgroup administrators
ipconfig /all; route print; netstat -ano
```

## Services & Privilege Escalation
```cmd
sc query windefend
wmic service get name,displayname,pathname,startmode | findstr /i /v "c:\windows"
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
cmdkey /list
```
