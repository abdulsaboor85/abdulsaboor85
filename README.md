<p align="center">
  <img src="assets/header.svg" width="100%" alt="Abdul Saboor, entry-level SOC analyst">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdul-saboor-082866290/"><img src="assets/btn-linkedin.svg" height="46" alt="LinkedIn"></a>
  &nbsp;
  <a href="mailto:abdulsaboor12t@gmail.com"><img src="assets/btn-email.svg" height="46" alt="Email"></a>
  &nbsp;
  <a href="https://github.com/abdulsaboor85/SOC-Journey"><img src="assets/btn-journey.svg" height="46" alt="SOC-Journey, all my labs"></a>
</p>

<p align="center">
  <img src="assets/numbers.svg" width="100%" alt="83 attacker IPs, 152 connections, 2 second workflow, 4m 26s to trace a cryptominer, 7 ATT&CK techniques">
</p>

I am a final year BSCS student at CUST Islamabad, and I want to work as a SOC analyst. I learn by building a lab, attacking it, and fixing what breaks. Below you can see how I work and what I built, with real numbers from my own labs. I did two security internships (NLC and Tech Hierarchy), and NLC gave me a Letter of Appreciation.

<p align="center">
  <img src="assets/triage.svg" width="100%" alt="How I work an alert: read the log, check the IP, check the file hash, decide, write it up">
</p>

<p align="center">
  <img src="assets/h-projects.svg" width="100%" alt="Projects">
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Honeypot_SOC"><img src="assets/h-honeypot.svg" width="100%" alt="Honeypot SOC on AWS"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Honeypot_SOC"><img src="assets/honeypot.svg" width="100%" alt="Honeypot pipeline: Cowrie, Wazuh, n8n, AbuseIPDB, VirusTotal, TheHive, approval email"></a>
</p>

- **Cowrie** is the fake SSH server. It looks real to an attacker and records every login try, command and uploaded file
- **Wazuh** reads the Cowrie logs, and my custom rules raise an alert when an attacker logs in or uploads a file
- **n8n** starts a workflow in 2 seconds for any alert at level 10 or higher
- **AbuseIPDB and VirusTotal** score the attacker IP and the uploaded file
- **TheHive** keeps the case, and an approval email comes to me before anything else happens

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Safe_Company_Network_Lab"><img src="assets/h-dns.svg" width="100%" alt="Safe Company Network Lab"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Safe_Company_Network_Lab"><img src="assets/dns-lab.svg" width="100%" alt="DNS lab: Company PC, Technitium, Pi-hole, Wazuh decoder, rule 100100, SOC alert"></a>
</p>

- **Technitium DNS** is the private DNS server of the company. It answers "where is this website" for every computer
- **Pi-hole** is the DNS filter with a blocklist of 180,000+ domains
- **Wazuh** is the SIEM. It could not read Pi-hole logs alone, so I wrote my own decoder and rule 100100

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Mini-SOAR"><img src="assets/h-soar.svg" width="100%" alt="Mini SOAR on AWS"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Mini-SOAR"><img src="assets/soar.svg" width="100%" alt="Mini SOAR: Wazuh, n8n, VirusTotal, TheHive, approval, block"></a>
</p>

- **Wazuh** with **Sysmon** on Windows Server 2022 sees many failed logins
- **n8n** connects the tools, **VirusTotal** checks the IP, and **TheHive** opens the case
- The IP is blocked only after I approve it by email

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/IAM"><img src="assets/h-iam.svg" width="100%" alt="Enterprise IAM Lab"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/IAM"><img src="assets/iam.svg" width="100%" alt="IAM lab: Authentik SSO with three apps, and a two factor VPN with FreeRADIUS"></a>
</p>

- **Active Directory** keeps the users and groups, and **Authentik** gives single sign-on with OAuth2/OIDC and a TOTP code
- **pfSense** is the firewall and VPN gate, and **FreeRADIUS** checks the password and the 6 digit code separately

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Wazuh_Report"><img src="assets/h-sysmon.svg" width="100%" alt="Wazuh and Sysmon Endpoint Detection Lab"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Wazuh_Report"><img src="assets/sysmon.svg" width="100%" alt="Wazuh and Sysmon lab with rule 100010 chained to Sysmon rule 61613"></a>
</p>

- **Sysmon** records files, processes and commands on Windows, and **Wazuh** runs my detection rules on those records
- It caught an encoded PowerShell command (T1059.001), a common trick to hide commands

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Snort"><img src="assets/h-snort.svg" width="100%" alt="Snort IDS Lab and Penetration Test"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey/tree/main/Snort"><img src="assets/pentest.svg" width="100%" alt="Penetration test with Nmap and Metasploit, and three custom Snort rules"></a>
</p>

- **Snort** is the intrusion detection system. My 3 rules watch ICMP, SSH and HTTP traffic
- **Nmap** finds open services and **Metasploit** exploits the weak points on my lab target

[Wireshark packet analysis](https://github.com/abdulsaboor85/SOC-Journey/tree/main/wireshark)

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey"><img src="assets/h-gophish.svg" width="100%" alt="GoPhish Phishing Simulation Lab"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey"><img src="assets/gophish.svg" width="100%" alt="GoPhish phishing simulation"></a>
</p>

- **GoPhish** sends the email and tracks opens, clicks and typed passwords, using only my own accounts
- The fake login page runs on **Kali Linux**, and the report lists the fixes: MFA and awareness training

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey"><img src="assets/h-rag.svg" width="100%" alt="AI Research Paper Assistant (RAG)"></a>
</p>

<p align="center">
  <a href="https://github.com/abdulsaboor85/SOC-Journey"><img src="assets/rag.svg" width="100%" alt="AI research paper assistant, final year project"></a>
</p>

- **Flask** runs the web app, **PyMuPDF** reads the PDFs, **LangChain** cuts the text into chunks, and **ChromaDB** stores them
- **Google Gemini** writes the answer from the best chunks, and a local writing mentor runs on **Ollama**

<p align="center">
  <img src="assets/h-skills.svg" width="100%" alt="What I work with">
</p>

<p align="center">
  <img src="assets/skills.svg" width="100%" alt="Skills grouped by area">
</p>

<p align="center">
  <img src="assets/h-exp.svg" width="100%" alt="Where I did it">
</p>

<details>
<summary><b>Information Security Intern, National Logistics Corporation (NLC), ICT Branch, Jul to Sep 2026</b></summary>

<br>

- Built an IAM lab, a Wazuh and Sysmon lab, a Mini SOAR and a GoPhish test, each with a report mapped to MITRE ATT&CK
- Wrote 3 custom Snort rules and checked indicators with VirusTotal, AbuseIPDB and Shodan
- Ran a penetration test with Nmap and Metasploit, and found 3 critical issues (CVSS 9.8)
- Presented the IAM lab to the Director, and received a Letter of Appreciation

</details>

<details>
<summary><b>SOC Analyst Intern, Tech Hierarchy, Mar 2026</b></summary>

<br>

- Investigated a simulated brute force attack in Wazuh and built filters for accounts with more than 5 failed logins in a time window
- Pulled the decoded command, user and time out of a PowerShell Script Block Logging event for the incident report
- Tested 3 custom Wazuh rules: brute force, suspicious account creation and malicious file drops

</details>

BS Computer Science, CUST Islamabad, 2023 to 2027, CGPA 3.35, Dean's Honor Roll three times. Google Cybersecurity Professional Certificate. NSCT (HEC Pakistan), 86.5th percentile.

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="Looking for my first SOC analyst role. abdulsaboor12t@gmail.com">
</p>
