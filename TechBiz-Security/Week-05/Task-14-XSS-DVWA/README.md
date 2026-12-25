# Week 5 - Task 14: Cross-Site Scripting (XSS) - DVWA

![Internship](https://img.shields.io/badge/Internship-TechBiz%20Security-blue)
![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-red)
![Lab](https://img.shields.io/badge/Lab-DVWA-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview

This task focused on understanding and testing Cross-Site Scripting (XSS) vulnerabilities using Damn Vulnerable Web Application (DVWA) in a controlled local laboratory environment.

The practical exercises covered Reflected XSS and Stored XSS, demonstrating how improperly handled user input can result in JavaScript execution in a victim's browser.

## Objectives

- Understand Cross-Site Scripting vulnerabilities.
- Explore Reflected XSS.
- Explore Stored XSS.
- Test JavaScript execution in a controlled environment.
- Compare the behavior of reflected and stored payloads.
- Understand the security impact of XSS.
- Identify effective remediation techniques.

## Lab Environment

| Component | Description |
|---|---|
| Application | Damn Vulnerable Web Application (DVWA) |
| Platform | Local laboratory |
| Operating System | Kali Linux |
| Web Server | Apache |
| Module | XSS (Reflected) and XSS (Stored) |
| Security Level | Low |

## Tools and Resources

- Kali Linux
- DVWA
- Apache
- Web Browser
- TryHackMe - XSS
- OWASP Cross-Site Scripting Prevention guidance

## Practical Methodology

### 1. Reflected Cross-Site Scripting

Reflected XSS occurs when an application includes untrusted request data in its response without appropriate output encoding.

The following harmless proof-of-execution payload was tested in the DVWA Reflected XSS module:

```html
<script>alert(1)</script>
```

The browser-side JavaScript alert demonstrated that the application reflected user-controlled input into an executable context.

**Practical Evidence:**

![Reflected XSS Testing](<screenshots/03-reflected-xss.png>)

### 2. Stored Cross-Site Scripting

Stored XSS occurs when an application saves untrusted content and later displays it to users without appropriate output encoding.

The DVWA guestbook functionality was used to investigate persistent XSS behavior.

The test involved submitting a harmless JavaScript proof-of-execution payload through the guestbook and observing its behavior when the stored content was displayed.

**Practical Evidence:**

![Stored XSS Testing](<screenshots/04-stored-xss.png>)

## Reflected XSS vs Stored XSS

| Characteristic | Reflected XSS | Stored XSS |
|---|---|---|
| Persistence | Not normally stored | Persisted by the application |
| Delivery | Crafted request or input | Stored application content |
| Execution | When the vulnerable response is rendered | When stored content is displayed |
| Potential victims | Users interacting with a crafted request | Users viewing affected content |

## Security Impact

Depending on the application and browser context, XSS may allow an attacker to:

- Execute unauthorized JavaScript in another user's browser.
- Manipulate page content and application behavior.
- Perform actions within an authenticated user's session.
- Access sensitive information exposed to client-side scripts.
- Deliver phishing content through a trusted application.
- Damage user trust and application integrity.

## Remediation and Defensive Measures

### 1. Context-Aware Output Encoding

Encode untrusted data according to its output context, including HTML, HTML attributes, JavaScript, and URLs.

### 2. Input Validation

Validate input against expected formats and reject invalid or unexpected data.

### 3. Safe DOM Manipulation

Prefer safe DOM APIs such as `textContent` rather than inserting untrusted data through unsafe HTML operations.

### 4. Content Security Policy

Implement a restrictive Content Security Policy (CSP) to reduce the impact of injected scripts.

### 5. Secure Cookie Configuration

Use appropriate `HttpOnly`, `Secure`, and `SameSite` cookie attributes to strengthen session protection.

## TryHackMe Learning Evidence

The associated TryHackMe XSS room was included as part of the task's learning requirements.

![TryHackMe XSS Completion Evidence](<screenshots/room.png>)

Room: [TryHackMe - XSS](https://tryhackme.com/room/axss)

## Key Takeaways

This task provided practical exposure to two important client-side web application vulnerabilities.

The exercises demonstrated the difference between reflected and persistent XSS and reinforced the importance of context-aware output encoding, secure DOM manipulation, input validation, and browser-side security controls.

## Deliverables

- **Technical Report:** [Download XSS DVWA Report](XSS_DVWA_Report.pdf)
- **Reflected XSS:** `screenshots/03-reflected-xss.png`
- **Stored XSS:** `screenshots/04-stored-xss.png`
- **TryHackMe Evidence:** `screenshots/room.png`

---

**Internship:** TechBiz Security  
**Week:** 05  
**Task:** 14 - Cross-Site Scripting  
**Domain:** Web Application Security  
**Lab:** Damn Vulnerable Web Application (DVWA)

