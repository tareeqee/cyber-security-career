# Tools Map

Tools mapped to each roadmap phase and category: what each tool does, why it matters in company work, and whether to learn it first or later.

**Rule:** Every tool is used only in my own lab or on authorized targets within bug bounty scope.

**Platform:** Linux and Kali Linux.

## Learn First

| Order | Tool | Why first |
|---|---|---|
| 1 | Kali Linux + terminal/bash | Main system and workflow |
| 2 | dig / nslookup | DNS and email security foundations |
| 3 | whois | Domain ownership and age |
| 4 | curl | Check links and headers from the terminal |
| 5 | Python | Scripts and the phishing project |
| 6 | git + GitHub | Save code and show proof |
| 7 | nmap | See open ports and services |
| 8 | Wireshark | Understand network traffic |
| 9 | Burp Suite | Main web security and bug bounty tool |
| 10 | Microsoft Entra ID portal | The real identity security arena |

## By Phase

### Phase 1 — Foundations (Days 1–7)
Kali Linux, bash, dig, nslookup, whois, curl, openssl, Python, git.
Best: dig + whois + curl — the foundation of phishing investigation.

### Phase 2 — Identity Security (Days 8–21)
Microsoft Entra ID portal, Entra sign-in logs, Conditional Access, Entra ID Protection, Defender for Identity, Have I Been Pwned, BloodHound, ROADtools.
Best: Entra ID portal and sign-in logs — where identity defence actually happens.

### Phase 3 — Cloud Security (Days 22–35)
Azure Portal, Azure CLI, Prowler, ScoutSuite, AWS CLI, Terraform basics, Defender for Cloud, Wiz, Prisma Cloud.
Best: Azure Portal + Azure CLI + Prowler.

### Phase 4 — Web/API Security and Bug Bounty (Days 36–50)
Burp Suite Professional, OWASP ZAP, nmap, gobuster, ffuf, nikto, subfinder, httpx, nuclei, Amass, Katana, Dalfox, jwt_tool, mitmproxy, Postman, Nessus, Qualys, Acunetix/Invicti.
Best: Burp Suite — the core web testing tool.

### Phase 5 — Phishing Detection Project (Days 51–75)
Python with dnspython and requests, dig, whois, curl, urlscan.io, VirusTotal, Google Safe Browsing, PhishTank, MXToolbox, email header analysis, Proofpoint, Mimecast, Abnormal Security, Cofense, KnowBe4, MISP, TheHive.
Best: Python + dig/whois + urlscan.io + VirusTotal.

### Phase 6 — Portfolio and Job (Days 76–90)
GitHub, Markdown, LinkedIn.
Best: GitHub — companies look at work first.

### Phase 7 — Deeper Cloud (Days 91–120)
Azure CLI, Prowler, ScoutSuite, AWS CLI, AWS Security Hub, GuardDuty, Trivy, Checkov, Snyk, Semgrep, CodeQL, Docker.
Best: Prowler — one command, full cloud report.

### Phase 8 — Detection (Days 121–150)
Microsoft Defender XDR, Microsoft Sentinel, Splunk, Elastic Security, Wazuh, CrowdStrike Falcon, SentinelOne, Cortex XDR, Sysmon, Zeek, Suricata, Security Onion, Velociraptor, Sigma rules, MITRE ATT&CK, Wireshark, tcpdump.
Best: Defender XDR + MITRE ATT&CK — real alerts plus attacker thinking.

### Phase 9 — Level Up (Days 151–180)
Phishing project v2, GitHub, LinkedIn, and continued practice with all earlier tools.

## Company-Level Tools to Know

- **Identity/AD:** BloodHound, ROADtools, Entra ID Protection, Defender for Identity, NetExec, Impacket, Mimikatz (lab only), Rubeus, Responder, Evil-WinRM.
- **Phishing/Email:** Proofpoint, Mimecast, Abnormal Security, Cofense, KnowBe4, GoPhish (authorized training), Evilginx (concept), MISP, TheHive.
- **Cloud:** Wiz, Prisma Cloud, Orca Security, Defender for Cloud, AWS Security Hub, GuardDuty, Trivy, Checkov, Snyk, Semgrep, CodeQL.
- **Web/API:** Burp Suite Pro, Acunetix/Invicti, Nessus, Qualys, Rapid7 InsightVM, Amass, Katana, Dalfox, jwt_tool, mitmproxy, MobSF, Frida.
- **Detection/SOC:** Defender XDR, Sentinel, Splunk, Elastic Security, Wazuh, CrowdStrike, SentinelOne, Cortex XDR, Sysmon, Zeek, Suricata, Security Onion, Velociraptor, Sigma, MITRE ATT&CK.
- **Red team concepts:** Cobalt Strike (name and defence), Sliver, Mythic, Atomic Red Team, Caldera, Metasploit (lab only).
- **Forensics/OSINT:** Volatility, Autopsy, FTK, EnCase, Ghidra, IDA Pro, REMnux, SIFT, Shodan, Censys, GreyNoise, AlienVault OTX.

## Interview Principle

Companies do not only ask tool names. For every tool, know three things: what it does, when to use it, and what decision its result leads to.
