# Week 3 — Task 9: Enumeration

## Overview

This task focused on service enumeration against Metasploitable 2 in an authorized local virtual laboratory.

| Item | Details |
|---|---|
| Training provider | TechBiz Security |
| Week | 03 |
| Task | 09 — Enumeration |
| Target | Metasploitable 2 |
| Target IP | `192.168.1.129` |
| Attacker system | Kali Linux |
| Scope | Authorized local virtual lab |

## 1. Service Discovery

The service enumeration identified the following exposed services:

| Port | Service | Identified version |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 139/tcp | SMB | Samba 3.X–4.X |
| 445/tcp | SMB | Samba 3.X–4.X |

Additional SMB enumeration identified Samba version `3.0.20-Debian`.

## 2. SMB Enumeration

The SMB enumeration identified:

- **Hostname:** METASPLOITABLE
- **Workgroup:** WORKGROUP
- **Samba version:** 3.0.20-Debian
- **Anonymous sessions:** Allowed

### Discovered shares

| Share | Anonymous access result |
|---|---|
| `tmp` | Mapping and directory listing allowed |
| `print$` | Access denied |
| `opt` | Access denied |
| `IPC$` | Discovered |
| `ADMIN$` | Access denied |

## 3. User Enumeration

`enum4linux` identified 34 user accounts.

Examples included:

- `root`
- `msfadmin`
- `user`
- `postgres`
- `mysql`
- `www-data`
- `ftp`
- `tomcat55`
- `sshd`
- `backup`

Exposing account names can provide useful information to an attacker and increase the risk of targeted password attacks.

## 4. Password Policy Observations

The enumeration results reported:

- Password complexity: Disabled
- Minimum password length: Conflicting or incomplete information
- Lockout threshold: None reported

The incomplete minimum-length information should not be treated as a confirmed policy value.

## 5. Security Findings

The assessment identified the following security observations:

1. Anonymous SMB session establishment was permitted.
2. User account enumeration was possible.
3. Anonymous users could access and list the `tmp` share.
4. The environment used an outdated Samba version.
5. The reported password policy lacked complexity enforcement.

## 6. Recommended Mitigations

- Disable anonymous SMB access unless explicitly required.
- Restrict share permissions according to least privilege.
- Prevent unauthorized access to temporary shares.
- Enforce strong password policies and account lockout controls.
- Upgrade unsupported and outdated services.
- Monitor SMB authentication and enumeration activity.

## 7. Evidence and Screenshots

The following screenshots document the enumeration activities.

### Evidence 1

![Enumeration evidence 1](screenshots/cap1.png)

### Evidence 2

![Enumeration evidence 2](screenshots/cap2.png)

### Evidence 3

![Enumeration evidence 3](screenshots/cap3.png)

### Evidence 4

![Enumeration evidence 4](screenshots/cap4.png)

### Evidence 5

![Enumeration evidence 5](screenshots/cap5.png)

### Evidence 6

![Enumeration evidence 6](screenshots/cap6.png)

### Evidence 7

![Enumeration evidence 7](screenshots/cap7.png)

### Evidence 8

![Enumeration evidence 8](screenshots/cap8.png)

### Evidence 9

![Enumeration evidence 9](screenshots/cap9.png)

## 8. Raw Evidence

The original command outputs are preserved in the `Evidence/` directory:

- `enum4linux-results.txt`
- `service-scan.txt`
- `smbclient-results.txt`

The consolidated findings are available in [`findings.txt`](findings.txt).

## 9. Conclusion

This exercise demonstrated how service enumeration can reveal server versions, user accounts, shared resources, and security policy information.

The results highlighted the importance of restricting anonymous SMB access, applying least-privilege permissions, enforcing strong authentication policies, and maintaining supported service versions.

All activities were conducted within an authorized Metasploitable 2 virtual laboratory.

---

**Training:** TechBiz Security — Ethical Hacking Internship  
**Task:** Week 3, Task 9 — Enumeration
