# Day 18 – Nmap Service Detection and OS Identification

**Date:** 120 July 2026  
**Topic:** Nmap Service Detection and OS Identification

### 1. Topics Covered
- Service version detection.
- Operating system detection.
- Service enumeration.
- Banner information.
- Network scan analysis.

### 2. Concepts Learned
Today, I learned how Nmap identifies services running on open ports. Service detection helps determine which application or service is operating on a particular port and may provide version information.

I also studied operating system detection, which attempts to identify the operating system of a target based on network responses and other characteristics.

### 3. Practical Work
- Performed service detection on an authorized test machine.
- Explored service version information.
- Studied operating system detection results.
- Compared basic scanning and detailed scanning output.

### 4. Tools / Commands Used
- `nmap -sV 127.0.0.1`
- `sudo nmap -O 127.0.0.1`
- `nmap -A 127.0.0.1`

### 5. Learning Outcomes
I learned how service detection and OS identification provide useful information during security assessments. I also understood how exposed or outdated services can increase security risks.
