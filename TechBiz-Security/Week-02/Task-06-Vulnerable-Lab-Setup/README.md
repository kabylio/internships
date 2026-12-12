# Week 2 – Task 6: Vulnerable Lab Setup

**Internship:** TechBiz Security – Ethical Hacking Internship  
**Task:** Vulnerable Lab Setup – Metasploitable 2 / DVWA

## 1. Objective

The objective of this task was to establish an isolated penetration testing environment using Kali Linux and an intentionally vulnerable target.

The lab provides a controlled environment for learning network reconnaissance, vulnerability assessment, and practical penetration testing.

## 2. Lab Environment

| Component | Purpose |
|---|---|
| Kali Linux | Attacker / testing machine |
| Metasploitable 2 / DVWA | Vulnerable target |
| VirtualBox | Virtualization platform |
| Host-Only / NAT Network | Isolated lab connectivity |
| ICMP (ping) | Connectivity verification |

## 3. Implementation

The practical work involved:

1. Importing and preparing the vulnerable target.
2. Configuring the Kali Linux and target network interfaces.
3. Connecting both machines to the same virtual network.
4. Identifying the target IP address.
5. Testing communication between the two machines using ICMP.

## 4. Evidence

### 4.1 VirtualBox Lab Configuration

![VirtualBox Lab](Screenshots/01-VirtualBox-Lab.png)

### 4.2 Network Configuration

![Network Configuration](Screenshots/02-Network-Configuration.png)

### 4.3 Connectivity Verification

![Successful Ping](Screenshots/03-Successful-Ping.png)

The successful ping test confirms network-level connectivity between the testing machine and the target.

## 5. Technical Outcome

The vulnerable lab environment was configured and connectivity was verified.

This environment establishes the foundation for subsequent practical exercises involving:

- Network scanning and host discovery.
- Service enumeration.
- Vulnerability identification.
- Web application security testing.

## 6. Security Considerations

- Keep intentionally vulnerable machines isolated from public networks.
- Perform testing exclusively against authorized lab targets.
- Avoid exposing vulnerable services to the internet.
- Use the environment strictly for educational purposes.

## 7. Report

The detailed task report is available here:

[Download / View Vulnerable Lab Setup Report](Report/Vulnerable_Lab_Setup_Report.pdf)

---

**TechBiz Security Internship | Week 2 – Task 6**
