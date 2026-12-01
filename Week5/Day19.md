# Day 19 – Nmap Scripting Engine and Vulnerability Detection

**Date:** 21 July 2026  
**Topic:** Nmap Scripting Engine and Vulnerability Detection

### 1. Topics Covered
- Introduction to Nmap Scripting Engine (NSE).
- NSE script categories.
- Service analysis.
- Vulnerability assessment.
- Security scanning.

### 2. Concepts Learned
Today, I studied the Nmap Scripting Engine, which allows Nmap to perform additional tasks through scripts.

I learned about different script categories, including discovery, safe, default, and vulnerability-related scripts. I understood that NSE can help gather additional service information and identify possible security weaknesses.

I also learned that automated vulnerability detection results need manual verification because they may sometimes produce false positives.

### 3. Practical Work
- Explored available Nmap scripts.
- Viewed NSE help information.
- Studied safe script execution.
- Examined scan results from an authorized lab environment.

### 4. Tools / Commands Used
- `nmap --script-help default`
- `nmap -sC 127.0.0.1`
- `nmap --script safe 127.0.0.1`

### 5. Learning Outcomes
I understood the purpose of NSE and how scripts extend Nmap's scanning capabilities. I also learned the importance of verifying potential vulnerabilities before reporting them.
