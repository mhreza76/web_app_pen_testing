# Web Application Penetration Testing — Lab Notes

Hands-on study notes from my self-directed learning in web application security. Each file documents a vulnerability class: how it is identified, how it is exploited in a controlled lab, and how it is remediated.

All exercises were performed on **intentionally vulnerable applications** set up for learning — **DVWA**, **Metasploitable2**, and **Mutillidae** — on isolated local virtual machines. This repository is for **educational and defensive purposes only**.

## Contents

| # | Topic | Notes |
|---|---|---|
| 01 | [Reconnaissance](01.Reconnaissance.md) | Target validation, subdomain discovery, fingerprinting (WHOIS, dnsrecon, Sublist3r, Nmap, WhatWeb) |
| 02 | [Information Gathering](02.Information%20Gathering.md) | Owner, technology, and DNS enumeration; directory discovery |
| 03 | [File Upload Vulnerabilities](03.File%20Upload%20Vulnerabilities.md) | Uploading web shells and the controls that prevent it |
| 04 | [Exploiting Basic Code Execution](04.Exploiting%20basic%20code%20execution.md) | Command execution, local/remote file inclusion, and mitigations |
| 05 | [SQL Injection](05.SQL%20Injection.md) | Manual injection, UNION-based extraction, and defenses |
| 06 | [sqlmap](06.sqlmap.md) | Automated SQL injection enumeration |
| 07 | [XSS Vulnerabilities](07.XSS%20Vulnerabilities.md) | Reflected, stored, and DOM-based XSS; prevention |
| 08 | [Insecure Session Management](08.Insecure%20Session%20Management.md) | CSRF and session-handling weaknesses |
| 09 | [Brute Force / Dictionary Attack](09.Brute%20Force_Dictionary%20Attack.md) | Wordlist generation and authentication attacks |

## Methodology

Each topic follows the same structure: **identify** the weakness, **demonstrate** it in the lab, and **remediate** it. The emphasis throughout is on understanding *why* a vulnerability exists and *how secure development prevents it* — not just how to trigger it.

## Tools

Burp Suite · OWASP ZAP · Nmap · sqlmap · Nikto · Sublist3r · Hydra · Metasploit · and the Kali Linux toolset.

## Background

I am a software engineer with nearly four years of experience building national e-government web platforms, now moving into cybersecurity research. Penetration testing of real applications — including finding a file-upload flaw that could lead to remote code execution — is what drew me to study application security at a deeper level. These notes are part of that transition.

- Portfolio: *(coming soon)*
- Google Scholar: https://scholar.google.com/citations?user=GpufhSQAAAAJ

## Disclaimer

These notes are intended solely for **authorized security testing and education**. Only test systems you own or have explicit written permission to assess. Applying these techniques against systems without authorization is illegal.
