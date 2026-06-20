# Initial Security Audit - Ubuntu System

## System Information
- Hostname: ashwinp-VirtualBox
- OS: Ubuntu 26.04 LST
- Kernel: 6.8.0-31-generic #31-Ubuntu SMP
- Audit Date: June 20, 2026

## 1. File Permissions Audit

### World-Writable Files (CRITICAL)
Files accessible/modifiable by anyone:
```bash
find / -type f -perm -002 2>/dev/null | grep -v proc | grep -v sys
```

### SUID Binaries (HIGH RISK)
Programs running as root:
```bash
find / -perm -4000 2>/dev/null | head -20
```

### Home Directory Permissions
```bash
ls -ld /home/*
```

## 2. User Management Audit

### All Users
```bash
cat /etc/passwd
```

### Users with UID 0 (root equivalent)
```bash
awk -F: '$3 == 0 {print}' /etc/passwd
```

### Failed Login Attempts
```bash
sudo grep "Failed password" /var/log/syslog | wc -l
```

## 3. Running Services Audit

### Listening Ports
```bash
ss -tulpn | grep LISTEN
```

### Running Processes
```bash
ps aux | wc -l
```

## 4. Network Security

### Network Interfaces
```bash
ip addr
```

### Active Connections
```bash
ss -tan
```

## 5. File System Security

### Large Files (potential logs/data)
```bash
find / -type f -size +100M 2>/dev/null
```

### Recently Modified Files
```bash
find / -type f -mtime -7 2>/dev/null | head -20
```

## Findings Summary

1. **Test User Accounts Found** - testuser1, testuser2, testuser3
2. **202 Total Processes Running** - normal for desktop Ubuntu
3. **Listening Services** - SSH, CUPS on localhost
4. **World-Writable Files** - Found 1 world-writable file: /home/ashwin/CyberLab/neofetch/testfile.txt (from exercises, set to 777 intentionally for testing)
5. **Home Directories** - Standard permissions

## Risk Assessment

| Finding | Risk Level | Reason |
|---------|-----------|--------|
| Test user accounts | MEDIUM | Leftover from exercises, should be cleaned up |
| 202 processes | LOW | Normal for desktop system |
| Listening services | LOW | All on localhost, not exposed to network |
| World-writable testfile.txt | MEDIUM | Demonstrates permission vulnerability, should be removed or restricted |

