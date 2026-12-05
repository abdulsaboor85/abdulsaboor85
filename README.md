<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f2027,50:203a43,100:2c5364&height=240&section=header&text=Abdul%20Saboor&fontSize=66&fontColor=ffffff&fontAlignY=38&desc=Entry-level%20SOC%20Analyst%20%7C%20Detection%20%26%20Incident%20Response&descSize=18&descAlignY=60&animation=fadeIn" alt="Abdul Saboor banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=760&lines=I+triage+alerts+in+Wazuh;I+write+my+own+detection+rules;I+caught+real+attackers+with+my+own+honeypot;Ready+to+do+this+for+a+real+team" alt="Typing animation" />

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdul-saboor-082866290/)
[![Email](https://img.shields.io/badge/Email-Write_to_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdulsaboor12t@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-SOC--Journey-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdulsaboor85/SOC-Journey)

![Open to work](https://img.shields.io/badge/Open_to_work-SOC_Analyst_%7C_Junior_Security_Analyst-2ea44f?style=flat-square)
![Location](https://img.shields.io/badge/Based_in-Rawalpindi,_Pakistan-555?style=flat-square)
![Remote](https://img.shields.io/badge/Remote-OK-555?style=flat-square)

</div>

---

## 👋 About me

I am a final year BSCS student at **CUST Islamabad**. I want to work as a **SOC analyst** and triage real alerts for a real team, from day one.

In Wazuh I have investigated brute force attacks, malicious PowerShell and malware uploads. I check suspicious IPs and files with VirusTotal and AbuseIPDB, write my own detection rules, and document cases in TheHive mapped to MITRE ATT&CK.

I built this experience in **2 security internships** (NLC and Tech Hierarchy, with a **Letter of Appreciation**) and in labs I built myself.

<div align="center">

| 🎓 Study | 🏅 Results | 📜 Certificate | 🗣️ Languages |
|:---:|:---:|:---:|:---:|
| BS Computer Science, CUST | CGPA 3.35, Dean's Honor Roll 3 times | Google Cybersecurity Professional | Urdu (native), English (professional) |

</div>

---

## 📊 My work in numbers

<div align="center">

| 🍯 Honeypot | ⚡ Automation | 🛡️ Detection | 🔥 Pen test |
|:---:|:---:|:---:|:---:|
| **83** attacker IPs caught | **2 sec** from alert to workflow | **7** MITRE techniques mapped | **3** critical findings (CVSS 9.8) |
| **152** connections seen | **4m 26s** to trace a cryptominer | **3 of 3** custom Snort rules alerted | vsftpd backdoor, SQLi, command injection |

</div>

---

## ⭐ Featured work

### 🍯 Honeypot and Threat Intelligence Pipeline on AWS

I left a fake SSH server on the internet for one week to see how real attackers behave.

- 83 IPs made 152 connections, and 6 IPs logged in 8 times with default passwords
- 3 attackers uploaded files, and VirusTotal flagged them **42/65, 36/62 and 46/64**. I only checked hashes and never ran any file
- Best catch was a **cryptominer**, traced in 4 minutes 26 seconds
- Any Wazuh alert at level 10 or higher starts an n8n workflow in 2 seconds
- Closed the main attack as a **True Positive** in TheHive, mapped to 7 MITRE ATT&CK techniques

```mermaid
flowchart LR
    A[Attacker] --> B[Cowrie honeypot]
    B --> C[Wazuh rules]
    C -->|level 10+| D[n8n workflow]
    D --> E[AbuseIPDB + VirusTotal]
    E --> F[TheHive case]
    F --> G[Approval email]
```

👉 [Read the full project](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Honeypot_SOC)

---

### 🌐 Safe Company Network Lab (Technitium DNS, Pi-hole, Wazuh)

A small company network on AWS that blocks bad websites and raises a SOC alert when someone opens one.

- 3 servers in an AWS VPC: private DNS, a DNS filter blocking **180,000+ domains**, and a Wazuh SIEM
- Wrote a custom decoder and rule (**ID 100100**) that turns Pi-hole block logs into alerts
- YouTube blocks made no alert at first. My own denylist logs "regex denied" and not "gravity blocked". I fixed the decoder to cover all 3 log types

👉 [See the lab](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Safe_Company_Network_Lab)

---

### 🤖 Mini SOAR

Wazuh detects the attack, VirusTotal checks the IP, TheHive opens a case, and the IP is blocked only after email approval. Tested with real failed-login attacks on Windows Server 2022 with Sysmon.

👉 [See the project](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Mini-SOAR)

---

## 🧪 More projects

| Project | What I did |
|---|---|
| [🔐 IAM Lab](https://github.com/abdulsaboor85/SOC-Journey/tree/main/IAM) | 4 machines, Authentik SSO, 3 apps, two factor VPN with FreeRADIUS. Presented to the Director at NLC |
| [🖥️ Wazuh and Sysmon Lab](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Wazuh_Report) | Caught encoded PowerShell (T1059.001). Fixed my own rule 100010 with if_sid |
| [🚨 Snort Rules](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Snort) | 3 custom rules (ICMP, SSH, HTTP), all 3 raised alerts |
| [📡 Wireshark](https://github.com/abdulsaboor85/SOC-Journey/tree/main/wireshark) | Packet capture and traffic analysis |
| 🎣 GoPhish Lab | Safe phishing test with my own accounts, report with fixes |
| 🧠 RAG Research Assistant | Final year project: Flask, LangChain, ChromaDB, Gemini, Ollama |

---

## 💼 Experience

**🛡️ Information Security Intern** · National Logistics Corporation (NLC), ICT Branch · *Jul to Sep 2026*

- Built an IAM lab, a Wazuh and Sysmon lab, a Mini SOAR and a GoPhish test, each with a MITRE ATT&CK report
- Wrote 3 custom Snort rules and tested them from Kali
- Ran a pen test with Nmap and Metasploit: 3 critical findings (CVSS 9.8) and a report with fixes
- Got a **Letter of Appreciation**

**🔎 SOC Analyst Intern** · Tech Hierarchy · *Mar 2026*

- Investigated a simulated brute force attack in Wazuh and flagged accounts with more than 5 failed logins
- Pulled the decoded command, user and time from a PowerShell Script Block Logging event
- Tested 3 custom Wazuh rules: brute force, suspicious account creation, malicious file drops

---

## 🧰 Tools I use

<div align="center">

![Wazuh](https://img.shields.io/badge/Wazuh-3F51B5?style=for-the-badge)
![TheHive](https://img.shields.io/badge/TheHive-F5A623?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Snort](https://img.shields.io/badge/Snort-EF3E36?style=for-the-badge)
![Cowrie](https://img.shields.io/badge/Cowrie-Honeypot-2E7D32?style=for-the-badge)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

</div>

<details>
<summary><b>👉 See the full skills list</b></summary>

<br>

**Security Operations:** SIEM, SOAR, alert triage, incident response, detection rules, log analysis (Windows Event Logs, Linux Syslog), File Integrity Monitoring, threat intelligence, honeypot analysis, MITRE ATT&CK

**Tools:** Wazuh, Sysmon, Cowrie, TheHive, n8n, VirusTotal, AbuseIPDB, Shodan, Snort, Wireshark, Nmap, Nikto, Metasploit (basics), GoPhish, Pi-hole

**Identity and Access:** Active Directory, Group Policy, LDAP, SSO, OAuth2/OIDC, MFA/TOTP, RBAC, FreeRADIUS, Zero Trust concepts

**Network:** pfSense, OpenVPN, IDS/IPS, TCP/IP, DNS (Technitium, Pi-hole), subnetting, segmentation

**Vulnerability Management:** CVE/CVSS, vulnerability assessment, SQL injection, XSS, phishing simulation, SPF and DKIM

**Systems and Cloud:** Windows Server 2019/2022, Windows 10/11, Ubuntu, Kali, VirtualBox, AWS (EC2, VPC, Security Groups, Systems Manager), Flask

**Frameworks:** NIST CSF, ISO 27001, CIS Controls, GDPR and PCI DSS awareness

</details>

---

## 🎓 Education and certificates

- 🎓 **BS Computer Science**, CUST Islamabad (2023 to 2027), CGPA 3.35, Dean's Honor Roll: Spring 2023, Spring 2025, Spring 2026
- 📜 **Google Cybersecurity Professional Certificate** (9 courses)
- 🏅 **NSCT, HEC Pakistan**: 86.5th percentile
- 📄 **Internship Certificate and Letter of Appreciation**, NLC

---

## 📈 GitHub activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=abdulsaboor85&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub stats" />
<img height="170" src="https://streak-stats.demolab.com?user=abdulsaboor85&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=abdulsaboor85&theme=tokyo-night&hide_border=true&bg_color=0d1117&area=true" alt="Activity graph" width="95%" />

</div>

---

## 📫 Let's talk

I am looking for my first **SOC Analyst** role. If your team needs someone who can triage alerts, write detection rules and document cases properly, send me a message.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Message_me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdul-saboor-082866290/)
[![Email](https://img.shields.io/badge/Email-abdulsaboor12t@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdulsaboor12t@gmail.com)

*Built with patience, broken with curiosity, fixed with logs.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" alt="footer" width="100%" />

</div>
