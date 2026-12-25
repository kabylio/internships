# Week 5 - Task 13: SQL Injection - Hands-on with DVWA

![TechBiz Security](https://img.shields.io/badge/Internship-TechBiz%20Security-blue)
![Focus](https://img.shields.io/badge/Focus-SQL%20Injection-red)
![Environment](https://img.shields.io/badge/Environment-DVWA-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview

This task focused on understanding and testing SQL Injection vulnerabilities using Damn Vulnerable Web Application (DVWA) in a controlled local laboratory environment.

The exercises explored how improperly constructed SQL queries can allow user-controlled input to influence database operations.

The practical work covered basic SQL Injection, Blind SQL Injection concepts, UNION-based injection, database enumeration, and controlled extraction of database information.

## Objectives

- Understand the principles behind SQL Injection.
- Identify vulnerable SQL query behavior.
- Test basic SQL Injection payloads.
- Explore UNION-based SQL Injection.
- Determine database query structure.
- Enumerate database information and relevant columns.
- Demonstrate controlled extraction of usernames and password hashes.
- Understand security impact and remediation.

## Lab Environment

| Component | Configuration |
|---|---|
| Application | Damn Vulnerable Web Application (DVWA) |
| Platform | Local laboratory |
| Operating system | Kali Linux |
| Web server | Apache |
| Database | MariaDB / MySQL |
| Security level | Low |
| Module | SQL Injection |

## Tools and Resources

- DVWA
- Kali Linux
- Apache
- MariaDB / MySQL
- Web browser
- TryHackMe - SQL Injection
- TryHackMe - SQL Injection Lab

## Practical Methodology

### 1. DVWA Configuration

Started the local web server and database services, accessed DVWA, and configured the application security level to Low.

The SQL Injection module was then opened for testing.

### 2. Basic SQL Injection

Tested the following input:

```sql
1' OR '1'='1
```

This payload demonstrates how a manipulated SQL condition can alter the behavior of an application's database query.

### 3. SQL Query Structure

Investigated query structure and the number of columns using ORDER BY testing.

The objective was to understand how UNION-based injection can be used when the number and structure of selected columns are known.

### 4. UNION-Based SQL Injection

Explored UNION SELECT techniques to investigate how data from database queries can be combined and displayed through a vulnerable application.

### 5. Database Enumeration

Investigated database metadata to identify the active database, its structure, and relevant table and column names.

### 6. Controlled Data Extraction

Demonstrated retrieval of usernames and password hashes from the users table within the intentionally vulnerable local application.

All testing was restricted to the authorized DVWA laboratory.

## Practical Evidence

### SQL Injection

![SQL Injection Practical Evidence](<screenshots/01-sql-injection.png.png>)

### Blind SQL Injection

![Blind SQL Injection Practical Evidence](<screenshots/02-blind-sql-injection.png>)

### Additional Lab Evidence - 1

![Lab Evidence 1](<screenshots/cap1.png>)

### Additional Lab Evidence - 2

![Lab Evidence 2](<screenshots/cap2.png>)

## Security Impact

Successful SQL Injection can potentially allow an attacker to:

- Access unauthorized database records.
- Retrieve sensitive information.
- Expose usernames and password hashes.
- Bypass application-level restrictions.
- Modify or delete database information when database privileges permit.
- Compromise the confidentiality and integrity of application data.

## Remediation and Defensive Measures

### 1. Prepared Statements

Use parameterized queries instead of dynamically concatenating user input into SQL statements.

### 2. Input Validation

Validate input according to expected types, formats, and application requirements.

### 3. Least Privilege

Restrict database accounts to only the permissions required by the application.

### 4. Error Handling

Avoid exposing detailed database errors to application users.

### 5. Secure Development

Perform code reviews, security assessments, and regular testing of database interactions.

## Key Takeaways

This exercise demonstrated how insecure SQL query construction can expose sensitive database information.

It strengthened practical understanding of SQL Injection techniques and highlighted the importance of parameterized queries, secure database permissions, and defensive application development.

## Deliverables

- **Technical Report:** [SQL Injection Report](SQL_Injection_Report_New.pdf)
- **Practical evidence:** Four screenshots included above.
- **Environment:** Local DVWA laboratory.

---

**Internship:** TechBiz Security  
**Week:** 05  
**Task:** 13  
**Domain:** Web Application Penetration Testing  
**Application:** Damn Vulnerable Web Application (DVWA)

