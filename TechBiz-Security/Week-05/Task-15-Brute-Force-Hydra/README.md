# Week 5 · Task 15 — Brute Force & Authentication Attacks (Hydra)

![Internship](https://img.shields.io/badge/Internship-TechBiz%20Security-blue)
![Focus](https://img.shields.io/badge/Focus-Authentication%20Security-red)
![Tool](https://img.shields.io/badge/Tool-THC--Hydra-orange)
![Lab](https://img.shields.io/badge/Environment-DVWA-green)

## Overview

This task explored brute-force authentication attacks using THC-Hydra against the deliberately vulnerable DVWA Brute Force module.

The practical exercise was conducted in an isolated local Kali Linux and DVWA environment. No external or production systems were targeted.

## Objectives

- Understand password-based authentication weaknesses.
- Learn Hydra syntax and the HTTP form module.
- Locate and prepare the RockYou password wordlist.
- Identify login form parameters and failed-login responses.
- Document the attack configuration and troubleshoot command parsing.
- Understand defensive controls against automated login attempts.

## Lab Environment

| Component | Configuration |
|---|---|
| Target | DVWA Brute Force module |
| Target URL | http://localhost/DVWA |
| Attacking system | Kali Linux |
| Kali interface | eth0 — 192.168.154.132 |
| Tool | THC-Hydra v9.7 |
| Wordlist | /usr/share/wordlists/rockyou.txt |
| DVWA security | Low |
| Scope | Isolated local lab |

## Methodology

### 1. Lab preparation and reconnaissance

Verified the local web application and Apache service, accessed DVWA, and configured the Brute Force module for the exercise.

### 2. Wordlist preparation

Located and extracted `rockyou.txt` from the Kali wordlists directory. The report records approximately 14.34 million candidate passwords.

### 3. Login form analysis

Inspected the DVWA login form and its HTTP request parameters. Identified the username, password, Login fields, and the failed-authentication response.

### 4. Hydra configuration and troubleshooting

Used THC-Hydra's `http-get-form` module to document the authentication testing configuration.

The initial run encountered an optional-parameter parsing error involving the failure condition and cookie header. The report documents a simplified alternative command for a subsequent test.

**Result qualification:** The initial run did not confirm recovered credentials. The corrected command is documented as a proposed re-run, not as a verified successful result.

## Practical Evidence

### Screenshot 01–06

![Screenshot 01](<screenshots/Screenshot 01.png>)

![Screenshot 02](<screenshots/Screenshot 02.png>)

![Screenshot 03](<screenshots/Screenshot 03.png>)

![Screenshot 04](<screenshots/Screenshot 04.png>)

![Screenshot 05](<screenshots/Screenshot 05.png>)

![Screenshot 06](<screenshots/Screenshot 06.png>)

### Screenshot 07–12

![Screenshot 07](<screenshots/Screenshot 07.png>)

![Screenshot 08](<screenshots/Screenshot 08.png>)

![Screenshot 09](<screenshots/Screenshot 09.png>)

![Screenshot 10](<screenshots/Screenshot 10.png>)

![Screenshot 11](<screenshots/Screenshot 11.png>)

![Screenshot 12](<screenshots/Screenshot 12.png>)

### Screenshot 13–18

![Screenshot 13](<screenshots/Screenshot 13.png>)

![Screenshot 14](<screenshots/Screenshot 14.png>)

![Screenshot 15](<screenshots/Screenshot 15.png>)

![Screenshot 16](<screenshots/Screenshot 16.png>)

![Screenshot 17](<screenshots/Screenshot 17.png>)

![Screenshot 18](<screenshots/Screenshot 18.png>)

### TryHackMe Completion Evidence

![TryHackMe Hydra Room](<screenshots/room.png>)

## Security Findings and Defensive Recommendations

The exercise illustrates the risks of weak passwords and authentication endpoints without sufficient protections.

Recommended defensive controls:

- Enforce strong passwords and block known compromised passwords.
- Implement login rate limiting and progressive delays.
- Apply account lockout policies carefully.
- Require multi-factor authentication.
- Monitor repeated authentication failures.
- Use generic authentication error messages.
- Implement CSRF protections and secure session handling.

## Technical Report

[Hydra Brute Force — Full Technical Report](Hydra_BruteForce_Report.pdf)

## Conclusion

This task covered the preparation, analysis, configuration, and troubleshooting stages of an authentication brute-force exercise using Hydra against a local DVWA target.

It also highlighted why layered authentication defenses are necessary to protect login systems from automated password guessing.

**Scope:** Educational testing in an isolated local lab only.
