# Week 6 — Task 17: Password Cracking (John the Ripper & Hashcat)

## Overview

This task explores password hashing, dictionary attacks, and password verification using John the Ripper, Hashcat, and Python bcrypt.

## Objectives

- Understand password hashing versus encryption.
- Generate MD5 and SHA-family hashes.
- Perform dictionary-based password cracking.
- Generate and verify bcrypt password hashes.
- Compare John the Ripper and Hashcat.
- Complete the TryHackMe Crack the Hash room.

## Tools & Technologies

- Kali Linux
- John the Ripper
- Hashcat
- Python 3
- bcrypt
- RockYou wordlist
- TryHackMe — Crack the Hash

## Practical Activities

| Activity | Description |
|---|---|
| MD5 | Hash generation and dictionary attack with John |
| SHA-1 | Dictionary attack and password recovery |
| bcrypt | Hash generation and password verification |
| Hashcat | MD5 dictionary attack attempt |
| TryHackMe | Crack the Hash room |

## Key Concepts

**Hashing:** A one-way transformation that produces a fixed-length digest.

**Encryption:** A reversible transformation requiring an appropriate key.

**Dictionary attack:** Tests password candidates against a target hash using a wordlist.

**bcrypt:** A password-hashing algorithm with configurable computational cost.

## Results

- John the Ripper reported successful password recovery.
- SHA-1 cracking recovered the candidate `password123`.
- bcrypt password verification returned `True`.
- Hashcat execution encountered token-length errors.
- TryHackMe room screenshot evidence is included.

## Evidence

All practical screenshots are available in the `screenshots/` directory.

## Report

[Task 17 — Password Cracking Report](Task17_Password_Cracking_Report.pdf)

## Conclusion

This practical task demonstrated password-hashing concepts, dictionary-based password recovery, and bcrypt verification. It highlighted the importance of using dedicated password-hashing algorithms rather than fast general-purpose hash functions for password storage.

**Internship:** TechBiz Security  
**Week:** 6  
**Task:** 17 — Password Cracking (Hashes)
