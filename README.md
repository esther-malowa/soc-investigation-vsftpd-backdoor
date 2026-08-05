# SOC Investigation: vsftpd 2.3.4 Backdoor Exploitation

A hands-on SOC (Security Operations Center) investigation project simulating a real attack against a vulnerable Linux host, followed by log-based analysis and a full written incident report.

This project was built end-to-end in an isolated home lab: reconnaissance, exploitation, post-exploitation, log collection, evidence correlation, and reporting — mapped against both the **MITRE ATT&CK** framework and the **Lockheed Martin Cyber Kill Chain**.

---

##  Summary

Using an isolated VirtualBox lab consisting of a Kali Linux attacker machine and a Metasploitable2 target, I performed a network reconnaissance scan that identified a critical vulnerability: an outdated FTP service (**vsftpd 2.3.4**) containing a publicly known backdoor (**CVE-2011-2523**). This was exploited using the Metasploit Framework, resulting in **immediate, unauthenticated root-level access** — no privilege escalation required.

Post-exploitation activity confirmed the scope of access, including full system/account enumeration and the discovery of a pre-existing anti-forensic script capable of wiping system logs. I then switched roles from attacker to defender, pulling the target's system logs to assess what evidence of the attack would actually be visible to a SOC analyst — revealing a significant gap in default logging coverage.

The full findings, evidence, and analysis are documented in the incident report linked below.

---

##  Lab Environment

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Attacker machine | Kali Linux 2026.2 (`192.168.56.102`) |
| Target machine | Metasploitable2 (`192.168.56.101`) |
| Network | VirtualBox Host-Only Adapter — isolated, no internet egress |
| Tools used | Nmap 7.99, Metasploit Framework 6.4.135 |

All testing was performed against systems I own and operate personally, fully isolated from any production or external network.

---

##  Key Finding

**Critical: vsftpd 2.3.4 Backdoor (CVE-2011-2523)**

The target was running vsftpd 2.3.4, a version containing a malicious backdoor inserted into the official source distribution in 2011. Exploiting this backdoor via Metasploit granted immediate root access to the system with a single, unauthenticated request — no credentials, no privilege escalation, no user interaction required.

---

##  Attack Chain Overview

| Stage (Cyber Kill Chain) | What Happened |
|---|---|
| 1. Reconnaissance | `nmap -sV -A` scan identified 23 open ports, including vulnerable vsftpd 2.3.4 |
| 2. Weaponization | Selected Metasploit module `exploit/unix/ftp/vsftpd_234_backdoor` |
| 3. Delivery | Exploit sent directly to the FTP service on port 21 |
| 4. Exploitation | Backdoor triggered — shell spawned on the target |
| 5. Installation | Meterpreter payload executed, session established |
| 6. Command & Control | Reverse TCP connection to attacker on port 4444 |
| 7. Actions on Objectives | Root access confirmed, system enumerated, anti-forensic script discovered |

##  MITRE ATT&CK Mapping (Summary)

| Tactic | Technique | ID |
|---|---|---|
| Reconnaissance | Active Scanning | T1595 |
| Initial Access | Exploit Public-Facing Application | T1190 |
| Privilege Escalation | Exploitation for Privilege Escalation | T1068 |
| Command and Control | Application Layer Protocol | T1071 |
| Discovery | System Information Discovery / Account Discovery | T1082 / T1087 |
| Defense Evasion | Indicator Removal: Clear Linux or Mac System Logs | T1070.002 |

Full mapping, evidence, and technical detail are in the report.

---

##  Repository Structure
soc-investigation-vsftpd-backdoor/
├── README.md
├── report/
│ └── SOC_Incident_Report_Esther_Ooko.pdf # Full written incident report
├── evidence/
│ ├── nmap_scan.txt # Full reconnaissance scan output
│ ├── exploit_log.txt # Metasploit exploitation session
│ ├── auth_log_syslog.txt # Target-side log evidence + netstat
│ └── screenshots/
│ ├── 02_exploit_success.png # Meterpreter session established
│ ├── 03_root_access.png # Root access + account enumeration
│ └── 04_netstat_c2.png # Live C2 connection confirmed

---

##  Full Report

The complete incident report — including executive summary, timeline, detailed findings, indicators of compromise, MITRE ATT&CK mapping, Cyber Kill Chain mapping, impact assessment, and recommendations — is available here:

**[ SOC Incident Investigation Report (PDF)](./report/SOC_Incident_Report_Esther Ooko.pdf)**

---

##  Recommendations (Summary)

- Upgrade/replace vsftpd; disable anonymous FTP login
- Apply OS and kernel patches
- Disable legacy unencrypted protocols (Telnet, rlogin, rexec)
- Remove or restrict anti-forensic tooling found on the host
- Implement centralized/remote logging to prevent log tampering
- Expand logging coverage beyond default `auth.log`
- Apply network segmentation and least-privilege access controls
- Conduct regular vulnerability scanning

Full detail in the report.

---

##  Disclaimer

This project was conducted entirely within a private, isolated lab environment against intentionally vulnerable systems (Metasploitable2) that I own and control. No unauthorized systems were accessed. This project is for educational and portfolio purposes only.

---

##  Author

**Esther Ooko**
[LinkedIn](https://linkedin.com/in/esther-malowa-775345263) · estherooko212@gmail.com
