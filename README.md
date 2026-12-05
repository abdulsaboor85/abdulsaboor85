<p align="center">
  <img src="assets/banner.svg" alt="Abdul Saboor, entry-level SOC analyst" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdul-saboor-082866290/">LinkedIn</a> &nbsp;|&nbsp;
  <a href="mailto:abdulsaboor12t@gmail.com">abdulsaboor12t@gmail.com</a> &nbsp;|&nbsp;
  <a href="https://github.com/abdulsaboor85/SOC-Journey">SOC-Journey (all my labs)</a>
</p>

<p align="center">
  <img src="assets/stats.svg" alt="Honeypot numbers" width="100%">
</p>

## About me

I am a final year BSCS student at CUST Islamabad, and I am looking for my first job as a SOC analyst.

Most of what I know, I learned by building labs and then breaking them. In Wazuh I have worked on brute force attacks, bad PowerShell and malware uploads. I check IPs and files in VirusTotal and AbuseIPDB, write my own detection rules, and write up cases in TheHive with MITRE ATT&CK.

I did two security internships, at NLC and at Tech Hierarchy. NLC gave me a letter of appreciation.

## The honeypot

I left a fake SSH server on the internet for one week. 83 IPs found it and connected 152 times. 6 of them got in using default passwords. 3 uploaded files, and VirusTotal flagged them 42/65, 36/62 and 46/64. I only looked at the hashes and never ran any file.

The best catch was a cryptominer. I traced it in 4 minutes 26 seconds. I closed the main attack in TheHive as a true positive and mapped it to 7 MITRE ATT&CK techniques.

Any Wazuh alert at level 10 or higher starts an n8n workflow in 2 seconds. This is how it flows:

```mermaid
flowchart LR
    A[Attacker] --> B[Cowrie honeypot]
    B --> C[Wazuh rules]
    C -->|level 10 or higher| D[n8n]
    D --> E[AbuseIPDB and VirusTotal]
    E --> F[TheHive case]
    F --> G[Approval email]
```

[Read the full project](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Honeypot_SOC)

## The lab where my rule failed

I built a small company network on AWS with 3 servers: a private DNS server, Pi-hole blocking 180,000+ domains, and Wazuh. I wrote my own decoder and rule (ID 100100) so a blocked website makes a SOC alert.

Then I opened YouTube, which was blocked, and got no alert. I checked the raw logs and found the reason. My own denylist writes "regex denied" and not "gravity blocked", so my rule never matched. I fixed the decoder to cover all 3 log types and the alerts came.

[See the lab](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Safe_Company_Network_Lab)

## Mini SOAR

Wazuh sees the attack, VirusTotal checks the IP, TheHive opens a case, and the IP is blocked only after I approve it by email. I tested it with real failed logins on Windows Server 2022 with Sysmon.

[See the project](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Mini-SOAR)

## Other projects

| Project | What I did |
|---|---|
| [IAM lab](https://github.com/abdulsaboor85/SOC-Journey/tree/main/IAM) | 4 machines, Authentik SSO for 3 apps, two factor VPN with FreeRADIUS. I presented it to the Director at NLC |
| [Wazuh and Sysmon lab](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Wazuh_Report) | Caught encoded PowerShell (T1059.001). My rule 100010 did not fire live, so I chained it to Sysmon rule 61613 with if_sid |
| [Snort rules](https://github.com/abdulsaboor85/SOC-Journey/tree/main/Snort) | 3 custom rules for ICMP, SSH and HTTP. All 3 raised alerts from Kali |
| [Wireshark](https://github.com/abdulsaboor85/SOC-Journey/tree/main/wireshark) | Packet capture and traffic analysis |
| GoPhish lab | Phishing test using only my own accounts, with a report and fixes |
| RAG research assistant | My final year project. Flask, LangChain, ChromaDB, Gemini and a local model on Ollama |

## Experience

**Information Security Intern, National Logistics Corporation (NLC), Jul to Sep 2026**
I built an IAM lab, a Wazuh and Sysmon lab, a Mini SOAR and a GoPhish test, each with a report mapped to MITRE ATT&CK. I wrote 3 Snort rules. I ran a pen test with Nmap and Metasploit and found 3 critical issues (CVSS 9.8), including the vsftpd backdoor, SQL injection and command injection.

**SOC Analyst Intern, Tech Hierarchy, Mar 2026**
I investigated a simulated brute force attack in Wazuh and flagged accounts with more than 5 failed logins. I pulled the decoded command, user and time out of a PowerShell Script Block Logging event, and tested 3 custom Wazuh rules.

## Tools

| Area | What I use |
|---|---|
| Detection and response | Wazuh, Sysmon, Snort, TheHive, n8n, Cowrie |
| Threat intel | VirusTotal, AbuseIPDB, Shodan, MITRE ATT&CK |
| Network | pfSense, OpenVPN, Wireshark, Nmap, Pi-hole, Technitium DNS |
| Identity | Active Directory, Authentik SSO, OAuth2/OIDC, FreeRADIUS, MFA |
| Systems and cloud | AWS (EC2, VPC, Security Groups), Windows Server 2019/2022, Ubuntu, Kali, Docker |
| Code | Python, Bash, C++, Flask |

## Education

BS Computer Science, CUST Islamabad, 2023 to 2027. CGPA 3.35, Dean's Honor Roll three times.
Google Cybersecurity Professional Certificate. NSCT (HEC Pakistan), 86.5th percentile.

## Contact

Email me at abdulsaboor12t@gmail.com or message me on [LinkedIn](https://www.linkedin.com/in/abdul-saboor-082866290/).
