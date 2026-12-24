# Week 5 - Task 13: SQL Injection - Hands-on with DVWA

## Overview
This task focused on understanding and exploiting SQL Injection vulnerabilities in a controlled local laboratory environment using Damn Vulnerable Web Application (DVWA).

## Objectives
- Understand how SQL Injection works.
- Test basic SQL Injection payloads.
- Explore UNION-based SQL Injection.
- Identify database structure, tables, and columns.
- Demonstrate controlled extraction of database information.
- Understand SQL Injection impact and prevention.

## Lab Environment
- Application: Damn Vulnerable Web Application (DVWA)
- Platform: Local laboratory environment
- Security Level: Low
- Module: SQL Injection

## Tools and Resources
- DVWA
- Kali Linux
- MariaDB / MySQL
- Web browser
- TryHackMe - SQL Injection
- TryHackMe - SQL Injection Lab

## Practical Activities

### 1. DVWA Configuration
Configured DVWA security to Low and accessed the SQL Injection module.

### 2. Basic SQL Injection
Tested a basic authentication-condition payload:

`1' OR '1'='1`

Observed how improper input handling can affect database queries.

### 3. UNION-Based SQL Injection
Explored UNION-based injection to investigate query structure and determine the number of columns.

### 4. Database Enumeration
Investigated database information, table structure, and relevant column names.

### 5. Data Extraction
Demonstrated the retrieval of usernames and password hashes from the lab database.

All testing was performed against the intentionally vulnerable local DVWA application.

## Security Impact
SQL Injection may allow attackers to:
- Access unauthorized database records.
- Retrieve sensitive information.
- Compromise data confidentiality and integrity.
- Bypass application-level restrictions.
- Modify or delete database information where permissions allow.

## Remediation
Recommended security measures:

1. Use prepared statements and parameterized queries.
2. Avoid dynamically concatenating SQL queries with user input.
3. Apply strict input validation.
4. Follow the principle of least privilege for database accounts.
5. Avoid exposing detailed database errors.
6. Conduct regular security testing and code reviews.

## Evidence
- `reports/` - SQL Injection technical report.
- `screenshots/` - DVWA configuration, injection testing, database enumeration, and practical results.

## Key Takeaways
This exercise demonstrated how insecure SQL query construction can expose sensitive database information. Parameterized queries and least-privilege database permissions are essential defenses.

---
**Internship:** TechBiz Security  
**Week:** 5  
**Task:** 13 - SQL Injection  
**Focus:** Web Application Penetration Testing
