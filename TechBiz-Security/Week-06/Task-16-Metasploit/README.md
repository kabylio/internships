# Week 6 — Task 16: Metasploit Exploitation

## Overview

This task documents a practical exploitation exercise conducted in an isolated cybersecurity lab using the Metasploit Framework and Metasploitable 2.

The objective was to identify a vulnerable FTP service, investigate the associated vulnerability, execute the corresponding Metasploit module, and verify the resulting access.

## Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Attacker IP | `192.168.1.128` |
| Target | Metasploitable 2 |
| Target IP | `192.168.1.129` |
| Vulnerable service | vsftpd 2.3.4 |
| Port | TCP/21 |
| Vulnerability | CVE-2011-2523 |
| Metasploit module | `exploit/unix/ftp/vsftpd_234_backdoor` |

## Objectives

- Perform network reconnaissance and service enumeration.
- Identify the vulnerable FTP service.
- Research CVE-2011-2523.
- Explore the Metasploit Framework and relevant module.
- Verify the vulnerability and perform exploitation.
- Establish a Meterpreter session.
- Verify access using Linux system commands.
- Complete the associated TryHackMe Metasploit learning room.

## Methodology and Evidence

### 1. Target Identification and Connectivity

The lab target was identified as `192.168.1.129`. Connectivity from Kali Linux was verified.

![Target IP](screenshots/01-Metasploitable-IP.png)

![Kali Connectivity](screenshots/02-Kali-Connectivity.png)

### 2. Service Enumeration

Nmap was used to identify the FTP service running on TCP port 21.

![FTP Detection](screenshots/03-FTP-Service-Detection.png)

Additional service and operating-system reconnaissance:

![Nmap OS Detection](screenshots/08-linux%20nmap%20-O.png)

### 3. Metasploit Module Research

The Metasploit console was launched and the relevant module was identified and examined.

![Metasploit Console](screenshots/04-Metasploit-Console.png)

![Module Search](screenshots/05-Metasploit-Search.png)

![Exploit Information](screenshots/06-Exploit-Information.png)

![Available Payloads](screenshots/07-showpayloads.png)

### 4. Vulnerability Analysis

The target was identified as running vsftpd 2.3.4, associated with **CVE-2011-2523**, a backdoor-related command execution vulnerability.

The module's vulnerability check indicated that the target appeared vulnerable based on its FTP banner. A banner-based check alone is not definitive proof of exploitability.

![Target System Information](screenshots/09-Target-System-Information.png)

![Vulnerability Information](screenshots/10-Target-Vulnerability-Information.png)

![Metasploit Vulnerability Check](screenshots/12-Metasploit-Vulnerability-Check.png)

### 5. Exploitation and Access Verification

The Metasploit module successfully spawned the backdoor and established a Meterpreter session with the target.

Post-exploitation verification was performed through a system shell.

![Backdoor Information Gathering](screenshots/13-Backdoor-information-gathering.png)

Further evidence of successful exploitation and shell access is documented in the accompanying practical report when available.

### 6. TryHackMe Learning

The associated Metasploit learning room was completed as part of the task.

![TryHackMe Completion](screenshots/11-THM-Metasploit-Completion.png)

## Security Impact

A vulnerable service of this nature can allow unauthorized command execution and compromise of the affected host. Successful exploitation may expose sensitive information and enable further activity within the compromised environment.

## Recommendations

- Remove vulnerable versions of vsftpd.
- Install trusted, patched software from verified repositories.
- Verify software integrity and package provenance.
- Restrict FTP access to trusted systems where necessary.
- Monitor suspicious network activity.
- Apply network segmentation and least-privilege principles.

## Detailed Technical Report

The complete exploitation walkthrough, including the lab methodology, vulnerability analysis, exploitation procedure, post-exploitation verification, screenshots, and remediation recommendations, is available below.

[Download the Metasploit Exploitation Report (PDF)](reports/Metasploit_Exploitation_Report.pdf)

## Disclaimer

All practical activities were conducted in an isolated, intentionally vulnerable lab environment for educational purposes. No unauthorized systems were targeted.

