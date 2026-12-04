# penetration-Report-on-Mediroza-General-Hospital
## Project Overview

This project documents an authorized web application penetration-testing exercise completed as part of my cybersecurity internship.

The assessment focuses on identifying security weaknesses in a hospital web application, analyzing their potential impact, and providing recommendations to improve application and data security.

This repository contains a sanitized educational report. Confidential target information and sensitive evidence have intentionally been excluded.

## Objectives

- Understand the web application penetration-testing process.
- Perform initial reconnaissance.
- Identify authentication and input-validation weaknesses.
- Understand SQL injection risks.
- Assess PDF password security.
- Analyze document metadata.
- Identify exposed directories and database backups.
- Prepare a professional penetration-testing report.
- Recommend security improvements.

## Assessment Methodology

The assessment was organized into four milestones.

### Milestone 1 – Initial Access and Reconnaissance

- Examined publicly available directory information.
- Identified the patient portal login page.
- Tested login responses for username enumeration.
- Assessed the login functionality for SQL injection.
- Reviewed access-control weaknesses affecting patient reports.

### Milestone 2 – PDF Encryption Analysis

- Examined password protection on PDF documents.
- Extracted PDF encryption hashes in the authorized exercise.
- Evaluated password strength using wordlist-based testing.
- Created an unlocked working copy for subsequent metadata analysis.

### Milestone 3 – Deep Reconnaissance

- Examined PDF metadata.
- Identified potentially sensitive internal information.
- Investigated the reference to an old backup directory.
- Identified directory listing and database backup exposure.
- Analyzed the security implications of exposed database information.

### Milestone 4 – Penetration Testing Report

- Consolidated the security findings.
- Classified vulnerabilities according to risk.
- Evaluated potential security impacts.
- Prepared recommendations and remediation measures.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| cURL | Reconnaissance |
| Web Browser | Web application assessment |
| PDF Hash Calculator | PDF hash extraction |
| Password Cracker | Password-strength assessment |
| qpdf | PDF decryption in the authorized exercise |
| ExifTool | Metadata analysis |
| SQL | Database backup analysis |

## Security Findings

The assessment identified the following seven vulnerabilities:

| No. | Vulnerability | Risk |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Login Bypass | Critical |
| 3 | PDF Access-Control Weakness | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Directory Listing and Backup Exposure | Critical |
| 7 | Confidential Database Information Exposure | Critical |

## Recommendations and Remediation

**1. Username Enumeration**
- Use consistent login error messages.
- Avoid revealing whether an account exists.

**2. SQL Injection**
- Implement prepared statements.
- Use parameterized SQL queries.
- Validate user input.

**3. PDF Access Control**
- Store sensitive documents outside public web directories.
- Enforce authentication and authorization.
- Use strong, unique document passwords.

**4. Weak PDF Passwords**
- Enforce strong password policies.
- Avoid commonly used passwords.

**5. PDF Metadata Exposure**
- Remove unnecessary metadata before sharing documents.
- Avoid exposing internal employee or organizational information.

**6. Directory Listing**
- Disable directory listing on web servers.
- Restrict access to sensitive directories.

**7. Database Backup Exposure**
- Never store database backups in publicly accessible directories.
- Move backup files to secure storage.
- Apply appropriate access restrictions.

## Key Learning Outcomes

Through this project, I improved my understanding of:

- Web application reconnaissance.
- Authentication security.
- SQL injection vulnerabilities.
- PDF encryption and password security.
- File metadata analysis.
- Directory listing misconfiguration.
- Database backup security.
- Vulnerability classification and remediation.
- Professional penetration-testing documentation.

## Project Disclaimer

This project is documented for educational and cybersecurity training purposes.

Testing activities must only be performed on systems for which explicit authorization has been granted. No confidential patient information, database backups, credentials, or other sensitive client data are included in this repository.

## Author

**Nwafor Faith Oluchukwu**

Cybersecurity Intern