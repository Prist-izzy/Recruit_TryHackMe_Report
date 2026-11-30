# Recruit – Web Application Penetration Testing Report

## Project Overview

This project documents a black-box penetration test of the Recruit web application on TryHackMe. The assessment focused on identifying and exploiting web application vulnerabilities, evaluating their security impact, and documenting practical remediation measures.

## Objectives

- Identify exposed services and application entry points.
- Discover web application vulnerabilities through enumeration and testing.
- Assess the impact of Local File Inclusion (LFI) and SQL Injection.
- Evaluate the exposure of sensitive configuration data and user information.
- Document findings and recommend security improvements.

## Methodology

The assessment followed a structured penetration testing approach:

1. **Reconnaissance:** Identified exposed services and application entry points.
2. **Enumeration:** Used directory and content discovery to identify accessible resources.
3. **Vulnerability Assessment:** Investigated input-handling weaknesses and file inclusion vulnerabilities.
4. **Exploitation:** Exploited LFI to access sensitive configuration data and credentials, then investigated SQL injection to enumerate database information.
5. **Post-Exploitation:** Evaluated the level of access obtained and retrieved the challenge flag.
6. **Reporting:** Documented findings, supporting evidence, security impact, and remediation recommendations.

## Tools Used

- Nmap – Network reconnaissance and service enumeration.
- Gobuster – Directory and web content enumeration.
- Burp Suite – Web application traffic interception and testing.
- SQL injection testing techniques – Database enumeration and data extraction.

## Key Findings

- **Local File Inclusion (LFI):** Identified a file inclusion vulnerability that exposed sensitive application configuration data and credentials.
- **SQL Injection:** Exploited SQL injection to investigate database structure and extract user information.
- **Sensitive Information Disclosure:** Demonstrated the risk of exposing application credentials and database information.
- **Administrative Access:** Progressed through the identified weaknesses to obtain administrative access within the challenge environment.

## Security Impact

The identified vulnerabilities demonstrated how weaknesses in file handling, input validation, and sensitive data protection can be chained to compromise application confidentiality and access controls.

## Recommendations

- Implement strict input validation and allowlisted file access.
- Use parameterized SQL queries and prepared statements.
- Store credentials securely and rotate exposed credentials.
- Apply least-privilege database permissions.
- Implement appropriate access controls and security monitoring.

## Deliverables

The full penetration testing report contains the technical findings, exploitation evidence, attack progression, impact assessment, and remediation recommendations.

**Environment:** TryHackMe  
**Assessment Type:** Black-Box Web Application Penetration Testing  
**Year:** 2026
