# Linux System Security Hardening Guide

## Executive Summary
Comprehensive security audit and hardening of Ubuntu system. Three critical issues identified and fixed.

**Audit Date:** June 20, 2026
**System:** Ubuntu 26.04 - ashwinp-VirtualBox
**Total Processes:** 202
**Issues Found:** 3 (1 Critical, 1 High, 1 Medium)

---

## Critical Issue #1: World-Writable File

**Before:** `-rwxrwxrwx` (777) /home/ashwinp/CyberLab/neofetch/testfile.txt

**Fix:**
```bash
chmod 600 /home/ashwinp/CyberLab/neofetch/testfile.txt
```

**After:** `-rw-------` (600) - Owner only

**Status:**  FIXED

---

## Critical Issue #2: Unused Test User Accounts

**Before:** testuser1, testuser2, testuser3 present on system

**Fix:**
```bash
sudo userdel -r testuser1
sudo userdel -r testuser2
sudo userdel -r testuser3
```

**After:** All test accounts removed

**Status:**  FIXED

---

## High Issue: Network Services

**Finding:** Port 53 (DNS) and Port 631 (CUPS) listening on 127.0.0.1

**Assessment:** Both services confined to localhost only, not accessible from network

**Status:**  ACCEPTABLE - No action needed

---

## Recommendations

1. Enable firewall: `sudo ufw enable`
2. Keep system updated: `sudo apt update && sudo apt upgrade`
3. Monitor logs regularly
4. Remove unused accounts immediately
5. Regular security audits

---

## Verification
All hardening steps verified with before/after screenshots.

