# README - Network Security Assessment ZIP Evidence

This ZIP file contains all technical evidence used for the cybersecurity assessment of **92 Medical Quality**.  
It supports Tasks 1–5 of the assessment and aligns directly with the written report.

The evidence demonstrates reconnaissance, identification of weaknesses, implementation of defensive controls using **pfSense**, risk assessment, and an iteration log.

---

# 1. Lab Environment Information

# Kali Linux (Attacker Machine)
- Used for reconnaissance, exploitation, and validation testing
- Tools used: Nmap, Metasploit, Telnet, FTP, DistCC, UnRealRCD
- IP Address: `192.168.56.103`
- Network Mode: VirtualBox - Internal Network, 'labnet' Adapter

# Metasploitable2 (Target Machine)
- Used as the vulnerable healthcare system simulation
- Services tested include FTP, SSH, Telnet, IRC, and DistCC
- IP Address: `192.168.56.104`
- Network Mode: VirtualBox - Internal Network, 'victimNet' Adapter

# pfSense Firewall (Defensive Control)
- Used to implement network-level security controls
- Positioned between Kali Linux and Metasploitable2
- Firewall rules applied to block vulnerable services
- Interfaces used: LAN / OPT1
- Network Mode: VirtualBox - NAT, Internal Network-labnet, Internal Network, 'victimNet' Adapter, 

Connectivity between systems was confirmed using `ping` tests before and after controls.  
All setup screenshots are included in the **Lab Setup** and **Task3_Controls** folders.

---

# 2. Folder Structure Overview

# Task1_Reconnaissance
- Basic Nmap scan
- Service and version scan (`-sV`)
- Aggressive scan (`-A`)
- OS detection and banner grabbing
- Trimmed outputs and screenshots

# Task2_Weaknesses
- Weakness 1: Anonymous FTP access
- Weakness 2: Telnet service without encryption
- Weakness 3: UnrealIRCd backdoor (Port 6667)
- Weakness 4: DistCC remote command execution (Port 3632)
- Each folder contains evidence confirming the weakness

# Task3_Controls
- Control 1: FTP blocked via pfSense (Port 21)
- Control 2: Telnet blocked via pfSense (Port 23)
- Control 3: UnrealIRCd blocked via pfSense (Port 6667)
- Control 4: DistCC blocked via pfSense (Port 3632)
- Includes firewall rules, filtered scan results, Wireshark results confirming no response and re-test evidence
- Network diagram: **Defensive Network Configuration using pfSense**

# Task4_Risk_Assessment
- Risk assessment table for 92 Medical Quality
- Likelihood, impact, priority, and rationale included

# Task5_Iteration_Log
- Iteration log table showing:
  - Actions taken
  - Issues found
  - Fixes applied
  - Final outcomes

# Appendix_Figures
- All screenshots referenced in the report, the reason why all the evidences added in the Appendix, it is all because of the better understanding of the system.
- Clearly named and organised for marking review

---

# 3. How to Reproduce the Lab

1. Import Kali Linux, Metasploitable2, and pfSense into VirtualBox
2. Set all machines to **Internal Network**
3. Assign pfSense between Kali and Metasploitable
4. Verify IP addresses using:

# ifconfig

5. Test connectivity:


# ping 192.168.56.104


6. Run reconnaissance:


nmap 192.168.56.104
nmap -sV 192.168.56.104
nmap -A 192.168.56.104


7. Confirm weaknesses:
- Anonymous FTP login
- Telnet plaintext access
- UnrealIRCd backdoor
- DistCC remote execution

8. Apply pfSense firewall rules:
- Block TCP 21 (FTP)
- Block TCP 23 (Telnet)
- Block TCP 6667 (IRC)
- Block TCP 3632 (DistCC)

9. Re-run scans to confirm services are filtered or blocked.

---

# 4. Notes

- VM disk images are not included due to file size limits
- All testing was conducted in an isolated, authorised lab
- No live systems or real data were accessed
- The Evidence ZIP contains all required evidence to verify assessment outcomes

---

**END OF README**


