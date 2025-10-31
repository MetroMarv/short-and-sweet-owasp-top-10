---
marp: true
title: Short and sweet - OWASP Top 10
description: Short and sweet
theme: uncover
paginate: true
_paginate: false
header: "**Marvin Rensing** Short and Sweet"
footer: "![image height:75px](https://www.openvalue.eu/images/openvalue-color-square.png)"
backgroundImage: url('https://marp.app/assets/hero-background.svg')


---

# Short and sweet

## OWASP Top 10

---

# OWASP

* Open Worldwide Application Security Project (OWASP)
* community around "enabling organizations to develop, purchase, and maintain applications and APIs that can be trusted"
* Everything released under CC license (Creative Commons Attribution Share-Alike 4.0)

---

# OWASP Top 10

* top 10 root causes / symptoms categories of security risks
* issued every 2 - 4 years
* latest issue 2021, next November 2025 (first 2003)
* authored by group of security experts
* Referenced via `A<number>:<year>` e.g. A01:2021

---

# CWE vs. CVE

* Common Weakness Enumeration (CWE) - taxonomy of types of software flaws
  * e.g. Cross Site Scripting
  * SQL injection
* Common vulnerabilities and Exposures (CVE) - A list of known specific security vulnerabilities in software
  * e.g. Log4Shell
* both published by [Mitre](https://en.wikipedia.org/wiki/Mitre_Corporation)

<!-- _note: 
* CWE (Common Weakness Enumeration): taxonomy of types of software flaws or weaknesses (e.g. Cross Site Scripting)
* CVE (Common vulnerabilities and Exposures): A list of known specific security vulnerabilities in software or firmware (E.g. Log4Shell)
-->

---

# How is it created?

* analyzing 400 different CWEs over [500.000 applications](https://owasp.org/Top10/A00_2021_Introduction/#thank-you-to-our-data-contributors)
* 8 categories chosen based on data
* 2 categories chosen based on survey among AppSec researchers

<!-- _note: 
* CWE (Common Weakness Enumeration): taxonomy of types of software flaws or weaknesses (e.g. Cross Site Scripting)
* CVE (Common vulnerabilities and Exposures): A list of known specific security vulnerabilities in software or firmware (E.g. Log4Shell)
* data is only based on the past, while survey has the current view
-->

---

# How to use it?

* Main Goal: raise Awareness
* [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
* no single test suit

<!-- _note: 
* OWASP ASVS is central document contains standards, ways to test and requirements for web applications (it's also a 120 pages document)
* some things are hard to test (e.g. A04 - Insecure Design, A09: Security Logging)
-->

---

## [A01- Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

* includes issues like:
  * Exposure of Sensitive Information to an Unauthorized Actor
  * Insertion of Sensitive Information Into Sent Data
  * Cross-Site Request Forgery
* ["unauthorized information disclosure, modification, or destruction of [...] data"](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

<!-- _note: 
* missing authorization
* elevation of priviledges
-->
---

## [A02 – Cryptographic Failures](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

* includes issues like:
  * Broken or Risky Crypto Algorithm
  * insufficient certificate validation
  * use of Hard-coded Password

---

## [A03 – Injection](https://owasp.org/Top10/A03_2021-Injection/)

* includes issues like:
  * SQL Injection
  * External Control of File Name or Path
  * Cross-site Scripting

---
## [A04 – Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/)

* new in 2021 release
* ["risks related to design and architectural flaws, with a call for more use of threat modeling, secure design patterns, and reference architectures"](https://owasp.org/Top10/A04_2021-Insecure_Design/)
* includes issues like:
  * Unprotected Storage of Credentials
* Self Assessment for your project via [OWASP SAMM](https://owaspsamm.org/)

<!-- _note:
A secure design can still have implementation defects leading to vulnerabilities that may be exploited. An insecure design cannot be fixed by a perfect implementation as by definition, needed security controls were never created to defend against specific attacks.

Can also be "External Control of File Name or Path"

https://owaspsamm.org/
-->

---
## [A05 – Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

* includes issues like:
  * Unnecessary features are enabled or installed (e.g. ports opened)
  * Default accounts and their passwords are still enabled and unchanged.
  * latest security features are disabled


---
## [A06 – Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)

* includes issues like:
  * Unmaintained Third-Party Components
  * parts of stack out of date (libraries, OS, DB, runtime environment)
* [OWASP Dependency Check Tool](https://owasp.org/www-project-dependency-check/)

---
## [A07– Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)

* includes issues like:
  * Improper Authentication
  * missing or ineffective multi-factor authentication
  * User sessions or authentication tokens not invalidated

---

## [A08 – Software and Data Integrity Failures](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/)

* includes issues like:
  * Download of Code Without Integrity Check
  * insecure CI/CD pipeline
* Solarwinds hack is an example

<!-- _note:
* One of the highes weighted impacts among all top 10 as inverified code may get deployed
* Solarwinds hack:
  * attackers infiltrated the build pipeline and could integrate a trojan in the Orion software
-->

---

## [A09 – Security Logging and Monitoring Failures](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/)

* added via survey
* detect, escalate, and respond to active breaches
* includes issues like:
  * insufficient monitoring and alerting
  * improper output neutralization for logs

<!-- _note:
* challenging to test (mostly through interviews)
* added via the survey among the security researchers
* "Auditable events, such as logins, failed logins, and high-value transactions, are not logged."
-->

---

## [A10 – Server-Side Request Forgery (SSRF)](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/)

* added via survey
* attackers abuse the server to make requests as a trusted party

<!-- _note:
* The severity of SSRF is becoming higher due to cloud services and the complexity of architectures.
* Example customer project, where only calls to public API required authorization
* Kubernetes network policies, OIDC token exchange
-->

---

## Mitigation

* [Static application security testing (SAST)](https://owasp.org/www-community/Source_Code_Analysis_Tools)
  * e.g. Sonar, FindBugs, GitHub, GitLab
* [Software composition analysis (SCA)]() checking libraries/Docker layers, etc.
  * e.g. Snyk, OWASP Dependency Check
* [Dynamic application security testing (DAST)]() audits the running app
  * e.g. Zap
* Security Audits

---

# References

* [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/index.html)

---

# Example projects with security flaws

* [OWASP "completely ridiculous API"](https://github.com/OWASP/crAPI) (Java)
* [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) (Javascript)

---

# Further reads for devs

* [NIST Guidelines on Minimum Standards for Developer Verification of Software](https://www.nist.gov/publications/guidelines-minimum-standards-developer-verification-software)
* [OWASP Code Review Guide (2017)](https://owasp.org/www-project-code-review-guide/)
* [Google Code Review Guidelines](https://google.github.io/eng-practices/review/)
* [OWASP Java Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Java_Security_Cheat_Sheet.html#injection-prevention-in-java)
---

# Q&A
