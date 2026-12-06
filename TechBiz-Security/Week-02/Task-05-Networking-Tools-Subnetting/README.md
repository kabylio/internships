# Week 2 · Task 5 — Networking Tools & Subnetting Basics

## Overview

This task focused on practical networking tools, DNS investigation, network connections, and IPv4 subnetting as part of the TechBiz Security Ethical Hacking Internship.

## 1. Network Diagnostic Tools

Practiced the following commands:

| Tool | Purpose |
|---|---|
| `ping` | Test connectivity and measure response time |
| `traceroute` | Examine the network path to a destination |
| `nslookup` | Query DNS records and resolve domain names |
| `dig` | Perform detailed DNS queries |
| `netstat` | Inspect active connections and listening ports |

## 2. Practical Exercises

- Tested connectivity to a website using `ping`.
- Examined the route to a destination using `traceroute`.
- Retrieved domain IP information using `nslookup` and `dig`.
- Inspected active network connections using `netstat`.
- Reviewed command outputs and documented observations.

## 3. Subnetting Fundamentals

Studied the difference between network bits and host bits, along with CIDR notation.

### Example: /24 Network

For an IPv4 `/24` network:

- Subnet mask: `255.255.255.0`
- Network bits: 24
- Host bits: 8
- Total addresses: 256
- Usable host addresses: 254

Calculation:

`2^8 - 2 = 254 usable hosts`

The two excluded addresses represent the network address and broadcast address.

## 4. TryHackMe Rooms

Completed the two required rooms:

- [DNS in Detail](https://tryhackme.com/room/dnsindetail)
- [HTTP in Detail](https://tryhackme.com/room/httpindetail)

## 5. Practical Evidence

Screenshots documenting the exercises:

![Screenshot 1](screenshots/cap1.png)

![Screenshot 2](screenshots/cap2.png)

![Screenshot 3](screenshots/cap3.png)

![Screenshot 4](screenshots/cap4.png)

![Screenshot 5](screenshots/cap5.png)

![Screenshot 6](screenshots/cap6.png)

## 6. Technical Report

[View the Networking Tools & Subnetting Report](reports/TechBiz_Week2_Task5_Networking_Subnetting_Report.pdf)

## Conclusion

This task strengthened practical understanding of network diagnostics, DNS resolution, connection inspection, and IPv4 subnetting. These techniques are important foundations for reconnaissance and network penetration testing.

**Program:** TechBiz Security Ethical Hacking Internship  
**Week:** 2  
**Task:** 5 — Networking Tools & Subnetting Basics
