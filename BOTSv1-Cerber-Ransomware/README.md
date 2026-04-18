# 🕵️‍♂️ Cerber Ransomware Incident Response & DFIR Report

## 📌 Project Overview
This repository contains a comprehensive Digital Forensics and Incident Response (DFIR) report based on the **Splunk Boss of the SOC (BOTS) v1** dataset. The objective of this project was to hunt, analyze, and document a full ransomware infection lifecycle (Cerber Ransomware) using SIEM telemetry.

The report is written in Polish and structured to simulate a real-world enterprise incident report, adhering to industry standards and the **MITRE ATT&CK** framework.

## 🛠️ Tools & Technologies Used
* **SIEM:** Splunk Enterprise
* **Telemetry:** Windows Sysmon (Event IDs 1, 2, 3, 5, 7), Windows Registry Logs
* **Framework:** MITRE ATT&CK
* **Concepts:** Threat Hunting, Malware Behavior Analysis, Process Hollowing, C2 Traffic Analysis, Privilege Escalation.

## 🔍 Attack Kill Chain Highlights
Through log correlation and timeline analysis, the following attack path was reverse-engineered:
1. **Initial Access:** Social Engineering / USB Baiting (`T1091`) leading to malicious Word macro execution (`T1204.002`).
2. **Execution:** LOLBins usage (`cmd.exe`, `wscript.exe`) to drop and execute obfuscated VBS scripts (`T1059`).
3. **Defense Evasion:** * Advanced **Process Hollowing / Injection** (`T1055.012`) hiding the malicious payload inside `osk.exe`.
   * **Timestomping** (`T1070.006`) and **Self-Deletion** (`T1070.004`) to destroy forensic evidence.
4. **Impact:** * Disabling Windows Recovery features via `vssadmin` & `bcdedit` (`T1490`).
   * Mass file encryption (`T1486`) and UDP Subnet Sweeping (`T1568.002`) over port `6892` for C2 communication.

## 📄 The Report
The full technical report includes an Executive Summary, detailed Technical Analysis (IoCs, TTPs), a forensic Timeline, and Post-Incident Recommendations.

🔗 **[Read the full DFIR Report here (PDF)](Link_do_twojego_PDFa_w_repo)**

---
*Note: This project was created for educational purposes and as preparation for the CDSA (Certified Digital Forensics & Incident Response Analyst) certification.*
