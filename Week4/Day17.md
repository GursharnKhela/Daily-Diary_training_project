# Day 17 – Nmap Scan Types and Port Scanning

**Date:** 17 July 2026  
**Topic:** Nmap Scan Types and Port Scanning

### 1. Topics Covered
- TCP connect scanning.
- SYN scanning.
- UDP scanning.
- Port scanning techniques.
- Port state identification.

### 2. Concepts Learned
Today, I studied different scanning techniques supported by Nmap. I learned that TCP connect scanning establishes a complete TCP connection, while SYN scanning examines the initial stages of TCP communication.

I also studied UDP scanning and understood that UDP services can behave differently because UDP does not establish a connection in the same way as TCP.

### 3. Practical Work
- Performed port scans on an authorized test system.
- Compared different scanning methods.
- Identified open and closed ports.
- Observed how scan results are displayed.

### 4. Tools / Commands Used
- `nmap -sT 127.0.0.1`
- `sudo nmap -sS 127.0.0.1`
- `sudo nmap -sU 127.0.0.1`
- `nmap -p 22,80,443 127.0.0.1`

### 5. Learning Outcomes
I understood different Nmap scanning methods and learned how port scanning helps identify services that may require further security assessment.
