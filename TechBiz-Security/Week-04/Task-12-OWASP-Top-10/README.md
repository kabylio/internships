# Week 4 - Task 12: OWASP Top 10 - Web Vulnerabilities Overview

![TechBiz Security](https://img.shields.io/badge/Internship-TechBiz%20Security-blue)
![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview

This task focused on understanding common web application security vulnerabilities through practical exercises and the OWASP Top 10 framework.

The objective was to explore how weaknesses in web applications can affect confidentiality, integrity, and availability, and to understand the techniques used to identify and mitigate these vulnerabilities.

## Objectives

- Understand the OWASP Top 10 vulnerability categories.
- Explore SQL Injection and Blind SQL Injection.
- Understand reflected and stored Cross-Site Scripting (XSS).
- Investigate Command Injection.
- Identify the potential impact of web application vulnerabilities.
- Understand appropriate mitigation techniques.

## Lab Environment and Tools

| Component | Description |
|---|---|
| Platform | TryHackMe and practical web security exercises |
| Security reference | OWASP Top 10 (2021) |
| Focus | Web Application Security |
| Topics | SQLi, Blind SQLi, XSS, Command Injection |

## Practical Exercises

### 1. SQL Injection

Explored how improperly handled user input can interfere with SQL queries and potentially expose database information.

![SQL Injection](<screenshots/01-sql-injection.png.png>)

### 2. Blind SQL Injection

Studied Blind SQL Injection, where database behavior can reveal information even when query results are not directly displayed.

![Blind SQL Injection](<screenshots/02-blind-sql-injection.png>)

### 3. Reflected Cross-Site Scripting (XSS)

Investigated reflected XSS and how untrusted input returned in a web response can create opportunities for client-side script execution.

![Reflected XSS](<screenshots/03-reflected-xss.png>)

### 4. Stored Cross-Site Scripting (XSS)

Explored stored XSS, where malicious input may persist within an application and affect users who subsequently access the affected content.

![Stored XSS](<screenshots/04-stored-xss.png>)

### 5. Command Injection

Studied how unsafe handling of operating-system commands can expose the underlying server to unauthorized command execution.

![Command Injection](<screenshots/05-command-injection.png>)

## TryHackMe Learning Evidence

The following screenshots document the associated learning activities.

### Room 1

![TryHackMe Room 1](<screenshots/room1.png>)

### Room 2

![TryHackMe Room 2](<screenshots/room2.png>)

### Room 3

![TryHackMe Room 3](<screenshots/room 3.png>)

## OWASP Top 10 (2021) - Security Reference

The ten categories covered by the framework are:

1. A01 - Broken Access Control
2. A02 - Cryptographic Failures
3. A03 - Injection
4. A04 - Insecure Design
5. A05 - Security Misconfiguration
6. A06 - Vulnerable and Outdated Components
7. A07 - Identification and Authentication Failures
8. A08 - Software and Data Integrity Failures
9. A09 - Security Logging and Monitoring Failures
10. A10 - Server-Side Request Forgery (SSRF)

## Security Recommendations

- Use parameterized queries to prevent SQL Injection.
- Encode and sanitize untrusted output to mitigate XSS.
- Avoid unsafe operating-system command construction.
- Apply strict server-side input validation.
- Enforce authorization checks on every sensitive operation.
- Maintain secure application configurations.
- Keep frameworks, libraries, and dependencies updated.
- Implement appropriate security logging and monitoring.
- Conduct regular vulnerability assessments and security testing.

## Key Takeaways

This task provided practical exposure to several important web application vulnerability classes.

It reinforced the importance of secure input handling, output encoding, access control, secure application design, and continuous security testing.

## Deliverables

- **Technical Report:** [TechBiz Week 4 Task 12 - OWASP Top 10 Report](TechBiz_Week4_Task12_OWASP_Top10_Report.pdf)
- **Practical screenshots:** Included throughout this README.
- **Learning evidence:** TryHackMe room screenshots included above.

---

**Internship:** TechBiz Security  
**Week:** 04  
**Task:** 12  
**Domain:** Web Application Security  
**Framework:** OWASP Top 10 (2021)

